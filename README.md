# 초·중등 경제교육 모의 시뮬레이션 — 서버

초·중등 학생 대상 60분 모의 경제 수업에서 쓰는 서버입니다. 학생 앱과 관리자 웹뷰가 같은 API를 쓰고,
모의 통장·예적금·투자 계좌와 1분 주기 시세 변동을 처리합니다.

2025학년도 1학기 팀 프로젝트(12인)에서 PM과 운영 규칙·API 명세·DB 설계를 맡았습니다.
이 저장소는 그때 작성한 서버 구현입니다.

## 구성

- Node.js + Express 5, MySQL2, Swagger(OpenAPI)
- `routes/` — 인증, 계좌, 투자, 투자 뉴스 라우터
- `controllers/` — 라우터별 처리
- `swagger/swagger.js` — API 문서 정의
- `db.js` — MySQL 연결

## API

| 메서드 | 경로 | 설명 |
| --- | --- | --- |
| POST | `/api/register` | 회원가입 |
| POST | `/api/login` | 로그인 |
| POST | `/api/account/invest` | 투자 실행 |
| GET | `/api/account/history` | 통합 거래내역 |
| GET | `/api/investments` | 보유 투자 목록 |
| GET | `/api/products` | 예금·적금 상품 |
| GET | `/api/invest-news` | 투자 뉴스 목록 |
| GET | `/api/invest-news/:id` | 투자 뉴스 상세 |

API 문서는 서버를 띄운 뒤 `http://localhost:3000/api-docs`에서 봅니다.

## 실행

```bash
npm install
npm start
```

`.env`에 DB 접속 정보를 넣습니다.

```
PORT=3000
DB_HOST=
DB_USER=
DB_PASSWORD=
DB_NAME=
```

## 메모

- 2025년 8월 저장소 생성 시점의 서버 코드입니다. 앱과 관리자 화면은 팀 저장소에서 이어서 작업했습니다.
- `index.js`의 MySQL 연결 블록은 당시 주석 처리된 상태 그대로 두었습니다.
- 발주처와 정식 프로그램명은 저장소에 남아 있지 않습니다.
