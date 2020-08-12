# CS CheckPoint

    [Schedule](https://www.notion.so/48d90db7610f458c8f137e4a8771e3a7)

# 프로젝트 개요 및 규칙

## 📌 개요

[[조규창] 모두의경매.pdf](https://www.notion.so/pdf-641ffa32a4fd4761b9c26bdd038cb649)

- 팀명 : **우아한아재들(Elegance AZ)**
- 프로젝트 명 : **옥집(AucZip / Auction Zip)**
- 프로젝트 기간 : **20.06.29 ~ 20.07.08** (주말 포함 **10일**)
- **총 3개의 Sprint**로 진행 (각 스프린트는 하나의 일정한 **기능 단위 완성**으로 구성되어야 함)
    - Sprint 1 ⇒ 프로젝트 개요 및 규칙 생성 / 첫 홈페이지 제작 /  DB와 Server 연동
    - Sprint 2 ⇒ 로그인 기능 구현 / 회원가입 기능 구현 / My page 기능 구현 / Server와 연동 / DB 구축 / 구글맵 기능 추가 / 비밀번호 변경 기능 구현 / 자유게시판 기능 구현
    - Sprint 3 ⇒ 에러 메세지 수정 / Server와 Client 연동 확인 / UX 개선

## 🧐 규칙

[1. Git Workflow](https://www.notion.so/1-Git-Workflow-cb6cf2d0784042fb9718c9d37d2f17da)

[2. Coding Style : Airbnb](https://www.notion.so/2-Coding-Style-Airbnb-bb2b23dde04b4d30a4f544905a96618d)

[3. Git / Github : 무조건 숙지](https://www.notion.so/3-Git-Github-c63b7afd661a49fe875bc563eede02c5)

---

1. **StandUp Meeting Time** : AM 10:00 ~ 10:30
2. 복잡한 로직이 있는 코드의 경우 **테스트 코드**를 시도해보기
3. 팀원이 요청 시 **페어 프로그래밍** 진행
4. 모든 코드는 **병합 전 리뷰**를 받아야 한다.

 5.  commit 메세지로 <키워드>는 대문자 사용/ 내용은 한글로

# [UI 계획서](https://www.notion.so/4652d195e30e4afca28a26dee2270f66)

# Stack

### Front-End : 김민재 / 정근석

- React
- Redux
- Bootstrap

### Back-end : 이하준, 조규창

- Node.js
- Express
- JWT
- MySQL (+ MongoDB)

### Etc.

- AWS ⇒ EC2 / RDS / S3
- Google map API / oAuth 2.0
- Google Login API

# [Database Schema](https://www.notion.so/creampuff/Database-Schema-b363b807ab8741718f1d2d0aeba724ab)

- **user** 테이블
- **money** 테이블
- **building** 테이블
- **userBuilding** 테이블
- **board** 테이블

# [Api 문서](https://codingc1.gitbook.io/auczip/)
- **/user** 
- **/building**
- **/board**  

## Bare minimum

### 홈 화면

**[Front/정근석]** 

- [ ]  홈 화면(/index) 구현 ⇒ **컴포넌트 & 버튼 생성** / 디자인은 추후

**[Back/이하준]** 

- [ ]  /home GET 요청 시 building 테이블의 가장 마지막 추가된 5개에 관한 image 데이터를 response로 보냄

### 로그인

**[Front/김민재]**

- [ ]  로그인 modal 창 구현 ⇒ **컴포넌트 생성**
- [ ]  [로그인] 버튼 클릭 시 **modal** 창 출력 ⇒  **로그인 버튼 클릭 시 출력까지**

**[Back/이하준]**

- [ ]  /signin POST 요청 시 클라이언트 측에서 그 정보를 받아서 기존 DB의 member table의 데이터와 비교 후 일치 여부에 따라 JWT를 이용해서 response보냄

### 회원 가입

**[Front/정근석]** 

- [ ]  [회원 가입] 페이지 구현 ⇒ **컴포넌트 생성**

**[Back/이하준]** 

- [ ]  /signup POST 요청 시 프론트엔드 측으로부터 DB에 정의된 데이터 구조에 따라 데이터를 받아서 member 테이블에 저장.

### 마이페이지

**[Front/김민재]** 

- [ ]  [MyPage] 버튼 클릭 시 마이페이지(/mypage) 이동 및 내용 출력
    - 이름 / 이메일 / 비밀번호 / 전화번호 / 주소 / 투자 내역 / 보유 금액(예치금) / 개인정보수집 안내
- [ ]  비밀번호 입력 및 정확해야 수정할 수 있음
    - 비밀번호 O ⇒ 수정 OK
    - 비밀번호 X ⇒ **modal** 창 출력
- [ ]  주소 입력 칸은 input type="text"

**[Back/이하준]** 

- [ ]  /mypage GET 요청 시 DB에서 해당 user의 id에 연결된 buildingid와 userinvest 정보를 통해 투자 내역, 보유 금액을 산정한 값과 user 아이디, 주소, 전화번호를 객체에 함께 저장 후 response로 보냄
- [ ]  /mypage POST 요청 시 변경 된 비밀번호로 바꾸어 member 테이블의 해당 user에 레코드에 저장

### 소셜 로그인

**[Back/조규창]**

- [ ]  소셜 로그인(Google) 기능 ⇒ 구글 OAuth 2.0에서 클라이언트 ID를 발급 받아 (Google APIs Console) passprt 라이브러리로 로그인
- [ ]  소셜 로그인(Google)회원가입 ⇒ 소셜로그인 정보를 바탕으로 database에 새로운 유저 저장
- [ ]  소셜로그인(Google)과 JWT연동 ⇒ 로그인 성공시 google에서 받아온 정보를 바탕으로 JWT토큰 발행

[](https://developers.google.com/identity/sign-in/web/sign-in)

### 게시판 Api

**[Back/조규창]**

- [ ]  게시판 글쓰기 api ⇒ 제목, 내용, 글쓴이 저장, User에서도 쓴 글 조회할 수 있게 저장
- [ ]  게시판 조회 api ⇒ 클라이언트에서 쿼리를 받아 조회할 수 있도록 구성( parametar: 몇페이지 조회, 유저이름), 게시판 제목 리스트 제공
- [ ]  게시판 내용 조회 api ⇒ 게시판 id 값을 받아 게시판 내용 제공
- [ ]  게시판 삭제 api ⇒ 게시판 id 값을 받아 로그인한 유저 정보와 일치하는지 확인 후 삭제

### 자유게시판

**[Front/김민재]**

- [ ]  자유 게시판 페이지 구현
- [ ]  게시판 페이지 숫자
    - 맨 앞/맨 뒤 페이지로 가기
- [ ]  내 글 보기 버튼
- [ ]  글쓰기 버튼

### 글쓰기 컴포넌트

**[Front/정근석]** 

- [ ]  글쓰기 페이지 구현
- [ ]  작성 버튼

### 글보기 컴포넌트

**[Front/김민재]** 

- [ ]  수정 버튼
- [ ]  열리고 닫히는 버튼

### 건물 정보

**[Front/정근석]** 

- [ ]  건물 정보 페이지(/building) 구현
    - 건물 이름 등등 / DB 참고
- [ ]  Google Map 출력
- [ ]  투자하기 버튼

**[Back/이하준]**

- [ ]  /building에서 GET 요청이 이루어질 때 building 테이블의 데이터를 response로 보냄(구글맵 사용을 위한 위, 경도 데이터 포함)
- [ ]  /building에서 POST 요청 시 userBuilding 테이블에 해당 user id, 빌딩의 id, 투자액 저장 및 money 테이블의 invest, deposit 업데이트

### 각 페이지 디자인

**[Front]** 

- [ ]  Bootstrap 적용

## Advanced

- [ ]  반응형 웹앱 구현
- [ ]  대법원 - 부동산 경매 정보  // 추천 기능 있을 때
- [ ]  [건물 정보] 사진(여러 장) 넘기기
- [ ]  목표 투자 금액 그래프
- 경매 물건 문의
    - ex) 코드스테이츠 문의 채팅창(자주하는 질문) ⇒ 봇
- QnA
    - 댓글 기능(자유 질문)
- 댓글 알람

### 수치

- 주변 아파트 가격 분석(크롤링) ⇒ 예상 수익
    - ex) 3년간 가격 데이터 등등 / 국토정보부 API 실거래 값

## Nightmare

- [ ]  실제 계좌 연동