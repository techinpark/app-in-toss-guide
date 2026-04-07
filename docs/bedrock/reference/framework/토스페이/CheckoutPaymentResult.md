# 결제 결과 반환

- Source: >-

## `CheckoutPaymentResult`

`CheckoutPaymentResult` 는 토스페이 결제창에서 사용자가 인증에 성공했는지 여부예요.

## 시그니처

```typescript
interface CheckoutPaymentResult {
  success: boolean;
  reason?: string;
}
```

### 프로퍼티
