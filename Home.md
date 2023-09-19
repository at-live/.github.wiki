## AT-LIVE 프로젝트 위키 페이지

### 로컬에서 위키 작성하기
1. 로컬에서 깃 클론하기 (GitHub Desktop으로 안됨) <br>
윈도우는 Git Bash 쓰면 잘 된다.
``` 
git clone https://github.com/at-live/.github.wiki.git
```
2. `.github.wiki.git` 폴더에 작성할 페이지 생성 (terminal, IDE 관계없음)
3. `_Sidebar.md` 수정해주기
- `Meeting`부분은 `구본주`가 작성예정
- `Sharing`하위에 아래 문구 추가
```  
[노출될 이름](https://github.com/at-live/.github/wiki/생성한 페이지 이름) 
ex) [위키 페이지 테스트](https://github.com/at-live/.github/wiki/AT-LIVE-WIKI-PAGE)
```
4. commit 해주기