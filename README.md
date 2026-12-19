# Dear-You

## 프로젝트 구조

```
Dear-You/
├── frontend/     # 프론트엔드 (HTML / CSS / JS)
├── backend/      # 백엔드 (서버 코드)
├── README.md
└── .gitignore
```

## 실행 방법

### Backend

```bash
cd backend
node server.js
```

기본 주소: http://localhost:3000 (`PORT` 환경변수로 변경 가능)

### Frontend

`frontend/index.html`을 브라우저로 열거나, 간단한 정적 서버로 실행합니다.

```bash
cd frontend
python3 -m http.server 5500
```

## 기술 스택

- Frontend: HTML, CSS, JavaScript
- Backend: Node.js
