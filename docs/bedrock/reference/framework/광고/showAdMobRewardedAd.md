# 광고 보여주기

- Source: >-

## `showAdMobRewardedAd`

> ⚠️ **Deprecated**\
> 이 함수는 곧 제거될 예정이에요. 대신 [`showAppsInTossAdMob`](../../../../showAppsInTossAdMob.md)을 사용해주세요.

`showAdMobRewardedAd` 함수는 사용자가 광고를 끝까지 보면 리워드를 받을 수 있도록, 보상형 광고를 화면에 보여줘요. 이 함수는 `loadAdMobRewardedAd` 로 미리 불러온 광고를 실제로 사용자에게 노출해요.

## 시그니처

```typescript
function showAdMobRewardedAd(params: ShowAdMobRewardedAdParams): typeof noop;
```

### 파라미터

### 프로퍼티

## 예제

### 버튼 눌러 불러온 보상형 광고 보여주기

```tsx [React]
import { GoogleAdMob } from '@apps-in-toss/web-framework';
import { Button, Text } from '@toss/tds-mobile';
import { useCallback, useState } from 'react';

const AD_UNIT_ID = '<AD_UNIT_ID>';

export default function GoogleAdmobRewardedAdExample() {
  const [adLoadStatus, setAdLoadStatus] = useState<'not_loaded' | 'loaded' | 'failed'>('not_loaded');

  const loadAd = useCallback(() => {
    if (GoogleAdMob.loadAdMobRewardedAd.isSupported() !== true) {
      return;
    }

    const cleanup = GoogleAdMob.loadAdMobRewardedAd({
      options: {
        adUnitId: AD_UNIT_ID,
      },
      onEvent: (event) => {
        console.log(event.type);
        switch (event.type) {
          case 'loaded':
            console.log('광고 로드 성공', event.data);
            setAdLoadStatus('loaded');
            break;

          case 'clicked':
            console.log('광고 클릭');
            break;

          case 'dismissed':
            console.log('광고 닫힘');
            break;

          case 'failedToShow':
            console.log('광고 보여주기 실패');
            break;

          case 'impression':
            console.log('광고 노출');
            break;

          case 'show':
            console.log('광고 컨텐츠 보여졌음');
            break;

          case 'userEarnedReward':
            console.log('사용자가 광고 시청을 완료했음');
            break;
        }
      },
      onError: (error) => {
        console.error('광고 불러오기 실패', error);
      },
    });

    return cleanup;
  }, []);

  const showAd = useCallback(() => {
    if (GoogleAdMob.showAdMobRewardedAd.isSupported() !== true) {
      return;
    }

    GoogleAdMob.showAdMobRewardedAd({
      options: {
        adUnitId: AD_UNIT_ID,
      },
      onEvent: (event) => {
        switch (event.type) {
          case 'requested':
            console.log('광고 보여주기 요청 완료');
            setAdLoadStatus('not_loaded');
            break;
        }
      },
      onError: (error) => {
        console.error('광고 보여주기 실패', error);
      },
    });
  }, []);

  return (
    <div>
      <Text>
        {adLoadStatus === 'not_loaded' && '광고 로드 하지 않음 '}
        {adLoadStatus === 'loaded' && '광고 로드 완료'}
        {adLoadStatus === 'failed' && '광고 로드 실패'}
      </Text>

      <Button title="Load Ad" onClick={loadAd}>
        광고 로드
      </Button>
      <Button title="Show Ad" onClick={showAd} disabled={adLoadStatus !== 'loaded'}>
        광고 보여주기
      </Button>
    </div>
  );
}
```

```tsx [React Native]
import { GoogleAdMob } from '@apps-in-toss/framework';
import { useCallback, useState } from 'react';
import { Button, Text, View } from 'react-native';

const AD_UNIT_ID = '<AD_UNIT_ID>';

function GoogleAdmobRewardedAdExample() {
  const [adLoadStatus, setAdLoadStatus] = useState<'not_loaded' | 'loaded' | 'failed'>('not_loaded');

  const loadAd = useCallback(() => {
    if (GoogleAdMob.loadAdMobRewardedAd.isSupported() !== true) {
      return;
    }

    const cleanup = GoogleAdMob.loadAdMobRewardedAd({
      options: {
        adUnitId: AD_UNIT_ID,
      },
      onEvent: (event) => {
        console.log(event.type);
        switch (event.type) {
          case 'loaded':
            console.log('광고 로드 성공', event.data);
            setAdLoadStatus('loaded');
            break;

          case 'clicked':
            console.log('광고 클릭');
            break;

          case 'dismissed':
            console.log('광고 닫힘');
            break;

          case 'failedToShow':
            console.log('광고 보여주기 실패');
            break;

          case 'impression':
            console.log('광고 노출');
            break;

          case 'show':
            console.log('광고 컨텐츠 보여졌음');
            break;

          case 'userEarnedReward':
            console.log('사용자가 광고 시청을 완료했음');
            break;
        }
      },
      onError: (error) => {
        console.error('광고 불러오기 실패', error);
      },
    });

    return cleanup;
  }, []);

  const showAd = useCallback(() => {
    if (GoogleAdMob.showAdMobRewardedAd.isSupported() !== true) {
      return;
    }

    GoogleAdMob.showAdMobRewardedAd({
      options: {
        adUnitId: AD_UNIT_ID,
      },
      onEvent: (event) => {
        switch (event.type) {
          case 'requested':
            console.log('광고 보여주기 요청 완료');
            setAdLoadStatus('not_loaded');
            break;
        }
      },
      onError: (error) => {
        console.error('광고 보여주기 실패', error);
      },
    });
  }, []);

  return (
    <View>
      <Text>
        {adLoadStatus === 'not_loaded' && '광고 로드 하지 않음 '}
        {adLoadStatus === 'loaded' && '광고 로드 완료'}
        {adLoadStatus === 'failed' && '광고 로드 실패'}
      </Text>

      <Button title="Load Ad" onPress={loadAd} />
      <Button title="Show Ad" onPress={showAd} disabled={adLoadStatus !== 'loaded'} />
    </View>
  );
}
```

### 예제 앱 체험하기

[apps-in-toss-examples](https://github.com/toss/apps-in-toss-examples) 저장소에서 [with-rewarded-ad](https://github.com/toss/apps-in-toss-examples/tree/main/with-rewarded-ad) 코드를 내려받거나, 아래 QR 코드를 스캔해 직접 체험해 보세요.
