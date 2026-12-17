<p><img src="docs/banner.svg" alt="YORIJORI - 식재료로 찾는 레시피, 취향으로 받는 추천" width="100%"></p>

식재료 키워드나 이미지로 음식을 검색하고, 로그인하면 댓글과 게시글을 바탕으로 취향에 맞는 음식을 추천하는 서비스입니다.

![YORIJORI 로고](https://github.com/user-attachments/assets/4dcfb83a-b752-4f90-aad0-d1f35e7bc448)

| 항목 | 내용 |
|:--|:--|
| 기간 | 2024.07.19 - 2024.08.02 |
| 인원 | 5인 (강우석, 권하은, 김훈민, 이채원, 임지훈) |
| 담당 | Back-end, Front-end (강우석) |

## 주요 기능

- 식재료 키워드 또는 이미지로 음식 검색
- 댓글과 게시글 데이터를 활용한 취향 추천
- 레시피 게시글과 댓글의 작성, 조회, 수정, 삭제
- 즐겨찾기, 회원가입, 로그인, 마이페이지

## 사용 기술

| 구분 | 기술 |
|:--|:--|
| Front-end | React 18, React Router, Axios |
| Back-end | Node.js, Express, express-session, bcrypt |
| AI | Flask, KoBERT |
| Database | MySQL |
| 협업 | GitHub, Figma, Visual Studio Code |

<details>
<summary>기술 구성 이미지 보기</summary>

![사용 기술](https://github.com/user-attachments/assets/13bd07f0-f6cf-412d-aee6-9b1d1922c79d)

</details>

## 시스템 아키텍처

![시스템 아키텍처](https://github.com/user-attachments/assets/5b5fdbaa-24f4-4a3f-af3c-c0237d7628ba)

## ERD

![ERD](https://github.com/user-attachments/assets/ef192af1-1d1c-4543-b513-7ca6d3d9b9ba)

## 폴더 구조

```text
yorijori
├─ public            정적 파일과 이미지
├─ server
│  ├─ mainRouter.js  Express 서버 시작점 (포트 4000)
│  ├─ model          DB 연결과 쿼리
│  └─ routes         회원, 게시글, 댓글, 검색, 추천 API
└─ src
   └─ components     화면별 React 컴포넌트
```

AI 추천용 Flask 서버 코드는 이 저장소에 포함되어 있지 않습니다.

## 실행 방법

`server/model/db.js`에 사용할 MySQL 접속 정보를 먼저 설정해야 합니다.

```bash
npm install
node server/mainRouter.js   # API 서버, http://localhost:4000
npm start                   # 화면, http://localhost:3000
```

## 트러블슈팅

<details>
<summary><b>데이터 불균형으로 인한 과적합</b></summary>

- 문제 : 긍정 데이터와 부정 데이터의 양이 불균형해 결과값에 오류 발생
- 해결 : 클래스 가중치를 조절해 해결

![클래스 가중치 조절](https://github.com/user-attachments/assets/c0b8767c-e577-44c7-b80b-fe91828159d1)

</details>

<details>
<summary><b>React 컴포넌트 중복 출력</b></summary>

- 문제 : 컴포넌트 충돌로 화면이 여러 번 출력되거나 정지
- 해결 : 의존성 배열을 다시 선언하고, 주석으로 협업 규칙을 관리

![React 컴포넌트 수정](https://github.com/user-attachments/assets/7c5a1234-dadc-4e16-b774-7599ecf64cfd)

</details>

<details>
<summary><b>node_modules가 GitHub에 올라가는 문제</b></summary>

- 문제 : React와 Express를 함께 쓰면서 node_modules까지 업로드
- 해결 : .gitignore에 등록해 업로드 방지

![gitignore 설정](https://github.com/user-attachments/assets/f5826db5-afec-40a8-a256-10d1bbb6eb26)

</details>

## 팀원

- **강우석** (Back-end, Front-end) : DB 설계, Back-end 환경 구축, Back-end API 구현, 크롤링(데이터 수집), Front-end API 호출(댓글, 게시글)
- 권하은 (Back-end) : Back-end API 구현, Front-end API 호출(댓글, 게시글)
- 김훈민 (AI) : Flask 서버 구축, 머신러닝 모델 학습 및 구현
- 이채원 (Front-end) : UI/UX 구현, Figma 디자인, React 기반 구축
- 임지훈 (Front-end) : UI/UX 구현, Figma 디자인, React 기반 구축
