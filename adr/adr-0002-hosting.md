# ADR-0002 호스팅

- 상태: 채택
- 날짜: 2026-12-02

## 배경

- 사이트 주소는 `dorerama.donuthink.com`이다. `donuthink.com`의 DNS는 Cloudflare에서 관리한다.
- Cloudflare에서 `donuthink.com` 전체에 AI 크롤러 정책(검색 허용, 학습 차단, 에이전트 허용)을 정해 두었다. 이 기능은 도메인 트래픽이 Cloudflare 프록시를 거쳐야 쓸 수 있다([Cloudflare 문서](https://developers.cloudflare.com/ai-crawl-control/get-started/)).
- 프레임워크는 Next.js 정적 내보내기로 정했다([[ADR-0001 프레임워크|adr-0001-framework]]). 배포할 결과물은 정적 파일이다.

## 판단 기준

1. 이미 정한 Cloudflare 설정(DNS, AI 크롤러 정책)을 그대로 쓸 수 있는가
2. 정적 파일을 추가 비용과 설정 없이 올릴 수 있는가
3. 나중에 서버 기능이 필요해질 때 옮겨 갈 길이 있는가

## 결정

- Cloudflare Workers에 정적 파일로 배포한다.
- DNS와 같은 곳이라 서브도메인 연결이 간단하고, 트래픽이 Cloudflare 프록시를 거치므로 AI 크롤러 정책이 그대로 적용된다.
- 정적 파일 요청은 무료이고 양에 제한이 없다([Cloudflare 문서](https://developers.cloudflare.com/workers/static-assets/billing-and-limitations/)).

## 검토한 대안

- Vercel: Next.js를 서버 기능까지 설정 없이 쓸 수 있다. 하지만 Vercel은 다른 CDN이나 프록시를 앞에 두지 않고 직접 연결하기를 권한다([Vercel 문서](https://vercel.com/kb/guide/cloudflare-with-vercel)). 권장 방식(Cloudflare는 DNS만 사용)으로 연결하면 AI 크롤러 정책이 적용되지 않고, 프록시를 두려면 별도 설정(Verified Proxy, Full (strict) TLS)이 필요하다. 또 무료(Hobby) 플랜은 개인적, 비상업적 용도로만 쓸 수 있다([Vercel 약관](https://vercel.com/legal/terms)).

## 결과

- 정적 파일만 배포하므로 서버 운영 부담이 없다.
- 서버 기능이 필요해지면 Next.js를 Cloudflare Workers에서 돌려야 한다. Cloudflare는 이때 vinext를 기본 방식으로 권하고, OpenNext는 기존 앱을 위한 다른 경로로 안내한다([Cloudflare 문서](https://developers.cloudflare.com/workers/framework-guides/web-apps/nextjs/)).

## 다시 검토할 조건

- 서버 기능이 필요해졌을 때 Cloudflare Workers에서 Next.js가 충분히 동작하지 않으면 Vercel 이전을 다시 본다.
