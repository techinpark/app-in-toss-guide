# 광고 로드 응답 객체

- Source: >-

## `ResponseInfo`

`ResponseInfo` 는 광고 로드 응답 정보를 담고 있는 객체예요.

## 시그니처

```typescript
interface ResponseInfo {
  adNetworkInfoArray: Array<AdNetworkResponseInfo>;
  loadedAdNetworkInfo: AdNetworkResponseInfo | null;
  responseId: string | null;
}
```

### 프로퍼티
