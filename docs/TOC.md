# Table of Contents

이 문서는 LLM이 빠르게 탐색할 수 있도록 만든 상위 인덱스입니다.

## 사용 방법

- 랜딩/개요부터 볼 때: [home.md](./home.md), [intro/overview.md](./intro/overview.md)
- 실제 오픈 절차를 볼 때: [intro/onboarding-process.md](./intro/onboarding-process.md), [prepare/console-workspace.md](./prepare/console-workspace.md), [checklist/app-nongame.md](./checklist/app-nongame.md), [checklist/app-game.md](./checklist/app-game.md)
- 구현 방법을 볼 때: [tutorials/webview.md](./tutorials/webview.md), [tutorials/react-native.md](./tutorials/react-native.md), [development/integration-process.md](./development/integration-process.md)
- API/SDK 참조를 볼 때: [api/overview.md](./api/overview.md), [bedrock/overview.md](./bedrock/overview.md)

## 문서 맵

### 홈 / 개요

- 목적: 앱인토스가 무엇인지, 어떤 기능과 가치가 있는지 빠르게 파악
- 진입 문서:
  - [home.md](./home.md)
  - [overview-card.md](./overview-card.md)
  - [intro/overview.md](./intro/overview.md)

### 시작 / 정책 / 준비

- 목적: 서비스 오픈 전 정책, 제한사항, 콘솔/사업자 준비 절차 확인
- 주요 디렉터리: `intro/`, `prepare/`
- 진입 문서:
  - [intro/onboarding-process.md](./intro/onboarding-process.md)
  - [intro/guide.md](./intro/guide.md)
  - [intro/caution.md](./intro/caution.md)
  - [prepare/console-workspace.md](./prepare/console-workspace.md)
  - [prepare/register-business.md](./prepare/register-business.md)

### 디자인

- 목적: 앱인토스 UI/UX 가이드, 브랜딩, TDS 사용법 확인
- 주요 디렉터리: `design/`
- 하위 인덱스: [design/INDEX.md](./design/INDEX.md)
- 진입 문서:
  - [design/components.md](./design/components.md)
  - [design/miniapp-branding-guide.md](./design/miniapp-branding-guide.md)
  - [design/consumer-ux-guide.md](./design/consumer-ux-guide.md)
  - [design/prepare/design.md](./design/prepare/design.md)
  - [design/prepare/deus.md](./design/prepare/deus.md)

### 개발

- 목적: 앱 구조 선택, 개발 환경 구성, 테스트, 운영 연동
- 주요 디렉터리: `tutorials/`, `development/`, `learn-more/`, `firebase/`
- 진입 문서:
  - [tutorials/webview.md](./tutorials/webview.md)
  - [tutorials/react-native.md](./tutorials/react-native.md)
  - [development/llms.md](./development/llms.md)
  - [development/integration-process.md](./development/integration-process.md)
  - [development/test/sandbox.md](./development/test/sandbox.md)
  - [development/test/toss.md](./development/test/toss.md)

### 인증 / 로그인

- 목적: 토스 로그인, 게임 로그인, 토스 인증 구현과 QA
- 주요 디렉터리: `login/`, `game-login/`, `tossauth/`
- 진입 문서:
  - [login/intro.md](./login/intro.md)
  - [login/develop.md](./login/develop.md)
  - [game-login/intro.md](./game-login/intro.md)
  - [game-login/develop.md](./game-login/develop.md)
  - [tossauth/contract.md](./tossauth/contract.md)
  - [tossauth/develop.md](./tossauth/develop.md)

### 출시 / 운영

- 목적: 검수, 배포, 앱 내 기능, 긴급 점검 운영 절차 확인
- 주요 디렉터리: `checklist/`, `development/`
- 진입 문서:
  - [checklist/app-game.md](./checklist/app-game.md)
  - [checklist/app-nongame.md](./checklist/app-nongame.md)
  - [development/deploy.md](./development/deploy.md)
  - [development/test/function.md](./development/test/function.md)
  - [development/check.md](./development/check.md)

### 마케팅 / 성장 / 분석

- 목적: 사용자 유입, 푸시, 프로모션, 공유, 성장 분석 구조 확인
- 주요 디렉터리: `segment/`, `smart-message/`, `promotion/`, `game-center/`, `reward/`, `analytics/`, `growth/`, `marketing/`
- 진입 문서:
  - [marketing/overview.md](./marketing/overview.md)
  - [smart-message/intro.md](./smart-message/intro.md)
  - [promotion/intro.md](./promotion/intro.md)
  - [game-center/intro.md](./game-center/intro.md)
  - [reward/intro.md](./reward/intro.md)
  - [analytics/dashboard.md](./analytics/dashboard.md)
  - [growth/intro.md](./growth/intro.md)

### 수익화 / 결제 / 정산

- 목적: 광고, 인앱 결제, 토스페이, 정산 구조 확인
- 주요 디렉터리: `ads/`, `iap/`, `tosspay/`, `settlement/`, `revenue/`
- 진입 문서:
  - [revenue/overview.md](./revenue/overview.md)
  - [ads/intro.md](./ads/intro.md)
  - [iap/intro.md](./iap/intro.md)
  - [tosspay/intro.md](./tosspay/intro.md)
  - [settlement/intro.md](./settlement/intro.md)

### API 레퍼런스

- 목적: 서버 연동용 REST API 확인
- 주요 디렉터리: `api/`
- 하위 인덱스: [api/INDEX.md](./api/INDEX.md)
- 진입 문서:
  - [api/overview.md](./api/overview.md)
- 주요 API 문서:
  - 로그인: [api/generateOauth2Token.md](./api/generateOauth2Token.md), [api/refreshOauth2Token.md](./api/refreshOauth2Token.md), [api/loginMe.md](./api/loginMe.md)
  - 프로모션: [api/executePromotion.md](./api/executePromotion.md), [api/getExecutionResult.md](./api/getExecutionResult.md), [api/getKey.md](./api/getKey.md)
  - 결제: [api/makePayment.md](./api/makePayment.md), [api/executePayment.md](./api/executePayment.md), [api/getPaymentStatus.md](./api/getPaymentStatus.md), [api/refundPayment.md](./api/refundPayment.md)
  - 메시지: [api/sendMessage.md](./api/sendMessage.md), [api/sendBulkMessage.md](./api/sendBulkMessage.md), [api/sendTestMessage.md](./api/sendTestMessage.md)

### Bedrock SDK 레퍼런스

- 목적: 클라이언트 프레임워크/컴포넌트/디바이스/광고/결제 SDK 참조 확인
- 주요 디렉터리: `bedrock/reference/framework/`
- 하위 인덱스:
  - [bedrock/INDEX.md](./bedrock/INDEX.md)
  - [bedrock/reference/framework/INDEX.md](./bedrock/reference/framework/INDEX.md)
- 진입 문서:
  - [bedrock/overview.md](./bedrock/overview.md)
  - [bedrock/reference/framework/시작하기/overview.md](./bedrock/reference/framework/시작하기/overview.md)
  - [bedrock/reference/framework/UI/Config.md](./bedrock/reference/framework/UI/Config.md)
  - [bedrock/reference/framework/화면 이동/routing.md](./bedrock/reference/framework/화면%20이동/routing.md)
  - [bedrock/reference/framework/로그인/appLogin.md](./bedrock/reference/framework/로그인/appLogin.md)
  - [bedrock/reference/framework/광고/GoogleAdMob.md](./bedrock/reference/framework/광고/GoogleAdMob.md)
  - [bedrock/reference/framework/토스페이/TossPay.md](./bedrock/reference/framework/토스페이/TossPay.md)
  - [bedrock/reference/framework/인앱 결제/IAP.md](./bedrock/reference/framework/인앱%20결제/IAP.md)

### Unity 문서

- 목적: Unity 포팅, 최적화, 디버깅, 광고 샘플 확인
- 주요 디렉터리: `unity/`
- 하위 인덱스: [unity/INDEX.md](./unity/INDEX.md)
- 진입 문서:
  - [unity/intro/overview.md](./unity/intro/overview.md)
  - [unity/intro/migration-guide.md](./unity/intro/migration-guide.md)
  - [unity/porting-tutorials/unity.md](./unity/porting-tutorials/unity.md)
  - [unity/optimization/perf-optimization.md](./unity/optimization/perf-optimization.md)
  - [unity/debug/debug-exception.md](./unity/debug/debug-exception.md)

### 지원 / FAQ / 릴리즈 노트

- 목적: 운영 중 이슈 해결, 자주 묻는 질문, 정책 보조 문서 확인
- 진입 문서:
  - [faq.md](./faq.md)
  - [release-note.md](./release-note.md)
  - [marketing/guideline.md](./marketing/guideline.md)
  - [checklist/publicity.md](./checklist/publicity.md)

## 디렉터리 기준 빠른 탐색

- `docs/intro`: 앱인토스 개요, 정책, 주의사항
- `docs/prepare`: 콘솔 등록, 사업자 등록, 참여 절차
- `docs/design`: 디자인 시스템, 브랜딩, 리소스
- `docs/tutorials`: WebView / React Native 시작 가이드
- `docs/development`: 개발, 테스트, 배포, 운영
- `docs/login`, `docs/game-login`, `docs/tossauth`: 인증 및 로그인
- `docs/checklist`: 출시 검수 체크리스트
- `docs/segment`, `docs/smart-message`, `docs/promotion`, `docs/reward`, `docs/game-center`: 마케팅 기능별 문서
- `docs/analytics`, `docs/growth`: 분석 및 성장 가이드
- `docs/ads`, `docs/iap`, `docs/tosspay`, `docs/settlement`: 수익화 관련 문서
- `docs/api`: 서버 API 문서
- `docs/bedrock`: 클라이언트 SDK 레퍼런스
- `docs/unity`: Unity 전용 가이드
