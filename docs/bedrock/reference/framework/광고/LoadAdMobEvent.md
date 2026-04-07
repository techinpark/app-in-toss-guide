# 광고 이벤트 타입

- Source: >-

## `LoadAdMobEvent`

`LoadAdMobEvent` 는 광고를 불러오는 함수에서 발생하는 이벤트 타입이에요. `loaded` 이벤트가 발생하면 광고를 성공적으로 불러온 거예요.

## 시그니처

```typescript
type LoadAdMobEvent = AdMobFullScreenEvent | {
  type: 'loaded';
};
```
