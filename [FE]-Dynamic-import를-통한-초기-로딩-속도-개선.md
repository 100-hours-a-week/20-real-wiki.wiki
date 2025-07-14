## 문제 상황
- MarkdownViewer 컴포넌트에서 사용하는 react-syntax-highlighter 등의  
  플러그인으로 인해 초기 번들 사이즈가 커지고, 페이지 로딩 속도가 느려짐
- 모든 페이지에서 해당 기능이 필요하진 않은 상황

## 해결 방안
- Dynamic import를 통해 해당 기능이 필요한 상황에서만 import
- react-syntax-highlighter에서 꼭 필요한 언어만 import

## 성과
초기 번들 사이즈 49.8% 감소, LCP 15% 개선
