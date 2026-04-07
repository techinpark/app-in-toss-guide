# 전면 광고 이벤트 타입

- Source: >-

## `LoadAdMobInterstitialAdEvent`

`LoadAdMobInterstitialAdEvent` 는 전면 광고를 불러오는 함수에서 발생하는 이벤트 타입이에요. `loaded` 이벤트가 발생하면 광고를 성공적으로 불러온 거예요. 이때 [InterstitialAd](InterstitialAd.md) 객체가 함께 반환돼요.

## 시그니처

```typescript
type LoadAdMobInterstitialAdEvent = AdMobFullScreenEvent | {
  type: 'loaded';
  data: InterstitialAd;
};
```
