# Chaos Arena
2D 횡스크롤 온라인 물리 난투 게임. Node.js, WebSocket, HTML Canvas. 외부 이미지/사운드 파일 불필요.

## Render 배포
1. ZIP을 풀고 내부 파일 전체를 새 GitHub 저장소 루트에 업로드 (public 폴더 유지).
2. Render → New → Web Service → 저장소 연결.
3. Node / main / Singapore / Free / Root Directory 공란 / Build Command `npm install` / Start Command `npm start` / Health Check `/healthz`.
4. Deploy 후 onrender.com 주소 공유. 동일한 방 코드를 입력하면 같은 방으로 접속. 방장만 봇 추가 및 경기 시작 가능.
또는 New → Blueprint로 render.yaml 사용.

## 조작
A,D 이동 / W 또는 Space 점프 / S 플랫폼 아래로 / 마우스 조준 / 좌클릭 공격 / 우클릭 또는 G 잡기 및 던지기 / E 줍기 / Q 버리기 / Shift 대시. 잡힌 상태는 점프 또는 공격 키를 여러 번 눌러 탈출.
최대 8명(봇 포함). 3목숨, 150초 경기. 3개 맵 순환. 게임 진행 중에는 새 참가자 입장 제한. 서버 메모리에만 상태 저장. 단일 인스턴스 사용.

## 로컬
`npm install` → `npm start` → http://localhost:3000
`npm test` 서버 규칙 검사.
PC 키보드·마우스 기준. 실제 관절 물리 엔진이 아닌 직접 구현한 중력/넉백/충돌과 관절형 그래픽 사용.
