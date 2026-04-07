# 전면 광고 로드 응답 객체

- Source: >-

## `InterstitialAd`

`InterstitialAd` 는 전면 광고의 ID와 응답 정보를 담고 있는 객체예요. 광고를 로드한 뒤, 관련 정보를 확인할 때 유용해요.

## 시그니처

```typescript
interface InterstitialAd {
  adUnitId: string;
  responseInfo: ResponseInfo;
}
```

### 프로퍼티
