# 지표

| 날짜 | 항목 | 전 | 후 | 측정 방법 | 관련 기록 |
|---|---|---|---|---|---|
| 2026-12-03 | 커밋 전 훅 시간(lefthook pre-commit) | 2.93초 | 2.03초 | `npx lefthook run pre-commit --force`에 같은 파일 7개를 `--file`로 지정하고, 모두 순서대로 돌리는 설정(전)과 ESLint → Prettier 묶음과 Steiger를 병렬로 돌리는 설정(후)을 번갈아 세 번씩 실행한 중앙값 | [[2026-12-03 FSD 폴더 구조와 Steiger 검사\|log-2026-12-03-fsd-structure]] |
