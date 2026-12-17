# SPEC (프로젝트 지도) — web-template v1.0 (순수 웹 전용)
완료 단계: [v1.0 완료] webview-template에서 android/APK 전부 제거한 웹 전용 베이스

## 파일 역할
- index.html: 헤더(#bar: btnUpdate=버전+새로고침, btnSettings, btnClose) + 빈 컨테이너 `<main id="app-root">` + 설정 모달(APK 버튼 없음)
- style.css: Charm 테마 디자인 토큰. 카드/레이아웃 선택자는 `#app-root` 기준
- app.js: 설정·시크릿 동기화·업데이트·오프라인·종료 공통 로직. `<main id="app-root">` 내부는 앱마다 자유롭게 채움
- storage.js: window.Storage {read,write,sync} — kdw0724/my-secrets의 data/<저장소명>/ 경로와 동기화(설정의 토큰 사용)
- config.json: appName/url(빈값=Pages). appId(패키지명)는 없음
- version.json: {"version"}, 수정 시 +0.1
- .github/workflows/build.yml: 매 푸시마다 웹 파일을 모아 GitHub Pages에 배포, 성공 시 텔레그램 알림. android/APK 잡 없음

## DOM 주요 ID
- bar(btnUpdate/btnSettings/btnClose), settings(모달)
- settings 안: syncForm > repo, token, btnSync / secretForm > secretName, secretValue / btnExport, importText, btnImport
- app-root(앱별 자유 영역), toast, offline
