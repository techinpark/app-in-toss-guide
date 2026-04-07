# GetClipboardTextPermissionError

- Source: >-

클립보드 읽기 권한이 거부되었을 때 발생하는 에러예요. 에러가 발생했을 때 `error instanceof GetClipboardTextPermissionError`를 통해 확인할 수 있어요.

## 시그니처

```typescript
class GetClipboardTextPermissionError extends PermissionError {
    constructor();
}
```
