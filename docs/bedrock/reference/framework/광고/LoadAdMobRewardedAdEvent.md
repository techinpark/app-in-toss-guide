# 보상형 광고 이벤트 타입

- Source: >-

## `LoadAdMobRewardedAdEvent`

`LoadAdMobRewardedAdEvent` 는 보상형 광고를 불러오는 함수에서 발생하는 이벤트 타입이에요. `loaded` 이벤트가 발생하면 광고를 성공적으로 불러온 거예요. 이때 [RewardedAd](RewardedAd.md) 객체가 함께 반환돼요. `userEarnedReward` 이벤트는 사용자가 광고를 끝까지 시청해, 보상 조건을 충족했을 때 발생해요.

## 시그니처

```typescript
type LoadAdMobRewardedAdEvent = AdMobFullScreenEvent | {
  type: 'loaded';
  data: RewardedAd;
} | {
  type: 'userEarnedReward';
};
```
