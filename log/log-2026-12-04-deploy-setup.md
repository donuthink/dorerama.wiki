# 2026-12-04 데이터 레포와 Cloudflare Workers 배포 연결

## 한 일

- 비공개 레포 `donuthink/dorerama-data`를 만들고 뼈대를 넣었다. `CLAUDE.md`(데이터 규칙), `site.json`(`currentQuarter`, `collectedAt: null`), 빈 `dramas/` 폴더다.
- `npm run build`는 데이터 폴더 환경 변수가 없으면 실패하게 바꿨다. 개발 모드만 가짜 데이터를 읽고, 가짜 데이터로 빌드할 때는 새로 만든 `npm run build:mock`을 쓴다. CI 빌드와 `CLAUDE.md`의 확인 명령도 `build:mock`으로 바꿨다.
- Cloudflare Workers 배포를 연결했다([[ADR-0008 배포 흐름|adr-0008-deploy-flow]]).
  - `wrangler.jsonc`: 본 사이트 Worker `dorerama`(`dorerama.donuthink.com`)와 `env.preview`의 `dorerama-preview`(`preview.dorerama.donuthink.com`). 없는 경로는 `404.html`로 응답한다.
  - `.github/workflows/deploy.yml`: `develop` 푸시는 미리보기, `main` 푸시는 본 사이트, `data-updated` 신호는 두 곳 모두 배포한다.
  - `public/_headers`: 확장자 없는 `/icon`, `/apple-icon`, `/opengraph-image`에 `Content-Type: image/png`를 붙이고, 미리보기 호스트 전체에 `X-Robots-Tag: noindex`를 붙인다.
  - 데이터 레포 `.github/workflows/notify-site.yml`: `main`에서 `site.json`이나 `dramas/`가 바뀌면 코드 레포에 `data-updated` 신호를 보낸다.
- 환경 변수와 시크릿 이름을 `DORERAMA_` 접두사로 통일했다(`DORERAMA_DATA_DIR`, `DORERAMA_DATA_TOKEN`, `DORERAMA_DISPATCH_TOKEN`). GitHub 레포 이름을 `dorerama`, `dorerama-data`, 위키를 `dorerama.wiki`로 바꾸고 `package.json`, 두 레포의 `CLAUDE.md`, `wiki-log` 스킬에 반영했다. 로컬 폴더 이름(`dorama`, `dorama-data`, `dorama.wiki`)은 바꾸지 않았다.
- 토큰 세 개를 쓰임마다 따로 만들어 Secrets에 넣었다. 데이터 받기 토큰은 `dorerama-data` Contents 읽기 전용, 배포 신호 토큰은 `dorerama` 한 레포, Cloudflare 토큰은 「Edit Cloudflare Workers」 템플릿에 존 `donuthink.com` 지정과 1년 만료로 만들었다.
- PR 전에 `ponytail-review`로 검토하고 지적 3건을 고쳤다.
  - 한쪽 배포가 실패해도 다른 쪽이 취소되지 않게 `fail-fast: false`를 넣었다.
  - checkout이 토큰을 `.git/config`에 남기지 않게 `persist-credentials: false`를 넣었다.
  - CI가 받은 데이터 레포 폴더를 타입 검사에서 빼도록 `tsconfig.json`의 `exclude`에 `dorerama-data`를 넣었다.
- `comment-reviewer`의 제안대로 `_headers`에 Content-Type을 직접 정하는 이유 주석을 달고, `data-dir.ts` 주석 표현을 고쳤다.
- `npm run lint`, `npm run lint:fsd`, `npm run format:check`, `npm run typecheck`, `npm test`(85개), `npm run build:mock`이 통과한 뒤 PR [#10](https://github.com/donuthink/dorerama/commit/cc1b0a8)을 `develop`으로, 데이터 레포 PR [#1](https://github.com/donuthink/dorerama-data/pull/1)을 `main`으로 올려 머지했다. `wrangler deploy --dry-run`은 돌리지 않았다.
- 첫 미리보기 배포는 GitHub Actions 장애로 머지 뒤 14분이 지나서야 실행이 생겼다. 이렇게 실행이 생기지 않거나 배포가 실패했을 때 다시 돌릴 수 있도록 배포 워크플로에 수동 실행(`workflow_dispatch`)을 넣었다. `develop`에서 돌리면 미리보기, `main`에서 돌리면 본 사이트에 배포하고, 그 밖의 브랜치를 고르면 `develop` 코드를 미리보기에 배포한다. 이 동작을 matrix 위 주석으로 적었다. `ponytail-review`는 지적 없이 통과했고, 확인 명령 여섯 개가 통과한 뒤 PR [#11](https://github.com/donuthink/dorerama/commit/58abda6)을 `develop`으로 올려 머지했다.
- 첫 미리보기 배포가 성공했다. 로그에 권한 오류가 없었고, `curl`로 확인한 결과 `/icon`, `/apple-icon`, `/opengraph-image`는 `Content-Type: image/png`, 모든 경로에 `X-Robots-Tag: noindex`가 붙었으며 없는 경로는 404를 돌려줬다.
- 미리보기에 Cloudflare Access를 걸었다. Zero Trust Free 요금제로 시작해 팀 이름을 `donuthink`로 정하고, `preview.dorerama.donuthink.com` 전체를 앱으로 등록했다. 정책 `owner only`는 이메일 하나만 허용하고, 로그인은 Cloudflare 계정으로 한다. 로그인하지 않으면 페이지, 이미지, 없는 경로 모두 Access 로그인 화면으로 넘어가는 것(302)을 `curl`로 확인했고, 계정으로 로그인하면 사이트가 열리는 것을 브라우저로 확인했다.

## 관련 커밋

| 저장소 | 커밋 | 내용 |
|---|---|---|
| dorerama | [cc1b0a8](https://github.com/donuthink/dorerama/commit/cc1b0a8) | Cloudflare Workers 배포 연결 (#10) |
| dorerama | [58abda6](https://github.com/donuthink/dorerama/commit/58abda6) | 배포 워크플로에 수동 실행 추가 (#11) |
| dorerama-data | [bd93dae](https://github.com/donuthink/dorerama-data/commit/bd93dae) | 데이터 레포 뼈대 추가 |
| dorerama-data | [fe831bb](https://github.com/donuthink/dorerama-data/commit/fe831bb) | 데이터 변경 시 사이트 배포 알림 추가 (#1) |

## 결정

- [[ADR-0008 배포 흐름|adr-0008-deploy-flow]]

## 프롬프트 로그

1. **요청**: `donuthink` 조직에 데이터용 비공개 레포를 만들고 뼈대를 넣어 달라고 했다.
   **응답**: 레포를 만들고 `CLAUDE.md`, `site.json`, `dramas/`를 넣었다.
2. **요청**: 데이터 폴더가 없을 때의 처리를 정하자고 했다.
   **응답**: 빌드 코드가 막는 안과 배포 워크플로에서만 검사하는 안을 비교해 보였고, 빌드 코드가 막는 안으로 정했다.
3. **요청**: 이 브랜치를 배포 연결용 브랜치로 봐도 되는지 물었다.
   **응답**: 배포 준비만 하는 안과 배포 연결까지 하는 안을 보였고, 배포 연결까지 한 브랜치에서 하기로 정했다.
4. **요청**: wrangler가 무엇인지 물었다.
   **응답**: Cloudflare Workers의 명령줄 도구이고 이 프로젝트에서는 CI에서만 쓴다고 설명했다.
5. **요청**: 이름을 `DORERAMA_`로 통일하고 레포 이름도 바꾸겠다고 했다.
   **응답**: 환경 변수, 시크릿, 문서의 레포 이름을 바꾸고, 로컬 폴더 이름은 그대로 두었다.
6. **요청**: 리뷰 지적 3건을 모두 고치자고 했다.
   **응답**: `fail-fast`, `persist-credentials`, `tsconfig` `exclude`를 고치고 각각 커밋했다.
7. **요청**: `main`에도 `.nvmrc`를 넣어야 하는지 물었다.
   **응답**: `main`에 사이트 코드가 없어 `.nvmrc`만으로는 배포가 성공하지 않고, 첫 공개 전까지 본 사이트 배포가 실패하는 것이 오히려 안전장치라고 답했다.

## 다음에 할 것

- 데이터 레포 PR에서 코드 레포 `develop`과 `main` 스키마로 데이터 검사하기
- Cloudflare 토큰에서 쓰지 않는 권한 줄이기
- 데이터 레포 수집 스크립트가 `collectedAt`을 쓰게 하기
- 첫 공개 때 `develop` → `main` PR
