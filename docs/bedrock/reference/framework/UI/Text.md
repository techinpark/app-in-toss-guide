# Text

- Source: https://developers-apps-in-toss.toss.im/bedrock/reference/framework/UI/Text.md
- Summary: Bedrock 프레임워크 레퍼런스 문서입니다.

`Text` 컴포넌트를 이용해서 글자를 화면에 표시할 수 있어요.\
예를 들어, 아래 코드는 안녕하세요라는 글자를 화면에 표시하는 예제에요.

```tsx
import { Text } from "react-native";

export default function TextPage() {
  return <Text>안녕하세요</Text>;
}
```

에러 메시지는 다음과 같아요. 글자를 화면에 표시하려면 반드시 `Text` 컴포넌트를 사용해야 해요.

```
Error: Text strings must be rendered within a <Text> component.
```
