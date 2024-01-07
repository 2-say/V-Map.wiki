## V-Map 고정 Branch는 다음과 같다. 

* server_main  :  배포가 가능한 메인 브랜치
* server_develop : 실 개발을 진행하는 개발 메인 브랜치 
* front_main   : 위와 같음
* front_develop : 위와 같음

----------


### 일시적인 Branch

* Feature/xxxx : 기능을 만들 브랜치 

<br>

위 브랜치는 develop 브랜치에서 가지를 쳐야하고, 기능을 완성한 후 Pull Request 로 merge 한다. 
merge 승인이 된 후 해당 브랜치를 삭제한다. 

<br>
ex) Feature/login : 로그인 기능 브랜치

<br>

그 외 기능 추가가 아닐 경우 유동적으로 앞 이름을 변경할 수 있다.

<br>

* feat : 새로운 기능 추가
* fix : 버그 수정
* docs : 문서 수정
* style : 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우
* refactor : 코드 리펙토링
* test : 테스트 코드, 리펙토링 테스트 코드 추가
* chore : 빌드 업무 수정, 패키지 매니저 수정


----
### 참고 문서

* https://velog.io/@shin6403/Git-git-커밋-컨벤션-설정하기
* https://gmlwjd9405.github.io/2018/05/11/types-of-git-branch.html 
