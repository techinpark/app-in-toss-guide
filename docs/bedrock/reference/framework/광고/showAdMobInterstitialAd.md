# 광고 보여주기

- Source: >-

## `showAdMobInterstitialAd`

> ⚠️ **Deprecated**\
> 이 함수는 곧 제거될 예정이에요. 대신 [`showAppsInTossAdMob`](../../../../showAppsInTossAdMob.md)을 사용해주세요.

`showAdMobInterstitialAd` 함수는 앱 화면 전체를 덮는 전면 광고를 사용자에게 노출해요. 이 함수는 `loadAdMobInterstitialAd` 로 미리 불러온 광고를 실제로 사용자에게 노출해요.

## 시그니처

```typescript
function showAdMobInterstitialAd(params: ShowAdMobInterstitialAdParams): typeof noop;
```

### 파라미터

### 프로퍼티

## 예제

### 버튼 눌러 불러온 전면 광고 보여주기

```tsx [React]
import { GoogleAdMob } from '@apps-in-toss/web-framework';
import { Button, Text, View } from '@toss/tds-mobile';
import { useCallback, useEffect, useState } from 'react';

const AD_UNIT_ID = '<AD_UNIT_ID>';

function GoogleAdmobInterstitialAdExample() {
  const [adLoadStatus, setAdLoadStatus] = useState<'not_loaded' | 'loaded' | 'failed'>('not_loaded');
  const navigate = useNavigate();

  const loadAd = useCallback(() => {
    if (GoogleAdMob.loadAdMobInterstitialAd.isSupported() !== true) {
      return;
    }

    const cleanup = GoogleAdMob.loadAdMobInterstitialAd({
      options: {
        adUnitId: AD_UNIT_ID,
      },
      onEvent: (event) => {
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
            navigate({ to: '/' });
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
        }
      },
      onError: (error) => {
        console.error('광고 불러오기 실패', error);
      },
    });

    return cleanup;
  }, [navigation]);

  const showAd = useCallback(() => {
    if (GoogleAdMob.showAdMobInterstitialAd.isSupported() !== true) {
      return;
    }

    GoogleAdMob.showAdMobInterstitialAd({
      options: {
        adUnitId: AD_UNIT_ID,
      },
      onEvent: (event) => {
        switch (event.type) {
          case 'requested':
            console.log('광고 보여주기 요청 완료');
            break;
        }
      },
      onError: (error) => {
        console.error('광고 보여주기 실패', error);
      },
    });
  }, []);

  useEffect(() => {
    const cleanup = loadAd();
    return cleanup;
  }, [loadAd]);

  return (
    <div>
      <Text>
        {adLoadStatus === 'not_loaded' && '광고 로드 하지 않음 '}
        {adLoadStatus === 'loaded' && '광고 로드 완료'}
        {adLoadStatus === 'failed' && '광고 로드 실패'}
      </Text>

      <Button size="medium" onClick={showAd} disabled={adLoadStatus !== 'loaded'}>Show Ad</Button>
    </div>
  );
}
```

```tsx [React Native]
import { GoogleAdMob } from '@apps-in-toss/framework';
import { useFocusEffect } from '@granite-js/native/@react-navigation/native';
import { Button, Text } from "@toss/tds-react-native";
import { useCallback, useState } from 'react';
import { View } from 'react-native';
import { useNavigation } from '@granite-js/react-native';

const AD_UNIT_ID = '<AD_UNIT_ID>';

function GoogleAdmobInterstitialAdExample() {
  const [adLoadStatus, setAdLoadStatus] = useState<'not_loaded' | 'loaded' | 'failed'>('not_loaded');
  const navigation = useNavigation();

  const loadAd = useCallback(() => {
    if (GoogleAdMob.loadAdMobInterstitialAd.isSupported() !== true) {
      return;
    }

    const cleanup = GoogleAdMob.loadAdMobInterstitialAd({
      options: {
        adUnitId: AD_UNIT_ID,
      },
      onEvent: (event) => {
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
            navigation.navigate('/examples/google-admob-interstitial-ad-landing');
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
        }
      },
      onError: (error) => {
        console.error('광고 불러오기 실패', error);
      },
    });

    return cleanup;
  }, [navigation]);

  const showAd = useCallback(() => {
    if (GoogleAdMob.showAdMobInterstitialAd.isSupported() !== true) {
      return;
    }

    GoogleAdMob.showAdMobInterstitialAd({
      options: {
        adUnitId: AD_UNIT_ID,
      },
      onEvent: (event) => {
        switch (event.type) {
          case 'requested':
            console.log('광고 보여주기 요청 완료');
            break;
        }
      },
      onError: (error) => {
        console.error('광고 보여주기 실패', error);
      },
    });
  }, []);

  useFocusEffect(loadAd);

  return (
    <View>
      <Text>
        {adLoadStatus === 'not_loaded' && '광고 로드 하지 않음 '}
        {adLoadStatus === 'loaded' && '광고 로드 완료'}
        {adLoadStatus === 'failed' && '광고 로드 실패'}
      </Text>

      <Button onPress={showAd} disabled={adLoadStatus !== 'loaded'}>Show Ad</Button>
    </View>
  );
}
```

### 예제 앱 체험하기

[apps-in-toss-examples](https://github.com/toss/apps-in-toss-examples) 저장소에서 [with-interstitial-ad](https://github.com/toss/apps-in-toss-examples/tree/main/with-interstitial-ad) 코드를 내려받거나, 아래 QR 코드를 스캔해 직접 체험해 보세요.
