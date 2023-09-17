- `.github/workflow`
    - git action 을 원하는 레포지토리의 해당 위치에 yml 파일을 정의해두면, 원하는 브랜치에 코드 푸시가 발생할 때, 정의된 순서로 CI/CD 를 준비하게 됨
    - 적용 코드
        
        ```yaml
        # workflow의 이름
        name: CI/CD
        
        # 해당 workflow가 언제 실행될 것인지에 대한 트리거를 지정
        on:
          push:
            branches: [ main ] # main branch로 push 될 때 실행됩니다.
        
        # 해당 yml 내에서 사용할 key - value
        env:
          S3_BUCKET_NAME: at-live
          PROJECT_NAME: atlive-backend
        
        # workflow는 한개 이상의 job을 가지며, 각 job은 여러 step에 따라 단계를 나눌 수 있습니다.
        jobs:
          build:
            name: CI/CD
            # 해당 jobs에서 아래의 steps들이 어떠한 환경에서 실행될 것인지를 지정합니다.
            runs-on: ubuntu-latest
        
            steps:
              # 작업에서 액세스할 수 있도록 $GITHUB_WORKSPACE에서 저장소를 체크아웃합니다.
              # 코드가 빌드될 환경 세팅
              - uses: actions/checkout@v2
              - name: Set up JDK 17
                uses: actions/setup-java@v2
                with:
                  java-version: '17'
                  distribution: 'zulu'
        
              - name: Grant execute permission for gradlew
                run: chmod +x ./gradlew
                shell: bash
        
              # 코드 빌드 진행
              - name: Build with Gradle
                run: ./gradlew build
                shell: bash
                
              - name: Make zip file
                run: zip -r ./$GITHUB_SHA.zip .
                shell: bash
        
              - name: Configure AWS credentials
                uses: aws-actions/configure-aws-credentials@v1
                with:
                  aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
                  aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
                  aws-region: ${{ secrets.AWS_REGION }}
        
              # script files 복사
              - name: Copy script
                run: cp ./scripts/*.sh ./deploy
              
              # S3에 업로드
              - name: Upload to S3
                run: aws s3 cp --region ap-northeast-2 ./$GITHUB_SHA.zip s3://$S3_BUCKET_NAME/$PROJECT_NAME/$GITHUB_SHA.zip
        
              # CodeDeploy 실행 트리거 전달
              - name: Deploy
                run: |
                  aws deploy create-deployment \
                  --application-name atlive-api-deploy \
                  --deployment-config-name CodeDeployDefault.AllAtOnce \
                  --deployment-group-name atlive-api-deploy \
                  --file-exists-behavior OVERWRITE \
                  --s3-location bucket=at-live,bundleType=zip,key=atlive-backend/$GITHUB_SHA.zip \
                  --region ap-northeast-2 \
        ```
        
    
- `appspec.yml`
    - code deploy 의 트리거가 발생했을 때, 배포 과정을 정의
    - code deploy 는 다음의 lifecycle 을 가지며 `appspec.yml` 에 hooks 부분에서 각 수명주기 마다 진행하게 될 액션을 정의
    - codedeploy lifecycle
        1. **Start**
            - lifecycle의 첫 번째 이벤트로, CodeDeploy 에이전트를 자동으로 실행하고 인스턴스 배포가 시작된다.
        2. **ApplicationStop**
            - 이전 프로그램을 중지하는 스크립트를 실행하는 단계이다.
            - 예를 들어 커머스 웹 어플리케이션을 운영하고 있는데 새 버전(v.1)을 배포할 경우 이 이벤트를 통해 구 버전(v.0)을 사용하지 않도록 설정하고 새 버전(v.1)을 수신하도록 인스턴스를 준비할 수 있다.
        3. **DownloadBundle**
            - 이 이벤트 동안 CodeDeploy에이전트는 새 버전을 인스턴스로 가져온다.(ex CodeBuild에서 패키징된 zip 파일)
        4. **BeforeInstall**
            - 이 이벤트를 통해 구버전의 설치 구성을 저장하고, 파일을 복호화하고, 현재 버전의 백업을 만들 수 있다.
        5. **Install**
            - DownloadBundle을 통해 가져온 Bundle의 압축을 해제하고 appspec.yml에 정의된대로 파일을 지정한 경로로 복사한다.
        6. **AfterInstall**
            - 이 이벤트를 통해 프로그램이 시작되기 전에 프로그램의 구성을 변경할 수 있다.
        7. **ApplicationStart**
            - 이름에서 알 수 있듯이 어플리케이션을 구 버전(v.0) 대신 새 버전(v.1)로 설정한다.
        8. **ValidateService**
            - 이 이벤트를 통해 배포가 성공했는지 확인할 수 있는 검증 로직을 실행할 수 있다.
        9. **End**
            - lifecycle의 마지막 이벤트로, 인스턴스의 배포 성공유무를 중앙 서비스에 알린다.
    - 적용코드
        
        ```yaml
        version: 0.0
        os: linux
        # S3에 있는 zip 파일이 EC2에 배포될 위치를 지정
        files:
          - source: / # CodeDeploy에서 전달해 준 파일 중 destination으로 이동시킬 대상을 루트로 지정(전체파일)
            destination: /home/ec2-user/action/ # source에서 지정된 파일을 받을 위치, 이후 jar를 실행하는 등은 destination에서 옮긴 파일들로 진행
            overwrite: yes
        
        permissions: # CodeDeploy에서 EC2서버로 넘겨준 파일들을 모두 ec2-user권한을 갖도록 합니다.
          - object: /
            pattern: "**"
            owner: ec2-user
            group: ec2-user
        
        # ApplicationStart 단계에서 deploy.sh를 실행시키도록 합
        hooks: # CodeDeploy배포 단계에서 실행할 명령어를 지정합니다.
          ApplicationStart: # deploy.sh를 ec2-user권한으로 실행합니다.
            - location: scripts/deploy.sh
              timeout: 60 # 스크립트 실행 60초 이상 수행되면 실패가 됩니다.
              runas: ec2-user
        ```
        
    
- `scripts/deploy.sh`
    - 우리는 lifecycle 중 `ApplicationStart` 의 부분에서 `scripts/deploy.sh` 를 실행하도록 해뒀으며 해당 쉘 스크립트는 `/home/ec2-user/switch.sh` 를 실행하도록 함
    - ec2 내부의 컨테이너는 `nginx` 를 통해 라우팅 되며, 컨테이너는 `green/blue` 로 나뉘어 배포가 발생했을 때, 번갈아가며 생성/삭제 된다
    - `switch.sh`
        
        ```bash
        #!/usr/bin/env bash
        
        if grep -q 'green-api' ~/ingress/conf.d/main.conf
        then
            CURRENT="green-api"
            NEW="blue-api"
        else
            CURRENT="blue-api"
            NEW="green-api"
        fi
        
        echo "CURRENT IS $CURRENT"
        
        echo "Removing old \"$NEW\" container"
        docker-compose rm -f -s -v $NEW
        
        echo "Starting new \"$NEW\" container"
        docker-compose up --build -d $NEW
        rv=$?
        if [ $rv -eq 0 ]; then
            echo "New \"$NEW\" container started"
        else
            echo "Docker compose failed with exit code: $rv"
            echo "Aborting..."
            exit 1
        fi
        
        echo "Sleeping 15 seconds"
        sleep 15
        
        echo "Changing ingress config"
        cp ~/ingress/conf.d/main.conf ~/ingress/conf.d/main.conf.back
        sed -i "s|$CURRENT|$NEW|g" ~/ingress/conf.d/main.conf
        
        echo "Check ingress configs"
        docker-compose exec -T ingress nginx -g 'daemon off; master_process on;' -t
        rv=$?
        if [ $rv -eq 0 ]; then
        		echo "New ingress nginx config is valid"
        else
            echo "New ingress nginx config is not valid"
            echo "Aborting..."
            cp ~/ingress/conf.d/main.conf.back ~/ingress/conf.d/main.conf
            exit 1
        fi
        
        echo "Reload ingress configs"
        docker-compose exec -T ingress nginx -g 'daemon off; master_process on;' -s reload
        rv=$?
        if [ $rv -eq 0 ]; then
            echo "Ingress reloaded"
        else
            echo "Ingress reloading is failed"
            echo "Aborting..."
            cp ~/ingress/conf.d/main.conf.back ~/ingress/conf.d/main.conf
            docker-compose exec -T ingress nginx -g 'daemon off; master_process on;' -s reload
            exit 1
        fi
        
        echo "Removing old \"$CURRENT\" container"
        docker-compose rm -f -s -v $CURRENT
        
        echo "Sleeping 2 seconds"
        sleep 2
        docker image prune -f
        
        echo "All done here! :)"
        ```