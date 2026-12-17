# 작업 절대 규칙 (토큰 절약 & 초경량 유지)
1. 부연 설명, 인사말, 코드 해설을 일절 생략하고 즉시 파일 수정 및 커밋만 수행할 것.
2. 작업 지시 시 전체 저장소 파일을 탐색하지 말고, 요청과 직접 관련된 파일 1~2개만 최소한으로 읽어 수정할 것.
3. GitHub Actions 빌드 에러 수정 요청 시: 가장 최근 실패 로그의 마지막 부분만 조회하여 에러가 발생한 파일 1개만 특정한 뒤, 오직 그 파일만 열어 에러 라인만 최소 수정할 것.
4. 기존 우측 상단 컨트롤 바, 설정 모달, 뒤로가기 제어는 명시적 요청 없이는 절대 건드리지 말 것.
5. 기능이나 디자인 수정 커밋 시 version.json의 버전 숫자를 자동으로 +0.1 올려서 함께 커밋할 것.
6. 앞으로 모든 UI는 style.css의 Charm 테마(따뜻한 배경, 실선 없는 부드러운 카드 그림자, 20px 둥근 모서리)를 따를 것.
7. 이 템플릿은 순수 PC/모바일 웹 전용이다(APK·android/ 없음). `main` 푸시마다 GitHub Actions가 웹 파일을 모아 GitHub Pages에 배포하고, 성공 시 텔레그램으로 배포 완료 알림을 보낸다.

# 새 저장소 복제 규칙 (이 템플릿으로 새 저장소를 만들 때마다 적용)
1. 새 저장소에 원본과 동일한 `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` 시크릿을 등록할 것. 로컬 Windows 사용자 환경변수의 같은 이름 값을 아래 명령으로 등록한다. 이 저장소는 공개이므로 실제 값은 이 파일·커밋·로그에 절대 적지 말 것.
   ```powershell
   foreach ($n in 'TELEGRAM_BOT_TOKEN','TELEGRAM_CHAT_ID') { gh secret set $n --repo 소유자/새저장소 --body ([Environment]::GetEnvironmentVariable($n,'User')) }
   ```
2. 새 저장소의 Settings → Pages → Source를 GitHub Actions로 설정할 것.
3. 새 프로젝트 목적에 맞게 교체할 것:
   - 앱 이름: `config.json`의 `appName`
   - 웹 에셋: `index.html`(`<main id="app-root">` 안에 내용 구성), `style.css`, `app.js` (저장소 최상단에 추가한 파일은 자동 포함)
   - 설정 모달의 "비공개 저장소 동기화"는 기본값이 `kdw0724/my-secrets`이며, 토큰 입력 시 `secrets.json`을 자동 동기화한다. 그 외 자유 형식 데이터는 `storage.js`(`window.Storage.read/write/sync`)로 같은 저장소의 `data/<저장소명>/` 경로에 저장한다.
4. 푸시 후 GitHub Actions의 Build가 성공하고 텔레그램으로 Pages 링크 알림이 왔는지 확인할 것.
