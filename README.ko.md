# SICP JS 한국어 개인 학습판 프론트엔드 (비공식)
Source Academy의 원본 React 앱과 실행 환경을 재사용한다. 교재 원문은 별도 sicp-kr 저장소에서 빌드한다. 현재 1.1절만 한국어 번역 완료, 다른 절은 원문.
원본: https://github.com/source-academy/frontend (커밋 4262830c7fd7c7f1fe127b7e2b3179905aa02098). 기존 LICENSE 유지.

## 로컬 실행
Node 24+, Corepack 필요.
```sh
corepack enable
yarn install --immutable
cp .env.ko.example .env.local
# .env.local에서 REACT_APP_SICPJS_BACKEND_URL=http://localhost:8080/ 로 바꿈
yarn start
```
교재 데이터 서버도 먼저 실행해야 한다. 로컬에서 다른 포트끼리 호출할 경우 CORS 허용 서버를 사용한다(`npx http-server ../sicp-kr/docs_out --cors -p 8080`).
브라우저에서 http://localhost:8000/sicpjs/1.1 을 연다.

## Vercel
source-academy/frontend를 Fork하고 이름을 sicp-kr-frontend로 정한다. ko 브랜치 Push 후 Vercel Add New > Project에서 Fork를 Import한다.
Production Branch를 ko로 지정하고 .env.ko.example의 값을 Environment Variables에 추가한다(공개 URL만 포함, API 키 불필요).
vercel.json에서 빌드 및 출력 경로가 정의되어 있다. 실제 Vercel 배포 후 /sicpjs/index 및 /sicpjs/1.1과 예제 실행을 검증할 것. 이 구성은 JS 교재만 대상으로 하므로 Python 교재 등의 기능은 제공하지 않는다.
