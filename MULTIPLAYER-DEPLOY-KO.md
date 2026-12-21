# BlockWorld 멀티플레이 서버 배포

## 1. Render 서버 배포
1. 이 프로젝트를 GitHub 저장소에 올립니다.
2. Render에서 New > Blueprint를 선택하고 저장소를 연결합니다.
3. Render가 `render.yaml`을 읽어 `block-world-multiplayer` 웹 서비스를 만듭니다.
4. 배포가 끝나면 `https://서비스이름.onrender.com/api/health`에 접속해 `{"ok":true,...}` 응답을 확인합니다.

## 2. Vercel 프론트엔드 연결
Vercel 프로젝트 Settings > Environment Variables에서 다음 변수를 추가합니다.
- Name: `VITE_MULTIPLAYER_SERVER_URL`
- Value: Render 서비스의 기본 주소 (예: `https://block-world-multiplayer.onrender.com`), 끝에 `/ws`를 붙이지 않습니다.

그 다음 Vercel에서 새 배포(Redeploy)를 합니다.

## 3. 로컬 실행
- `npm install`
- `npm run dev`

환경 변수가 없으면 기존처럼 현재 페이지의 호스트에서 `/ws`에 연결합니다.

참고: Render 무료 인스턴스는 사용하지 않을 때 잠들 수 있어 첫 접속에 시간이 걸릴 수 있습니다.
