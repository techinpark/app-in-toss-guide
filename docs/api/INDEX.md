# API Index

- Scope: `docs/api/`
- Purpose: 서버 연동용 REST API 문서를 빠르게 찾기 위한 인덱스

## 시작점

- [overview.md](./overview.md)

## 기능별 그룹

- 로그인
  - [generateOauth2Token.md](./generateOauth2Token.md)
  - [refreshOauth2Token.md](./refreshOauth2Token.md)
  - [loginMe.md](./loginMe.md)
  - [removeByUserKey.md](./removeByUserKey.md)
  - [removeByAccessToken.md](./removeByAccessToken.md)
- 프로모션
  - [executePromotion.md](./executePromotion.md)
  - [getExecutionResult.md](./getExecutionResult.md)
  - [getKey.md](./getKey.md)
- 결제
  - [makePayment.md](./makePayment.md)
  - [executePayment.md](./executePayment.md)
  - [getPaymentStatus.md](./getPaymentStatus.md)
  - [refundPayment.md](./refundPayment.md)
  - [getIapOrderStatus.md](./getIapOrderStatus.md)
- 메시지
  - [sendMessage.md](./sendMessage.md)
  - [sendBulkMessage.md](./sendBulkMessage.md)
  - [sendTestMessage.md](./sendTestMessage.md)

## 읽는 순서

1. [overview.md](./overview.md)에서 mTLS, 방화벽, 공통 응답 형식 확인
2. 필요한 기능군 문서로 이동
3. 서버 구현 전에는 [../development/integration-process.md](../development/integration-process.md)도 함께 확인
