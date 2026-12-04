# 2026-12-02 프로젝트 설정과 뼈대

## 한 일

- 기술 스택을 정했다. 프레임워크는 Next.js 정적 내보내기, 호스팅은 Cloudflare Workers다.
- `CLAUDE.md`를 쓰기 전에 결정과 할 일 문서(처음 이름은 `CLAUDE.md` 준비 체크리스트)를 만들고 에이전트, 스킬, 훅, 린트, 테스트, 데이터, 깃 규칙을 하나씩 정했다.
- 리뷰 에이전트 두 개(`ponytail-review`, `comment-reviewer`), Claude Code 권한 거부 목록, PR 템플릿, `CLAUDE.md`를 PR #1로 `develop`에 넣었다.
- PR #1이 merge commit으로 머지되어 `develop`을 squash한 모양으로 다시 썼다. 파일 내용은 같다.
- 프로젝트 뼈대를 PR #2로 올렸다. Next.js 16, Tailwind CSS 4, ESLint와 Prettier, import 정렬, Vitest, lefthook, CI, 파일 수정 후 린트를 돌리는 Claude 훅이 들어 있다. CI는 통과했다.
- Next.js 16 기본값인 `cacheComponents`, `partialPrefetching`을 켜 둔 채로는 정적 내보내기 빌드가 실패해서 껐다.
- 레포가 비공개라 무료 플랜에서 브랜치 규칙 세트를 만들지 못했다. 레포를 공개로 바꿀 때 만든다.

## 관련 커밋

| 저장소 | 커밋 | 내용 |
|---|---|---|
| dorama | [935c7d3](https://github.com/donuthink/dorerama/commit/935c7d3) | Claude Code 작업 규칙과 리뷰 도구 추가 (#1) |
| dorama | [PR #2](https://github.com/donuthink/dorerama/commit/908b5f9) | Next.js 프로젝트 뼈대와 개발 도구 설정 (머지 전) |

## 결정

- [[ADR-0001 프레임워크|adr-0001-framework]]
- [[ADR-0002 호스팅|adr-0002-hosting]]
- [[ADR-0003 데이터 레포 분리|adr-0003-private-data-repo]]

## 프롬프트 로그

1. **요청**: Next.js의 SSG와 Astro의 차이를 물었다.
   **응답**: 두 방식을 비교했고, Next.js 정적 내보내기로 정했다.
2. **요청**: 작품 데이터를 공개 레포에 둬도 되는지 물었다.
   **응답**: 코드와 데이터를 레포 단위로 나누고, 소유하지 않은 원본 데이터는 비공개 레포에 두기로 했다.
3. **요청**: `CLAUDE.md` 초안에 다른 프로젝트에서 가져온 내용이 있는지 확인해 달라고 했다.
   **응답**: 출처가 다르거나 아직 후보인 줄을 찾아 지우고, 린트로 잡을 규칙은 린트로 옮겼다.
4. **요청**: PR #1이 다른 계정으로 올라간 이유를 물었다.
   **응답**: `gh`의 활성 계정이 달랐다. 담당자를 바꾸고 레포별 인증을 설정했다.
5. **요청**: lefthook에서 ESLint와 Prettier가 동시에 도는지 물었다.
   **응답**: 같은 파일을 동시에 고치는 문제가 있어 순서대로 실행하도록 바꿨다.
6. **요청**: FSD를 쓸지 물었다.
   **응답**: 구조 린트가 있고 기능 단위 분리를 연습할 수 있어 쓰기로 했다. 적용은 첫 화면 브랜치에서 한다.
7. **요청**: 리뷰 에이전트 결과를 반영해 달라고 했다.
   **응답**: Node 최소 버전을 Vitest 요구에 맞추고, Claude 훅의 실행 순서를 lefthook과 맞췄다.

## 다음에 할 것

- PR #2를 squash merge한다.
- 안쪽 `dorama` 폴더에서 새 세션을 연다.
- 첫 화면 브랜치에서 FSD 구조와 Steiger를 적용하고 FSD ADR을 쓴다.
- 데이터 레포를 만들고 토큰을 설정한다.
- 위키 커밋을 푸시한다.
