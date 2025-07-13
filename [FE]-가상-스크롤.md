## 문제 상황
- 무한 스크롤로 아이템이 많아질수록 성능 저하 발생
- 다른 페이지를 다녀온 후 리스트 초기 렌더링 시간이 매우 길어짐
- 기존 성능 지표(4x 성능 제한, 1000개의 아이템)
  - DOM node 수: 1000개
  - FPS:  30fps 내외
  - 초기 리렌더링 시간: 약 1640ms

https://github.com/user-attachments/assets/1703272b-8649-4cd9-9ca9-b1b0c7a9548a

## 가상 스크롤 도입
- 춘이네 비서실 프로젝트에서는 스크롤 범위가 특정 컨테이너가 아닌 윈도우 전체이기 때문에 일반적인 가상 스크롤 라이브러리는 제한됐음
- [react-virtualized](https://github.com/bvaughn/react-virtualized)에서 지원하는 WindowScroller로 해결이 가능해보임

## 성능 이슈 발생
- react-virtualized를 사용하여 가상 스크롤을 도입 후 성능 측정(4배 성능 제한, 1000개의 아이템)
  - DOM node 수: 20개 내외
  - FPS: 25~30fps
  - 초기 리렌더링 시간: 약 300ms
- 초기 리렌더링 시간이 오래 걸리는 이슈는 해결했지만, 스크롤 시 성능은 오히려 하락함

## 시행착오 1: position 대신 transform을 사용하는 라이브러리로 교체
- [react-virtualized](https://github.com/bvaughn/react-virtualized)는 position과 top 속성으로 아이템 위치를 계산하여 렌더링함
→ 해당 방식은 스크롤 시 계산 비용이 높을 것으로 판단
- [@tanstck/react-virtual](https://github.com/TanStack/virtual)에서 제공하는 useWindowVirtualizer는 transform 기반으로 랜더링
→ GPU 가속이 적용되어 더 나은 스크롤 성능을 기대하며 라이브러리를 교체
- 개선 성능 지표(4배 성능 제한, 1000개의 아이템)
  - DOM node 수: 20개 내외
  - FPS: 35~40fps
  - 초기 리렌더링 시간: 약 293ms
- 기존 보다 개선된 성능을 보였지만, 여전히 스크롤 성능이 좋지 않음

## 시행착오2: will-change 속성 적용
- will-change 속성을 사용하여 transform 최적화를 시도해봄
- 하지만 큰 차이가 없었음

## 시행착오3: 렌더링 아이템 메모이제이션 (유의미한 개선)
- 리스트에서 렌더링하는 아이템에 메모이제이션을 적용
-> 스크롤 시 불필요한 리렌더링 방지
- 개선 성능 지표(4배 성능 제한, 1000개의 아이템)
  - DOM node 수: 20개 내외
  - FPS: 55~60fps
  - 초기 리렌더링 시간: 약 215ms

## 성과
- FPS: 30fps -> 55 ~ 60fps로 약 1.8 ~ 2배 향상
- 초기 렌더링 시간: 1640ms -> 215ms로 87% 성능 개선

대량의 아이템을 렌더링하는 리스트에서도 가상 스크롤을 적용하여 빠른 스크롤 성능과 초기 렌더링을 달성할 수 있었음