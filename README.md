# Place Review Platform - Backend

지역 기반 가게(Place)와 리뷰를 중심으로  
가게 등록 → 메뉴 관리 → 리뷰 작성 → 이미지 업로드까지 이어지는 흐름을 설계한  
**Servlet 기반 MVC 아키텍처 중심의 백엔드 프로젝트**입니다.

Spring 없이 MVC 구조를 직접 설계하며  
데이터 관계 설계와 파일 서빙 구조 구현에 집중했습니다.

---

## 🧑‍💻 My Role

- Servlet 기반 MVC 구조 설계 (Controller → Service → DAO)
- 게시글(리뷰) CRUD 구현
- 가게(Place) 등록 및 메뉴 관리 기능 구현
- 게시글·메뉴 이미지 업로드 및 조회 로직 구현
- `/file/view/{id}` 이미지 서빙 구조 설계
- 파일 존재 여부 검증 및 기본 이미지 fallback 처리
- 확장자 기반 Content-Type 동적 설정
- JDBC 기반 DAO 계층 분리 및 SQL 설계
- FK 기반 데이터 무결성 구조 설계

---

## 🛠 Tech Stack

### Backend
- Java
- JSP / Servlet
- JDBC
- Apache Tomcat

### Database
- MySQL

---

## ⚙️ Architecture
Client
→ Servlet (Controller)
→ Service (Business Logic)
→ DAO (JDBC)
→ MySQL

Spring 없이 계층 구조를 직접 구현하며  
요청 흐름과 책임 분리를 명확히 설계했습니다.

---

## 🔥 Key Technical Decisions

### 1️⃣ 이미지 서빙 구조 설계

게시글 및 메뉴 이미지가 다수 존재하는 구조에서  
파일 경로 노출 및 예외 발생 가능성이 존재했습니다.

- `/file/view/{id}` 형태의 전용 서빙 경로 구현  
- 파일 존재 여부 검증  
- Content-Type 동적 설정  
- 기본 이미지 fallback 처리  

브라우저 환경에 맞는 안정적인 이미지 응답 구조를 설계했습니다.

---

### 2️⃣ 도메인별 이미지 테이블 분리

- `board_image(board_no)` → 게시글 1:N 이미지  
- `menu_image(menu_no)` → 메뉴 1:N 이미지  

파일을 하나의 테이블에 몰지 않고  
도메인 단위로 분리하여 책임을 명확히 했습니다.

---

### 3️⃣ FK 기반 데이터 무결성 확보

- `board.user_no → users.no`
- `review_comment.board_no → board.no`
- `place.user_no → users.no`
- `menu.place_no → place.no`
- `place_food(place_no, food_no)` → M:N 해소

모든 핵심 도메인은 상위 PK를 참조하도록 설계하여  
데이터 정합성을 보장했습니다.

---

### 4️⃣ 리뷰 구조 설계

리뷰는 단순 게시글이 아니라  
`board(place_no)`로 가게와 연결되도록 설계하여  

**가게 중심 리뷰 집계가 가능하도록 구조화**했습니다.

---

## 📊 Core Domain (DB)

### Auth
- users
- user_auth
- persistence_logins

### Place
- place

### Review
- board
- board_group
- review_comment

### Food / Menu
- food_category
- place_food
- menu
- menu_image

### Media
- board_image
- main_banner

---

## 🎯 What I Learned

- Servlet 기반 MVC 구조를 직접 설계하며 웹 요청 흐름을 체득했습니다.
- 파일 업로드 및 응답 처리 구조를 구현하며 HTTP 응답 헤더 및 Content-Type 동작을 이해했습니다.
- PK/FK 기반 관계 설계를 통해 도메인 간 데이터 흐름을 명확히 모델링하는 경험을 했습니다.
