# 지표

| 날짜 | 항목 | 전 | 후 | 측정 방법 | 관련 기록 |
|---|---|---|---|---|---|
| 2026-12-03 | 커밋 전 훅 시간(lefthook pre-commit) | 2.93초 | 2.03초 | `npx lefthook run pre-commit --force`에 같은 파일 7개를 `--file`로 지정하고, 모두 순서대로 돌리는 설정(전)과 ESLint → Prettier 묶음과 Steiger를 병렬로 돌리는 설정(후)을 번갈아 세 번씩 실행한 중앙값 | [[2026-12-03 FSD 폴더 구조와 Steiger 검사\|log-2026-12-03-fsd-structure]] |
| 2026-12-04 | 페이지를 열 때 고른 테마가 풀린 프레임이 그려진 횟수(「어둡게」 저장, 시스템은 밝음) | 5회 중 3회 | 5회 중 0회 | `npm run build` 결과를 로컬 서버로 열고, Chrome(시스템 밝음)에서 `localStorage`에 「어둡게」를 저장한 채 iframe으로 다섯 번 새로 열었다. MutationObserver로 `<html data-theme>` 변화를, `requestAnimationFrame`으로 그려진 프레임의 `data-theme`를 기록해 속성 없이 그려진 프레임이 있었던 횟수를 셌다. 후는 PR #9 머지 시점 코드로 다시 쟀다 | [[2026-12-04 첫 화면 구현\|log-2026-12-04-first-screen]] |
