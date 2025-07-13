## 문제 상황
- 기존 Next 프로젝트에서 local font를 사용해 Pretendard 폰트롤 가져와 사용했음
- Variable 폰트를 사용했고 woff2 타입을 사용
- 하지만 LCP가 2.3s로 초기 로딩 성능이 좋지 않았음

## 시행착오 1
- Next에서 스플리팅을 해줄까 싶어 weight별 폰트를 따로 가져와봤음
```ts
const pretendard = localFont({
  src: [
    { path: '../../public/fonts/Pretendard-Thin.woff2', weight: '100' },
    { path: '../../public/fonts/Pretendard-ExtraLight.woff2', weight: '200' },
    { path: '../../public/fonts/Pretendard-Light.woff2', weight: '300' },
    { path: '../../public/fonts/Pretendard-Regular.woff2', weight: '400' },
    { path: '../../public/fonts/Pretendard-Medium.woff2', weight: '500' },
    { path: '../../public/fonts/Pretendard-SemiBold.woff2', weight: '600' },
    { path: '../../public/fonts/Pretendard-Bold.woff2', weight: '700' },
    { path: '../../public/fonts/Pretendard-ExtraBold.woff2', weight: '800' },
    { path: '../../public/fonts/Pretendard-Black.woff2', weight: '900' },
  ],
  display: 'swap',
  variable: '--font-pretendard',
});
```
- 하지만 LCP가 5.9s라는 처참한 결과 발생. 
- 스플리팅을 해주지 않고 오히려 따로따로 받아와서 더 오래 걸린 듯 함

## 시행착오 2
- 그러면 자주 쓰이는 weight만 바로 받아오고, 우선순위가 낮은 weight는 천천히 받아오도록 함
- 초기 로딩을 빠르게 하면서도 FOUT를 최소화 하도록 기대
- 하지만 LCP 3.1s로 생각보다 성능이 좋지 않았다.
- [Next 문서](https://nextjs.org/docs/app/api-reference/components/font#local-fonts)에 나온대로 variable 폰트를 사용해야 성능이 제일 좋아보였다.

## 시행착오 3
- Variable 폰트를 쓰면서도 성능을 최적화 하기 위해 subset 폰트를 사용해봤다
- 브라우저에서 필요한 폰트만 초기에 가져오고, 추가로 필요한 폰트가 있으면 동적으로 받아오도록 했다.
- 그 결과 LCP가 0.8s로 65% 개선했고,
- 폰트 파일 크기도 2058kb에서 평균 263.5kb로 87% 감소로 빠르게 폰트를 로드하여 FOUT를 최소화했다.