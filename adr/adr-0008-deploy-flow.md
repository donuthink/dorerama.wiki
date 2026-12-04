# ADR-0008 배포 흐름

- 상태: 채택
- 날짜: 2026-12-04
- 관련 작업 기록: [[2026-12-04 데이터 레포와 Cloudflare Workers 배포 연결|log-2026-12-04-deploy-setup]]
- 일부 대체: [[ADR-0009 검사를 통과한 데이터만 배포한다|adr-0009-data-publish]]

## 배경

- 호스팅은 Cloudflare Workers에 정적 파일로 배포하기로 정했다([[ADR-0002 호스팅|adr-0002-hosting]]). 작품 데이터는 비공개 레포 `donuthink/dorerama-data`에 따로 둔다([[ADR-0003 데이터 레포 분리|adr-0003-private-data-repo]]).
- 브랜치는 `develop`(기본)과 `main` 두 개다. 공개하기 전에 실제 주소에서 확인할 곳이 필요하다.
- 빌드는 데이터 폴더의 `site.json`과 `dramas/*.json`을 읽는다. 첫 화면을 만들 때는 데이터 폴더를 지정하지 않으면 가짜 데이터(`src/entities/drama/mock`)로 조용히 빌드했다. 이대로 배포하면 가짜 데이터가 본 사이트에 나갈 수 있다.
- 사이트 코드와 데이터는 따로 바뀐다. 데이터만 바뀌어도 사이트를 다시 빌드해야 한다.

## 판단 기준

1. 가짜 데이터나 확인하지 않은 코드가 본 사이트에 나가지 않는가
2. 코드와 데이터 중 어느 쪽이 바뀌어도 배포가 자동으로 이어지는가
3. 배포에 쓰는 토큰의 권한을 필요한 만큼으로 좁힐 수 있는가
4. 혼자 관리할 수 있는가

## 검토 과정

- 데이터 폴더가 없을 때 어디서 막을지를 먼저 정했다. 배포 워크플로에만 검사 단계를 두면 로컬과 CI를 바꾸지 않아도 되지만, 그 단계를 빠뜨리거나 다른 방법으로 배포하면 가짜 데이터가 나갈 수 있다. 그래서 빌드 코드가 직접 막기로 했다.
- 배포 워크플로를 리뷰하면서 두 가지를 고쳤다. matrix 기본값(`fail-fast: true`)이면 데이터 신호로 두 곳을 배포할 때 한쪽 실패가 다른 쪽을 취소한다. `actions/checkout` 기본값(`persist-credentials: true`)이면 데이터 레포 토큰이 `.git/config`에 남아 이후 `npm ci`의 설치 스크립트가 읽을 수 있다.

## 결정

- `develop`에 푸시하면 미리보기(`preview.dorerama.donuthink.com`), `main`에 푸시하면 본 사이트(`dorerama.donuthink.com`)에 배포한다. 기본 브랜치에 모은 변경을 공개 전에 실제 주소에서 확인하고, 본 사이트는 `develop`을 `main`으로 머지할 때만 바뀌게 한다.
- `wrangler.jsonc` 하나에 본 사이트와 `env.preview`를 두고, 각각 다른 Worker(`dorerama`, `dorerama-preview`)와 커스텀 도메인으로 연결한다. 커스텀 도메인은 Cloudflare가 DNS 레코드와 인증서를 만든다([Cloudflare 문서](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/)). `routes`가 있으면 `*.workers.dev` 주소는 기본으로 꺼지므로([Cloudflare 문서](https://developers.cloudflare.com/workers/wrangler/configuration/)), 미리보기가 다른 주소로 열리지 않는다.
- 데이터 레포 `main`에서 `site.json`이나 `dramas/`가 바뀌면 `repository_dispatch`(`data-updated`)로 코드 레포의 배포 워크플로를 부르고, 본 사이트와 미리보기를 모두 다시 배포한다. 이 이벤트는 기본 브랜치(`develop`)에 있는 워크플로로 실행되므로([GitHub 문서](https://docs.github.com/en/actions/writing-workflows/choosing-when-your-workflow-runs/events-that-trigger-workflows#repository_dispatch)), 워크플로가 `main`과 `develop` 코드를 각각 받아 빌드한다. 두 배포는 서로 취소하지 않는다(`fail-fast: false`). ([[ADR-0009 검사를 통과한 데이터만 배포한다|adr-0009-data-publish]]로 바뀜)
- 배포는 GitHub Actions에서 `cloudflare/wrangler-action`으로만 하고, 로컬에서 `wrangler deploy`를 하지 않는다. 배포 결과가 항상 레포에 있는 코드와 데이터 레포 `main`에서 나오게 하기 위해서다. ([[ADR-0009 검사를 통과한 데이터만 배포한다|adr-0009-data-publish]]로 바뀜) wrangler 버전은 워크플로에 고정한다.
- `npm run build`는 `DORERAMA_DATA_DIR`가 없으면 실패한다. 개발 모드(`npm run dev`)만 가짜 데이터를 읽고, 가짜 데이터로 빌드할 때는 `npm run build:mock`을 쓴다. 배포 방법이 바뀌어도 데이터 폴더를 빠뜨리면 빌드가 멈춘다.
- 토큰은 쓰임마다 따로 만들고 권한을 좁힌다. 데이터 받기는 `dorerama-data` Contents 읽기, 배포 신호는 `dorerama` 한 레포의 Contents 읽기·쓰기, Cloudflare는 「Edit Cloudflare Workers」 템플릿에 존을 `donuthink.com`으로 지정하고 1년 만료로 만든다. checkout은 토큰을 디스크에 남기지 않는다(`persist-credentials: false`).
- 미리보기는 검색에서 빼고(`_headers`의 `X-Robots-Tag: noindex`) Cloudflare Access로 접근을 막는다.

## 검토한 대안

- 배포 워크플로에서만 데이터 폴더 검사: 로컬과 CI를 바꾸지 않아도 되지만, 검사 단계를 빠뜨리거나 다른 방법으로 배포하면 가짜 데이터가 본 사이트에 나갈 수 있다.

## 결과

- 첫 공개 전에는 `main`에 사이트 코드가 없어서, 데이터 신호를 받을 때마다 본 사이트 배포 작업이 실패한다. 첫 공개 때 `develop`을 `main`으로 머지하면 없어진다. 본 사이트를 여는 시점은 그 머지로 정해진다. ([[ADR-0009 검사를 통과한 데이터만 배포한다|adr-0009-data-publish]]로 바뀜)
- 로컬 확인 명령이 `npm run build`에서 `npm run build:mock`으로 바뀌었다.
- 토큰 세 개를 Secrets에 보관한다. 토큰이 만료되면 데이터 받기, 배포 신호, 배포가 실패한다.
- 후속 작업: 미리보기에 Cloudflare Access를 설정한다. Cloudflare 토큰에는 템플릿 기본값으로 쓰지 않는 쓰기 권한(KV, R2, Pages 등)이 들어 있어 줄일 수 있다. 줄인 조합으로 배포가 되는지는 확인하지 못했다.

## 다시 검토할 조건

- 데이터 변경이 잦아져 변경마다 두 곳을 배포하는 것이 Actions 사용 시간이나 대기 시간에 부담이 될 때
- PR마다 따로 미리보기가 필요해질 때
