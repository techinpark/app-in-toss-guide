# 모든 항목 삭제

- Source: >-

## `clearItems`

`clearItems` 함수는 모바일 앱의 로컬 저장소의 모든 아이템을 삭제해요.

## 시그니처

```typescript
declare function clearItems(): Promise<void>;
```

### 반환 값

## 예제

### 저장소 초기화하기

```js [js]
import { Storage } from '@apps-in-toss/web-framework';

async function handleClearStorageItems() {
  await Storage.clearItems();
  console.log('Storage cleared');
}
```

```tsx [React]
import { Storage } from '@apps-in-toss/web-framework';
import { Button } from '@toss/tds-mobile';

function StorageClearButton() {
  async function handleClick() {
    await Storage.clearItems();
    console.log('Storage cleared');
  }

  return <Button onClick={handleClick}>저장소 초기화</Button>;
}
```

```tsx [React Native]
import { Storage } from '@apps-in-toss/framework';
import { Button } from '@toss/tds-react-native';

function StorageClearButton() {
  async function handlePress() {
    await Storage.clearItems();
    console.log('Storage cleared');
  }

  return <Button onPress={handlePress}>저장소 초기화</Button>;
}
```
