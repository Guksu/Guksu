<a href="https://guksu.github.io/GuksuJip/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/guksujip-banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/guksujip-banner-light.svg" />
    <img alt="Guksu · 김종민" src="./assets/guksujip-banner-light.svg" width="100%" />
  </picture>
</a>

[포트폴리오](https://guksu.github.io/GuksuJip/) · [블로그](https://guksulog.com) · [이메일](mailto:yung3152@gmail.com)

4년 동안 프론트엔드를 중심으로 이커머스, 예약 서비스, 어드민을 만들고 운영했습니다. 최근에는 MAU 15만 명 이커머스의 프론트엔드를 혼자 맡아 기술 선택과 구조 개선까지 담당했습니다.

일하면서 반복해서 겪는 불편은 직접 도구를 만들어 해결합니다. 개인 프로젝트에서는 기획부터 화면, 서버, DB 설계까지 맡아 iOS 앱을 출시했습니다. 구현과 테스트 작성에는 AI를 쓰고, 설계와 최종 확인은 직접 합니다.

## AI로 개발할 때 쓰는 도구

- **[suta](https://github.com/Guksu/suta)**: AI가 비슷한 UI를 반복해서 만드는 문제를 줄이려고 만든 스킬입니다. UI 패턴 58개와 접근성 가이드를 모아 두고, 수정한 화면을 검사합니다. [데모](https://guksu.github.io/suta/) · [글](https://guksulog.com/recipes/36)
- **[guksu-harness](https://github.com/Guksu/guksu-harness)**: Claude Code와 Codex가 프로젝트 규칙을 따르도록 지침과 실행 제한 훅을 묶어 둔 플러그인입니다. [npm](https://www.npmjs.com/package/guksu-harness)
- **[gimi](https://github.com/Guksu/gimi)**: 코드 리뷰 전에 바뀐 함수의 사용처, PR과 이슈의 요구사항, 커밋 이력을 함께 모아 확인하는 스킬입니다. [글](https://guksulog.com/recipes/37)

## 웹·웹뷰 도구와 글

- **[qa-recorder](https://github.com/Guksu/qa-recorder)**: 개발 환경에서 재현되지 않는 오류를 보려고 만든 도구입니다. 화면 변화와 네트워크, 콘솔 기록을 HTML 파일 하나로 묶어 공유하며 사내 어드민에 적용했습니다. [데모](https://guksu.github.io/qa-recorder/) · [npm](https://www.npmjs.com/package/qa-recorder)
- **[wvkit](https://github.com/Guksu/wvkit)**: 모바일 웹뷰에서 자주 깨지는 스크롤, 입력창, 당겨서 새로고침을 다루는 UI 라이브러리입니다.
- 글: [iOS 웹뷰에서 video 태그를 다루며 겪은 것들](https://guksulog.com/recipes/23) · [배포했는데 왜 이전 버전이 보일까](https://guksulog.com/recipes/28) · [iOS 26 홈 화면 웹앱의 쿠키가 사라졌다](https://guksulog.com/recipes/35)

## 만든 앱

- **[먹로그](https://apps.apple.com/kr/app/%EB%A8%B9%EB%A1%9C%EA%B7%B8-muklog/id6782955594)**: 함께 다닌 맛집을 기록하고 추천받는 iOS 앱입니다. 화면과 서버, DB를 설계해 App Store에 출시했습니다. [소개](https://guksu.github.io/GuksuJip/#/menu/muklog)
- **[데일리디저트](https://apps.apple.com/kr/app/id6825203545)**: 디저트 사진으로 캐릭터 스티커를 만들어 달력을 꾸미는 iOS 앱입니다. 화면과 서버, DB를 설계해 App Store에 출시했습니다. [소개](https://guksu.github.io/GuksuJip/#/menu/daily-dessert)
- **[Been a While](https://apps.apple.com/kr/app/been-a-while-remember-time/id6816407689)**: 가끔 돌아오는 집안일을 마지막으로 언제 했는지 기록하고 알림을 받는 iPhone 앱입니다. [소개](https://guksu.github.io/beenawhile-site/)

<details>
<summary>그 밖에 만든 것</summary>

- **[tokkaebi](https://github.com/Guksu/tokkaebi)**: 로컬 기록으로 Claude Code 토큰 사용량과 비용을 집계하는 CLI · [npm](https://www.npmjs.com/package/tokkaebi)
- **[글빨](https://github.com/Guksu/geulppal)**: Claude가 쓴 한국어 문장의 번역투와 어색한 표현을 다듬는 스킬
- **[FoldLab](https://github.com/Guksu/FoldLab)**: 폴더블 기기의 접힘과 분할 상태별 레이아웃을 검사하는 디버거
- **[NoodleLens](https://github.com/Guksu/NoodleLens)**: 웹페이지 요소의 스타일과 레이아웃 정보를 모아 AI에게 묻는 Chrome 확장 프로그램
- **[video-encoder](https://github.com/Guksu/video-encoder)**: 서버에 올리지 않고 브라우저에서 영상을 압축하는 웹 앱
- **[builbook](https://builbook.vercel.app)**: 회차별 원고와 인물, 설정을 함께 관리하는 웹소설 에디터

</details>

## 기술

- **Frontend**: TypeScript, React, Next.js, React Native(Expo), Tailwind CSS, TanStack Query
- **Backend**: Node.js, NestJS, PostgreSQL, Supabase
- **Infra & Test**: AWS(EC2, S3, CloudFront), GitHub Actions, GitLab CI, Vitest, Playwright, Sentry
