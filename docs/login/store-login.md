# 파트너사 로그인 연동하기

- Source: https://developers-apps-in-toss.toss.im/login/store-login.md

파트너사 서비스에 토스 로그인을 연동해보세요.

## 시작하기

로그인 연동을 위해서는 사전 셋팅이 필요해요.\
아래 정보들을 cert.support@toss.im 으로 전달해주세요.

파트너사 로그인 어드민 페이지는 없습니다.

| 목록         | 설명                    |
|-------------|-------------------------|
| 웹/앱 여부        | 웹, 앱, 둘 다            |
| 회원 관리 키      | CI, e-mail, 휴대폰번호 등 |
| 사용자의 권한 목록 | 이름, 이메일 등 필요한 권한을 아래에서 선택해주세요 |
| 로고 이미지       | 원형, 600px x 600px 권장드려요 |
| 약관 목록         | 약관 제목과 약관 URL, 필수 여부를 보내주세요 |
| redirect\_uri     | 완료 후 보내질 화면 url 을 입력해주세요     |
| 연동 예정인 앱 버전 | 파트너사 앱에도 도입할 경우 해당됩니다       |
| 로그인 연결 끊기 API 사용 유무 | default 는 사용안함으로 설정되요 |
| 네트워크 정보      | VPN 사용 유무나 개발환경에서 사용 시 별도 등록이 필요해요 |

### 개발을 위한 키 확인하기

연동을 위해서는 아래 정보들을 받아야해요.\
위 정보들을 메일로 보내주시면 토스 로그인 담당자가 직접 회신해드립니다.

* clientId
* clientSecret
* 복호화 키

앱인토스용 로그인의 clientId, 복호화 키와 상이합니다.\
앱인토스용 로그인이 아니기 때문에 mTLS 인증서 적용이 불필요해요.\
앱인토스용 로그인과 동일한 userKey 사용을 위해서는 앱인토스 콘솔에서 연동해주세요.

## API 공통규격 확인하기

### 도메인 정보

https://oauth2.cert.toss.im

### API 공통 응답

**성공**

```json
// 성공일 경우 resultType이 SUCCESS로 설정되며 해당 API의 응답이 success 하위에 적재됩니다.
{
   "resultType":"SUCCESS",
   "success":{
      "sample":"data"
   }
}
```

**실패**

```json
// 실패일 경우 resultType 이 FAIL로 설정되며 해당 실패 사유가 error 하위에 적재됩니다.
{
   "resultType":"FAIL",
   "error":{
      "errorCode":"INVALID_PARAMETER",
      "reason":"요청에 실패했습니다."
   }
}
```

## 개발하기

## 1. 인가 코드 받기

사용자의 인증을 요청합니다.\
사용자의 인증에 성공하면 인가 코드를 redirect\_uri 에 포함시켜 redirect 시켜요.

* Content-type : application/json
* Method : `GET`
* URL : `/authorize`

인가코드의 유효시간은 10분입니다.

**요청**
| 이름 | 타입 | 필수값 여부 | 설명 |
|------|------|------|------|
|grant\_type|string|Y|인가방법|
|client\_id|string|Y|사전에 발급 받은 client\_id|
|redirect\_uri|string|Y|인가 코드를 전달받을 서비스 서버의 URI|
|response\_type|string|Y|code 로 고정|
|scope|string|N|획득하고자 하는 권한(e.g. user\_name)|
|state|string|N|CSRF 공격 방지 토큰. redirect\_uri 에 포함되어 redirect 됩니다|
|intentUnsupported|string|N|안드로이드 웹뷰에서 intent 파싱이 되지 않는 버전 구분|
|policy|string|N|OAuth 로그인 연동 동선 구분 =`LOGIN` 으로 갑 고정 필요 |
|app|string|N|브라우저에 세션이 남아 있어도, 토스앱을 거치도록 강제하는 옵션.  requires 로 주면 강제됩니다.|
|flow|string|N|브라우저에 세션을 무시하고 동작하도록 하는 옵션. ignore\_session 으로 주면 세션이 무시됩니다.|

**성공 응답**\
성공시 요청 파라미터의 redirect\_uri 로 HTTP 302 redirect 하며 응답이 리턴 됩니다.
| 이름 | 타입 | 필수 | 설명 |
|-----|-----|-----|-----|
|code|string|Y|AccessToken 획득을 위한 인가 코드|
|state|string|N|요청 파라미터로 넣어주신 state 값|

**실패 응답**\
실패시 요청 파라미터의 redirect\_uri 로 HTTP 302 redirect 하며 응답이 리턴 됩니다.
| 이름 | 타입 | 필수 | 설명 |
|-----|-----|-----|-----|
|error|string|Y|에러 코드|
|error\_description|string|N|에러 메시지|
|state|string|N|요청 파라미터로 넣어주신 state 값|

```
// 포맷
https://oauth2.cert.toss.im/authorize?grant_type=$grant_type&client_id=$client_id&response_type=code&redirect_uri=$redirect_uri

// 예시
https://oauth2.cert.toss.im/authorize?grant_type=authorization_code&client_id=wnjo5yivr4ftuwlea93n4zazzzszx22o&response_type=code&redirect_uri=https://toss.im
```

## 2. AccessToken 받기

사용자 정보 조회 API 를 사용하기 위한 접근 토큰을 발급합니다.

* Content-type : application/json
* Method : `POST`
* URL : `/token`

AccessToken 유효시간은 1시간이에요.

**요청**
| 이름 | 타입 | 필수값 여부 | 설명 |
|------|------|------|------|
|client\_id|string|Y|사전에 발급 받은 client\_id|
|grant\_type|string|Y|authorization\_code 로 고정|
|code|string|Y|인가코드받기에서 획득한 code|
|client\_secret|string|Y|사전에 발급 받은 client\_secret|
|redirect\_uri|string|Y|인가코드받기에서 넘겨준 uri|

**요청 예시**

```
// 포맷
curl --request POST 'https://oauth2.cert.toss.im/token' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--data-urlencode 'grant_type=authorization_code' \
--data-urlencode 'code=$code' \
--data-urlencode 'client_id=$client_id' \
--data-urlencode 'client_secret=$client_secret' \
--data-urlencode 'redirect_uri=$redirect_uri'

// 예시
curl --request POST 'https://oauth2.cert.toss.im/token' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--data-urlencode 'grant_type=authorization_code' \
--data-urlencode 'code=fKjvI8ILZcj3Q8gX-8lFM2weU-_0Z0tLsNK_OiPG6iCWh0wpQW5QPAL_KLGGj8br3gGeu3kyv37tf2iZPDhNGKzza72_4FoAf8vdRHk4oK8-U5Cyb-hos412457jG8Rk' \
--data-urlencode 'client_id=3ezt6e1th86oday9phzz84u4ovng6ss' \
--data-urlencode 'client_secret={Client_secret}' \
--data-urlencode 'redirect_uri={redirect_uri}'
```

**성공 응답**
| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| token\_type | string | Y | bearer 로 고정 |
| access\_token | string | Y | AccessToken |
| refresh\_token | string | Y | RefreshToken |
| expires\_in | number | Y | 만료시간(초) |
| scope | string | Y | 인가된 scope(구분) |

```json
// 포맷
{
    "access_token": $access_token,
    "scope": $scope,
    "token_type": "Bearer",
    "expires_in": $expires_in
}

// 예시
{
    "access_token":"eyJraWQiOiJjZXJ0IiwiYWxnIjoiUlMyNTYifQ.eyJzdWIiOiJtMHVmMmhaUmpJTnNEQTdLNHVuVHhMb3IwcWNSa2JNPSIsImF1ZCI6IjNlenQ2ZTF0aDg2b2RheTlwOWN1eTg0dTRvdm5nNnNzIiwibmJmIjoxNzE4MjU0ODM2LCJzY29wZSI6WyJ1c2VyX2NpIiwidXNlcl9iaXJ0aGRheSIsInVzZXJfbmF0aW9uYWxpdHkiLCJ1c2VyX25hbWUiLCJ1c2VyX3Bob25lIiwidXNlcl9nZW5kZXIiXSwiaXNzIjoiaHR0cHM6Ly9jZXJ0LnRvc3MuaW0iLCJleHAiOjE3MTgyNTg0MzYsImlhdCI6MTcxODI1NDgzNiwianRpIjoiMTJkYjYwZjYtMjEzYS00NWQ3LTllOTItODBjMzBdseY2JkMGQ3In0.W1cjoeMN8pd3Jqgh6h8YzSVQ1PUNldulJJgy6bgH1AoDbv5xFTlBLzz9Slb_u52zUpyZbhglwblQmNJs7GT6-us7XtfxSGxTUY3ORqIhF_PPGQ6soi_Qgsi-hmX165CCAilf8cltSTTuTt8xOiEbLuSTY-cecxo7SkPUonQ_0v4_Ik0kwOiOBuYZyuch3KmlYQZTqsJmxlwJAPB8M9tZTtDpLOv9MEPU35YS7CZyN0l7lwn1EKrDHJdzA5CnstqEdz2I0eREmMgZoG9mSEybgD4NtPmVJos6AJerUGgSmzP_TwwlybVATuGpnAUmH1idaZJ-MHZJhUhR82z4zTn3bw",
    "refresh_token":"xNEYPASwWw0n1AxZUHU9KeGj8BitDyYo4wi8rpfkUcJwByVxpAdUzwtIaWGVL6vHdrXLCxIlHAQRPF9hHnFleTsHkqUXzc-_78sD_r1Uh5Ff9UCYfArx8LTn1Vk99dDb",
    "scope":"user_ci user_birthday user_nationality user_name user_phone user_gender",
    "token_type":"Bearer",
    "expires_in":3599
}
```

**실패 응답**\
인가 코드가 만료되었거나 동일한 인가 코드로 AccessToken 을 중복으로 요청할 경우

```json
{
    "error":"invalid_grant"
}
```

```json
{
    "resultType":"FAIL",
    "error":{
        "errorCode":"INTERNAL_ERROR",
        "reason":"요청을 처리하는 도중에 문제가 발생했습니다."
    }
}
```

## 3. AccessToken 재발급 받기

사용자 정보 조회 API 를 사용하기 위한 접근 토큰을 재발급합니다.

* Content-type : application/json
* Method : `POST`
* URL : `/token`

refreshToken 유효시간은 1일이에요.

**요청**
| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| client\_id | string | Y | 사전에 발급 받은 client\_id |
| grant\_type | string | Y | refresh\_token 로 고정 |
| refresh\_token | string | Y | 2 에서 획득한 RefreshToken |
| client\_secret | string | Y | 사전에 발급 받은 client\_secret |

```
요청 예시 입력
// 포맷
curl --request POST 'https://oauth2.cert.toss.im/token' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--data-urlencode 'grant_type=refresh_token' \
--data-urlencode 'refresh_token=$refresh_token' \
--data-urlencode 'client_id=$client_id' \
--data-urlencode 'client_secret=$client_secret' \
--data-urlencode 'redirect_uri=$redirect_uri'

// 예시
curl --request POST 'https://oauth2.cert.toss.im/token' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--data-urlencode 'grant_type=refresh_token' \
--data-urlencode 'refresh_token=xNEYPASwWw0n1AxZUHU9KeGj8BitDyYo4wi8rpfkUcJwByVxpAdUzwtIaWGVL6vHdrXLCxIlHAQRPF9hHnFleTsHkqUXzc-_78sD_r1Uh5Ff9UCYfArx8LTn1Vk99dDb' \
--data-urlencode 'client_id=3ezt6e1th86oday9p9cuy84u4bbng6ss' \
--data-urlencode 'client_secret={Client_secret}' \
--data-urlencode 'redirect_uri={redirect_uri}'
```

**성공 응답**
| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| token\_type | string | Y | bearer 로 고정 |
| access\_token | string | Y | AccessToken |
| refresh\_token | string | Y | RefreshToken |
| expires\_in | number | Y | 만료시간(초) |
| scope | string | Y | 인가된 scope(구분) |

**실패 응답**
| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| error | string | Y | 에러 코드 |
| error\_description | string | Y | 에러 메시지 |

## 4. 사용자 정보 받기

사용자 정보를 조회합니다.\
DI는 null 로 내려가며 횟수 제한없이 호출이 가능해요.\
개인정보 보호를 위해 암호화된 형태로 제공합니다.

* Content-type : application/json
* Method : `GET`
* URL : `/api-partner/v1/apps-in-toss/user/oauth2/login-me`

앱인토스용 로그인 시의 userKey와는 다른 userKey가 내려가요.\
동일한 사업자의 경우 동일한 userKey가 내려가도록 7월에 수정될 예정이니 참고해주세요.

**요청 헤더**
| 이름          | 타입    | 필수값 여부 | 설명                                                                 |
|---------------|---------|--------------|----------------------------------------------------------------------|
| Authorization | string  | Y            | AccessToken으로 인증 요청  `Authorization: Bearer ${AccessToken}` |

```
// 포맷
curl --request GET 'https://oauth2.cert.toss.im/oauth2/api/login/user/me/without-di' \
--header 'Authorization: Bearer $access_token'

// 예시
curl --request GET 'https://oauth2.cert.toss.im/oauth2/api/login/user/me/without-di' \
--header 'Authorization: Bearer eyJraWQiOiJjZXJ0IiwiYWxnIjoiUlMyNTYifQ.eyJzdWIiOiJtMHVmMmhaUmpJTnNEQTdLNHVuVHhMb3IwcWNSa2JNPSIsImF1ZCI6IjNlenQ2ZTF0aDg2b2RheTlwOWN1eTg0dTRvdm5nNnNzIiwibmJmIjoxNzE4MjU0ODM2LCJzY29wZSI6WyJ1c2VyX2NpIiwidXNlcl9iaXJ0aGRheSIsInVzZXJfbmF0aW9uYWxpdHkiLCJ1c2VyX25hbWUiLCJ1c2VyX3Bob25lIiwidXNlcl9nZW5kZXIiXSwiaXNzIjoiaHR0cHM6Ly9jZXJ0LnRvc3MzzW0iLCJleHAiOjE3MTgyNTg0MzYsImlhdCI6MTcxODI1NDgzNiwianRpIjoiMTJkYjYwZjYtMjEzYS00NWQ3LTllOTItODBjzeBmY2JkMGQ3In0.W1cjoeMN8pd3Jqgh6h8YzSVQ1PUNldulJJgy6bgH1AoDbv5xFTlBLwk9Slb_u52zUpyZbhglwblQmNJs7GT6-us7XtfxSGxTUY3ORqIhF_PPGQ6soi_Qgsi-hmX165CCAilf8cltSTTuTt8xOiEbLuSTY-cecxo7SkPUonQ_0v4_Ik0kwOiOBuYZyuch3KmlYQZTqsJmxlwJAPB8M9tZTtDpLOv9MEPU35YS7CZyN0l7lwn1EKrDHJdzA5CnstqEdz2I0eREmMgZoG9mSEybgD4NtPmVJos6AJerUGgSmzP_TwwlybVATuGpnAUmH1idaZJ-MHZJhUhR82z4zTn3bw'

```

**성공 응답**
| 이름 | 타입 | 필수 | 암호화 여부 | 설명 |
| --- | --- | --- | --- | --- |
| userKey | number | Y |  | 유저식별자 |
| scope | string | Y |  | 인가된 scope(구분) |
| agreedTerms | list | Y |  | 동의한 약관 목록 |
| policy | string | Y |  | OAuth 로그인 연동 동선 구분 =`LOGIN`으로 값 고정 필요 |
| certTxId | string | N |  | 회원가입인 경우, 본인확인 식별자. 앱인토스 파트너사의 경우 해당사항 없음 |
| ci | string |  | Y | CI |
| name | string |  | Y | 이름 |
| phone | string |  | Y | 휴대전화번호 |
| gender | string |  | Y | 성별(MALE/FEMALE) |
| nationality | string |  | Y | 내/외국인여부(LOCAL/FOREIGNER) |
| birthday | string |  | Y | 생년월일(yyyyMMdd) |
| email | string |  | Y | 이메일 (점유인증 하지 않은 이메일 정보) |

```json
// 예시
{
    "resultType":"SUCCESS",
    "success":{
        "userKey":443731104,
        "scope":"user_ci,user_birthday,user_nationality,user_name,user_phone,user_gender",
        "agreedTerms":[],
        "policy":"AUTO_SELECT",
        "certTxId":"ad052b57-dc8f-4cdb-a6e2-7b494e28b5ec",
        "name":"ENCRYPTED_VALUE",
        "phone":"ENCRYPTED_VALUE",
        "birthday":"ENCRYPTED_VALUE",
        "ci":"ENCRYPTED_VALUE",
        "di":null,
        "gender":"ENCRYPTED_VALUE",
        "nationality":"ENCRYPTED_VALUE",
        "email":null
    }
}
```

**실패 응답**\
유효하지 않은 토큰을 사용할 경우, 현재 사용 중인 access\_token의 유효시간을 확인하고 재발급을 진행해주세요.

```json
// 예시
{
    "error":"invalid_grant"
}
```

**서버 에러 응답 예시**\
| errorCode      | 설명                       |
|----------------|---------------------------|
| INTERNAL\_ERROR | 내부 서버 에러              |
| USER\_KEY\_NOT\_FOUND | 로그인 서비스에 접속한 유저 키 값을 찾을 수 없음 |
| USER\_NOT\_FOUND | 토스 유저 정보를 찾을 수 없음 |
| BAD\_REQUEST\_RETRIEVE\_CERT\_RESULT\_EXCEEDED\_LIMIT | 조회 가능 횟수 초과  동일한 토큰으로 `/api/login/user/me/without-di` API 조회하면 정상적으로 조회되나, di 필드는 null 값으로 내려감 |

```json
// 예시
{
    "resultType":"FAIL",
    "error":{
        "errorCode":"INTERNAL_ERROR",
        "reason":"요청을 처리하는 도중에 문제가 발생했습니다."
    }
}
```

## 5. 사용자 정보 복호화하기

이메일로 받은 `복호화 키`와 `AAD(Additional Authenticated DATA)` 로 진행해주세요.

**암호화 알고리즘**

* AES 대칭키 암호화
* 키 길이 : 256비트
* 모드 : GCM
* AAD : 복호화 키와 함께 이메일로 전달드립니다.

**데이터 교환방식**

* 암호화된 데이터의 앞 부분에 IV/NONCE 값을 첨부하여 드립니다.
* 복호화할 때는 암호화된 데이터의 앞 부분에서 IV/NONCE 값을 추출하여 사용하시길 바랍니다.

**복호화 샘플 코드**

```kotlin
import java.util.Base64
import javax.crypto.Cipher
import javax.crypto.spec.GCMParameterSpec
import javax.crypto.spec.SecretKeySpec

class Test {
    fun decrypt(
        encryptedText: String,
        base64EncodedAesKey: String,
        add: String,
    ): String {
        val IV_LENGTH = 12
        val decoded = Base64.getDecoder().decode(encryptedText)
        val cipher = Cipher.getInstance("AES/GCM/NoPadding")
        val keyByteArray = Base64.getDecoder().decode(base64EncodedAesKey)
        val key = SecretKeySpec(keyByteArray, "AES")
        val iv = decoded.copyOfRange(0, IV_LENGTH)
        val nonceSpec = GCMParameterSpec(16 * Byte.SIZE_BITS, iv)

        cipher.init(Cipher.DECRYPT_MODE, key, nonceSpec)
        cipher.updateAAD(add.toByteArray())

        return String(cipher.doFinal(decoded, IV_LENGTH, decoded.size - IV_LENGTH))
    }
}
```

```php
<?php

class Test {
    public function decrypt($encryptedText, $base64EncodedAesKey, $add) {
        $IV_LENGTH = 12;
        $decoded = base64_decode($encryptedText);
        $keyByteArray = base64_decode($base64EncodedAesKey);
        $iv = substr($decoded, 0, $IV_LENGTH);
        $ciphertext = substr($decoded, $IV_LENGTH);

        $tag = substr($ciphertext, -16);
        $ciphertext = substr($ciphertext, 0, -16);

        $decrypted = openssl_decrypt(
            $ciphertext,
            'aes-256-gcm',
            $keyByteArray,
            OPENSSL_RAW_DATA,
            $iv,
            $tag,
            $add
        );

        return $decrypted;
    }
}

// 사용 예제
$test = new Test();
$encryptedText = "Encrypted Text"; // Encrypted Text 입력
$base64EncodedAesKey = "Key"; // Key 입력
$add = "TOSS";

$result = $test->decrypt($encryptedText, $base64EncodedAesKey, $add);
echo $result;

?>
```

```java
public class Test {
    public String decrypt(
        String encryptedText,
        String base64EncodedAesKey,
        String add
    ) throws Exception {
        final int IV_LENGTH = 12;
        byte[] decoded = Base64.getDecoder().decode(encryptedText);
        Cipher cipher = Cipher.getInstance("AES/GCM/NoPadding");
        byte[] keyByteArray = Base64.getDecoder().decode(base64EncodedAesKey);
        SecretKeySpec key = new SecretKeySpec(keyByteArray, "AES");
        byte[] iv = new byte[IV_LENGTH];
        System.arraycopy(decoded, 0, iv, 0, IV_LENGTH);
        GCMParameterSpec nonceSpec = new GCMParameterSpec(16 * Byte.SIZE, iv);

        cipher.init(Cipher.DECRYPT_MODE, key, nonceSpec);
        cipher.updateAAD(add.getBytes());

        byte[] decrypted = cipher.doFinal(decoded, IV_LENGTH, decoded.length - IV_LENGTH);
        return new String(decrypted);
    }
}
```

## 6. 로그인 끊기

발급받은 AccessToken을 더 이상 사용하지 않거나 사용자의 요구에 의해 만료시킬 경우 토큰을 삭제(만료)해주세요.

* Content-type : application/json
* Method : `POST`
* URL : `/api/login/access/remove`

**AccessToken 으로 로그인 연결 끊기**

```
// 포맷
curl --request POST 'https://oauth2.cert.toss.im/oauth2/api/login/access/remove' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer $access_token'

// 예시
curl --request POST 'https://oauth2.cert.toss.im/oauth2/api/login/access/remove' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer eyJraWQiOiJjZXJ0IizzYWxnIjoiUlMyNTYifQ.eyJzdWIiOiJtMHVmMmhaUmpJTnNEQTdLNHVuVHhMb3IwcWNSa2JNPSIsImF1ZCI6IjNlenQ2ZTF0aDg2b2RheTlwOWN1eTg0dTRvdm5nNnNzIiwibmJmIjoxNzE4MjU0ODM2LCJzY29wZSI6WyJ1c2VyX2NpIiwidXNlcl9iaXJ0aGRheSIsInVzZXJfbmF0aW9uYWxpdHkiLCJ1c2VyX25hbWUiLCJ1c2VyX3Bob25lIiwidXNlcl9nZW5kZXIiXSwiaXNzIjoiaHR0cHM6Ly9jZXJ0LnRvc3MuaW0iLCJleHAiOjE3MTgyNTg0MzYsImlhdCI6MTcxODI1NDgzNiwianRpIjoiMTJkYjYwZjYtMjEzYS00NWQ3LTllOTItODBjMzBmY2JkMGQ3In0.W1cjoeMN8pd3Jqgh6h8YzSVQ1PUNldulJJgy6bgH1AoDbv5xFTlBLwk9Slb_u52zUpyZbhglwblQmNJs7GT6-us7XtfxSGxTUY3ORqIhF_PPGQ6soi_Qgsi-hmX165CCAilf8cltSTTuTt8xOiEbLuSTY-cecxo7SkPUonQ_0v4_Ik0kwOiOBuYZyuch3KmlYQZTqsJmxlwJAPB8M9tZTtDpLOv9MEPU35YS7CZyN0l7lwn1EKrDHJdzA5CnstqEdz2I0eREmMgZoG9mSEybgD4NtPmVJos6AJerUGgSmzP_TwwlybVATuGpnAUmH1idaZJ-MHZJhUhR82z4zTn3bw'

```

**userKey 를 이용하여 고객사에서 새로운 access\_token을 발급 후 로그인 연결 끊기**\
Client Credentials Grant (클라이언트 자격증명 승인 방식) 방식으로 획득한 access\_token을 사용 : 권한이 있는 Client에서 로그인 연결 해제를 요청하고 있는지를 검증하기 위해 client\_credentials 방식으로 고객사에서 access\_token을 발급해서 특정 사용자의 로그인 연결을 끊는 방식

연결 끊기 요청의 키로 userKey를 사용하기 때문에 유저 연결 관리를 위해 사용자의 userKey 개별적으로 보관 필요\
scope에 연결 끊기 요청을 사용할 수 있는 Client임이 설정되어 있어야 함(참고하여 사전 요청 필요)

1. access\_token 발급 요청 : 요청 시 scope에 `login:access_remove` 꼭 포함되어 있어야 함

* Content-type: application/x-www-form-urlencoded;charset=utf-8

요청
| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| grant\_type | string | Y | client\_credentials 로 고정 |
| client\_id | string | Y | 사전에 발급 받은 client\_id |
| client\_secret | string | Y | 사전에 발급 받은 client\_secret |
| scope | string | Y | login:access\_remove |

```
// 포맷
curl --request POST 'https://oauth2.cert.toss.im/token' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--data-urlencode 'grant_type=client_credentials' \
--data-urlencode 'client_id=$client_id' \
--data-urlencode 'client_secret=$client_secret' \
--data-urlencode 'scope=$scope'

// 예시
curl --request POST 'https://oauth2.cert.toss.im/token' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--data-urlencode 'grant_type=client_credentials' \
--data-urlencode 'client_id=56gnin234285rm8lq7tm6xl1jtlsevhm' \
--data-urlencode 'client_secret=7SzN7nMGlciRIt2MXndx534Dnskdi3v0po2h4Vunaf1ChP9L' \
--data-urlencode 'scope=login:access_remove'
```

```json
{
    "access_token": "eyJraWQiOiJjZXJ0IiwiYWxnIjoiUlMyNS3kdix.esk3XWIiOiI1NmduaW43ZjcyODVybThscTd0bTZ4bDFqdGVsNnZobSIsImF1ZCI6IjU2Z25pbjdmNzI4NXJtOGxxN3RtNnhsMWp0ZWw2dmhtIiwibmJmIjoxNzE5MTkzNDQ4LCJSoekch332syJsb2dpbjphY2Nlc3NfcmVtb3ZlIl0sImlzcyI6Imh0dHBzOi8vY2VydC1hbHBoYS50b3NzLmltIiwiZXhwIjoxNzE5MTk3MDQ4LCJpYXQiOjE3MTkxOTM0NDgsImp0aSI6IjZmYmMwMDhiLTc2MDUtNDc3OC1hYTZiLTBkMDZjYWMwZTU4MSJ9.GY7EzoEuarv0It5tmYu67fvJccsGqqd_mQ0CSJ36X5SG_DziF--8qNmenBlUUkd9JTfyp9DoVRH33ferpzcuUz6VL-zg1bHuylgORaz8WJiXlamdEjf0svx88sYZ__w5LBaVpu7BY8hkAv248mR0deyyvn5mF0COU2RoG-NFwee6LWQ7fnN3xhlFFKN7GJRrMf9uNF2z7sgNzLTRztAteeL7-XsV5-jXvf3MrKScuBiwA1MTj7_lZPPzHFYVWtP4rAywizaZTVk4fSdRSO__Uc__jETd6d5wYYf1gw-sNsaeRsCzrRGOiJTMq93DaQgQuCOothn3xNvNAYIMdcuaAw",
    "scope": "login:access_remove",
    "token_type": "Bearer",
    "expires_in": 3599
}
```

로그인 연결 끊기 scope를 사용할 수 있는 client가 아닌 경우

```json
{"error":"invalid_scope"}
```

2. 로그인 연결 끊기

* Content-type: Content-type: application/json;charset=utf-8

```
// 포맷
curl --request POST 'https://oauth2.cert.toss.im/oauth2/api/login/access/remove' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer $access_token' \
--data '{"userKey": $user_key}'

// 예시
curl --request POST 'https://oauth2.cert.toss.im/oauth2/api/login/access/remove' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer eyJraWQiOiJjZXJ0IizzYWxnIjoiUlMyNTYifQ.eyJzdWIiOiJtMHVmMmhaUmpJTnNEQTdLNHVuVHhMb3IwcWNSa2JNPSIsImF1ZCI6IjNlenQ2ZTF0aDg2b2RheTlwOWN1eTg0dTRvdm5nNnNzIiwibmJmIjoxNzE4MjU0ODM2LCJzY29wZSI6WyJ1c2VyX2NpIiwidXNlcl9iaXJ0aGRheSIsInVzZXJfbmF0aW9uYWxpdHkiLCJ1c2VyX25hbWUiLCJ1c2VyX3Bob25lIiwidXNlcl9nZW5kZXIiXSwiaXNzIjoiaHR0cHM6Ly9jZXJ0LnRvc3MuaW0iLCJleHAiOjE3MTgyNTg0MzYsImlhdCI6MTcxODI1NDgzNiwianRpIjoiMTJkYjXwZjYtMjEzYS00NWQ3LTllOTItODBjMzBmY2JkMGQ3In0.W1cjoeMN8pd3Jqgh6h8YzSVQ1PUNldulJJhysi3H1AoDbv5xFTlBLwk9Slb_u52zUpyZbhglwblQmNJs7GT6-us7XtfxSGxTUY3ORqIhF_PPGQ6soisiel_-hmX165CCAilf8cltSTTuTt8xOiEbLuSTY-cecxo7SkPUonQ_0v4_Ik0kwOiOBuYZyuch3KmlYTiskex4mx6wJAPB8M9tZTtDpLOv9MEPU35YS7CZyN0l7lwn1EKrDHJdzA5CnstqEdz2I0eREmMgZoG9mSEybgD3NtPmVJos6AJerUGgSmzP_TwwlybVATuGpnAUmH1idaZJ-MHZJhUhR82z4zTn3bw' \
--data '{"userKey": 443731103}'
```

```json
{
    "resultType": "SUCCESS",
    "success": {
        "userKey": 443731103 
    }
}
```

요청시 사용한 userKey로 연결된 유저가 없는 경우

```json
{
    "resultType": "FAIL",
    "error": {
        "errorType": 0,
        "errorCode": "USER_KEY_NOT_FOUND",
        "reason": "UserKeyNotFound",
        "data": {},
        "title": null
    }
}
```

요청시 사용한 access\_token의 scope에 로그인 연결 끊기가 포함되지 않은 경우

```json
{
    "resultType": "FAIL",
    "error": {
        "errorType": 0,
        "errorCode": "BAD_REQUEST_NOT_ALLOWED_SCOPE",
        "reason": "잘못된 요청입니다.",
        "data": {},
        "title": null
    }
}
```

## 7. 콜백을 통해 로그인 끊기

사용자가 토스앱 내에서 서비스와의 연결을 해제한 경우 가맹점 서버로 알려드려요.\
서비스에서 연결이 끊긴 사용자에 대한 처리가 필요한 경우 활용할 수 있어요.
콜백을 받을 URL과 basic Auth 헤더는 콘솔에서 입력할 수 있어요.\
서비스에서 직접 로그인 연결 끊기 요청을 호출한 경우 콜백이 호출되지 않아요.

**GET 방식**

* 요청 requestParam에 `userKey`와 `referrer`을 포함합니다.

```
// 포맷
curl --request GET '$callback_url?userKey=$userKey&referrer=$referrer'

// 예시
curl --request GET '$callback_url?userKey=443731103&referrer=UNLINK'
```

**POST 방식**

* 요청 body에 `userKey`와 `referrer`을 포함합니다.

```
// 포맷
curl --request POST '$callback_url' \
--header 'Content-Type: application/json' \
--data '{"userKey": $user_key, "referrer": $referrer}'

// 예시
curl --request POST '$callback_url' \
--header 'Content-Type: application/json' \
--data '{"userKey": 443731103, "referrer": "UNLINK"}'
```

referrer 은 연결 끊기 요청 경로에요.\
| referrer | 설명 |
|----------|------|
| `UNLINK` | 사용자가 앱에서 연결 끊기 |
| `WITHDRAWAL_TERMS` | 로그인 서비스 약관 철회 |
| `WITHDRAWAL_TOSS` | 토스 회원 탈퇴 |
