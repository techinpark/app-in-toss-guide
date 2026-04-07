# 진동 타입(옵션)

- Source: >-

## `HapticFeedbackOptions`

`HapticFeedbackOptions` 는 `generateHapticFeedback` 함수에 전달할 햅틱진동의 타입을 나타내요. 진동타입의 종류는 다음과 같아요.

```typescript
type HapticFeedbackType =
| "tickWeak"
| "tap"
| "tickMedium"
| "softMedium"
| "basicWeak"
| "basicMedium"
| "success"
| "error"
| "wiggle"
| "confetti";
```

## 시그니처

```typescript
interface HapticFeedbackOptions {
    type: HapticFeedbackType;
}
```

### 타입 정의

#### `HapticFeedbackOptions`

*`type: HapticFeedbackType`*

#### `HapticFeedbackType`

*`"tickWeak" | "tap" | "tickMedium" | "softMedium" | "basicWeak" | "basicMedium" | "success" | "error" | "wiggle" | "confetti"`*
