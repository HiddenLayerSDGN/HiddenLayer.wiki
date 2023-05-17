# 인공지능 라벨링 도움 플랫폼



### 공동 작업 페이지
- https://hackmd.io/_u7uw1pDQ6aaBWKWTzf3qA?both

### 작업후 바로가기 달린 목차 생성하기.
- https://ecotrust-canada.github.io/markdown-toc/
- 목차를 한글로 쓸 경우 링크가 제대로 작동 안하는 경우가 생김.
- 목차를 영어로 작성 또는 한글로 작성 후 #----- 에서 --- 부분을 목차 제목으로 변경 후 띄어쓰기를 -로 바꿔주어야함.

### 회의록은 이렇게 hackmd + 목차 생성후 깃허브 위키에 정리하겠습니다.
- 위키 정리시 사이드바에 링크 걸 것.
- 링크 거는 방법은 위키에서 오른쪽 페이지 사이드바에서 edit을 누른 후 주차에 맞는 곳에 li를 추가해준다.
- 생성된 페이지 url에 하이퍼링크를 걸 것.
- 위키 정리 담당: 월-신용대, 화-나준호, 수-박아멘, 목-이미주, 금-유성훈

## 주의사항
- xml 관련
    - xml 환경설정파일은 git add 금지.
    - xml 파일 수정할 필요가 있다면 공론화 할것.
- 작업 시작 전
    - 현재 작업 위치(branch) 꼭 기억해두세요. 다른 branch로 이동하면 작업하던거 다 날아갈 수도 있습니다.
    - 항상 작업 시작하기 전에 fetch upStream, check out 해서 전날까지 한 파일 내려받고 시작
    - 작업 완료된거 실행해보고 문제 생기면 얘기해주세요
- 작업공통
    - 각 메소드마다 setAttribute로 "result", "탈퇴 성공" 넣지 않기 -> 나중에 필요한 부분에서만 따로 넣어줄겁니다
    - 함수를 작성할때는 hackmd에 자신이 맡은 분야 아래에 엔터 치고 함수명과 기능설명을 작성한다.
    - 만약 다른 함수를 써야 하는 상황이라면 해당 기능을 만들어야 하는 작업 아래에 어떤함수 이름 뭘로 하냐고 물어볼것.
    - main branch에는 commit하지 않기 -> 작업한거 전부 테스트 통과하면 main에 합칠겁니다.
    - commit 메시지 작성할 때 작업한 파일명 : 작업 내용 으로 작성해주세요.
    - 다른 사람이 작업한 파일 수정할때는 그 파일 작성한 사람과 꼭! 상의하고 수정, 수정한 이유와 내용 commit 메시지에 작성
- 이름 지을 때
    - 폴더명, 파일명 뱀체로 ex)user_어쩌고저쩌고
    - 폴더 맨 앞글자 소문자로
    - 스프링 자동화된 기능 사용을 위해 jsp에서 파라미터명은 DTO의 setter을 따라간다.
    - 메소드명, attribute명 낙타체
    - commit할때 메소드명 commit message에 써주는걸로
    - controller value명 : 주제.기능.하는건지/하러가는건지 ex) member.login.do
    - 프로필사진 폴더명 : resources/image/profile/
    - css : resources/css/
    - javaScript/jQuery : resources/js
- 작업한거 test하기 전
    - servlet-context.xml 확인 -> check out 할때마다 초기화 되므로 DB연결 설정 다시 해 줘야함