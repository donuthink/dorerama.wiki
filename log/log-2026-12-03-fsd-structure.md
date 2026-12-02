# 2026-12-03 FSD 폴더 구조와 Steiger 검사

## 한 일

- `CLAUDE.md` 준비 체크리스트에서 남은 항목을 확인했다. 디자인을 아직 정하지 않아서 첫 화면 작업을 FSD 구조, 스키마와 가짜 데이터, 판단 모듈로 나눴다. 이번에는 FSD 구조만 했다.
- FSD 공식 Next.js 가이드대로 Next.js 라우팅 폴더를 루트 `app/`으로 옮겼다. `app/`의 파일은 FSD 계층을 다시 내보내기만 한다.
- FSD 계층 이름을 `_app`, `_pages`로 정했다. `src/app`, `src/pages`는 Next.js가 라우팅 폴더로 읽는다.
- Steiger(`steiger` 0.6.0, `@feature-sliced/steiger-plugin` 0.8.2)를 추가했다. `fsd/typo-in-layer-name` 규칙은 `_` 접두사를 떼지 않고 비교해서 `_app`을 `app`의 오타로 본다. 이 규칙만 `_app`, `_pages`에서 껐다. 임시 폴더 `src/featurs`를 만들어 다른 폴더에서는 규칙이 그대로 동작하는 것을 확인했다.
- CI와 lefthook에 `npm run lint:fsd`를 넣었다. lefthook은 ESLint → Prettier 묶음과 Steiger를 병렬로 돌린다.
- `prettier.config.mjs`의 `tailwindStylesheet` 경로가 옛 위치를 가리켜 Prettier 검사가 실패해서 고쳤다.
- `CLAUDE.md` 구현 규칙을 FSD 기준으로 고쳤다. `'use client'` 규칙은 쓸 슬라이스가 생길 때 정한다.
- `ponytail-review`와 `comment-reviewer` 모두 지적이 없었다. `npm run lint`, `npm run lint:fsd`, `npm run format:check`, `npm run typecheck`, `npm test`, `npm run build`가 통과했다. 테스트 파일은 없다.
- PR #3을 `develop`으로 올렸다.

## 관련 커밋

| 저장소 | 커밋 | 내용 |
|---|---|---|
| dorama | [2ce2e5a](https://github.com/donuthink/dorama/commit/2ce2e5a) | FSD 구조로 폴더 이동 |
| dorama | [52abbb4](https://github.com/donuthink/dorama/commit/52abbb4) | Steiger로 FSD 구조 검사 추가 |
| dorama | [90378d9](https://github.com/donuthink/dorama/commit/90378d9) | CLAUDE.md 구현 규칙을 FSD 기준으로 변경 |
| dorama | [PR #3](https://github.com/donuthink/dorama/pull/3) | FSD 폴더 구조와 Steiger 구조 검사 추가 (머지 전) |

## 결정

- [[ADR-0004 FSD 폴더 구조|adr-0004-fsd-structure]]

## 프롬프트 로그

1. **요청**: 체크리스트에서 할 일을 확인해 달라고 했다.
   **응답**: 남은 항목을 정리하고 첫 화면 작업을 시작하자고 제안했다.
2. **요청**: 가짜 데이터로 진행하고 FSD 배치부터 확인하라고 했다.
   **응답**: Next.js 문서에서 `src/pages`가 Pages Router로 읽힌다는 것을 확인했다.
3. **요청**: 첫 화면 전체를 만드는지, 구조만 잡는지 물었다.
   **응답**: 한 브랜치에서 끝까지 하는 방식과 나누는 방식을 제시했다.
4. **요청**: 디자인을 아직 정하지 않았다고 지적했다.
   **응답**: 디자인 없이 할 수 있는 일(구조, 스키마, 판단 모듈)과 디자인이 필요한 일로 나눴다.
5. **요청**: Steiger를 병렬로 돌릴 수 없는지 물었다.
   **응답**: lefthook group으로 ESLint → Prettier 묶음과 Steiger를 병렬로 돌리게 했다.
6. **요청**: PR 초안을 직접 고쳤다.
   **응답**: 마침표를 통일하고 `_` 접두사를 쓴 이유를 다시 넣었다.

## 다음에 할 것

- PR #3 머지
- 체크리스트의 FSD 항목 체크
- 스키마와 가짜 데이터 브랜치 시작(미정 값, 심야 시간 표기)
- 판단 모듈(분기 목록, 요일·시간 정렬)
- 첫 화면 디자인 정하기(보일 정보부터)
- `'use client'` 규칙은 슬라이스가 생길 때 정하기
