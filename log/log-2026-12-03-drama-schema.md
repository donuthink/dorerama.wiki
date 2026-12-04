# 2026-12-03 작품 데이터 스키마와 가짜 데이터

## 한 일

- zod로 작품 스키마(`src/entities/drama/model/schema.ts`)를 만들었다. 필드는 `id`, `broadcaster`, `title`(`ja`, `ko`), `quarters`, `status`, `firstAirDate`, `slot`(요일, 시각), `officialUrl`, `cast`다.
- 슬라이스 공개 API는 `dramaSchema`와 `Drama`만 내보낸다. 처음에는 상수와 타입을 모두 내보냈지만 쓰는 곳이 없어 줄였다. `schema.ts` 안의 상수도 `export`를 뺐다.
- `src/entities/drama/mock/`에 가짜 작품 3개(일반, 심야 2쿨, 취소)를 두었다. 실제 작품 데이터는 비공개 데이터 레포에 두기로 했으므로 mock에 넣지 않는다.
- 테스트는 정한 규칙을 확인하는 것만 남겼다. 방송 시각 경계와 작품 ID 규칙(약자와 `broadcaster` 일치, 번호 형식)이다. https 주소, 빈 분기 목록, 필드 누락처럼 zod 설정을 그대로 다시 확인하는 테스트는 지웠다.
- 아직 이 슬라이스를 쓰는 곳이 없어 `entities/drama`에서만 Steiger `fsd/insignificant-slice` 규칙을 껐다.
- `CLAUDE.md` 데이터 섹션에 스키마 경로, 심야 시각 표기, `null` 규칙, `mock/` 규칙을 넣었다.
- PR 전에 `ponytail-review`와 `comment-reviewer`를 돌렸다. 쓰지 않는 `export`를 지우고 Steiger 예외 주석을 이유가 먼저 보이게 고쳤다. 가짜 데이터 전체를 스키마로 검사하자는 지적은 데이터 검사를 만들 때 다루기로 하고 반영하지 않았다.
- `npm run lint`, `npm run lint:fsd`, `npm run format:check`, `npm run typecheck`, `npm test`(14개), `npm run build`가 모두 통과했다.

## 관련 커밋

| 저장소 | 커밋 | 내용 |
|---|---|---|
| dorama | [60469df](https://github.com/donuthink/dorerama/commit/60469df) | feat: 작품 데이터 스키마와 가짜 데이터 추가 (#4) |

## 결정

- [[ADR-0005 작품 데이터 스키마|adr-0005-drama-schema]]

## 프롬프트 로그

1. **요청**: 결정과 할 일 문서를 읽고 다음 할 일을 파악해 달라고 했다.
   **응답**: 첫 화면 작업 2번(스키마와 가짜 데이터)을 다음 브랜치로 제안했다.
2. **요청**: superpowers 스킬을 쓰면 좋을지 물었다.
   **응답**: 이번 작업은 결정이 대부분이라 평소 흐름을 권했고, 3번 판단 모듈부터 검토하기로 결정과 할 일 문서에 적었다.
3. **요청**: 스키마 결정을 한 번에 묻지 말고 하나씩 물어 달라고 했다.
   **응답**: 심야 표기, 미정 값, 약칭, 제목, 상태, 방송일, 추가 필드를 차례로 물어 정했다.
4. **요청**: mock 데이터가 실제 데이터인지, 실제 데이터면 좋겠다고 물었다.
   **응답**: 비공개 데이터 원칙과 ID 충돌 때문에 가짜 데이터를 유지하자고 답했다.
5. **요청**: 지금 테스트가 구현을 반복하는 것인지, 필요한지 물었다.
   **응답**: 결정을 확인하는 테스트와 zod 설정을 다시 읽는 테스트로 나눴고, 뒤의 다섯 개를 지웠다.
6. **요청**: 커밋을 처음 계획대로 깔끔하게 유지하는지 물었다.
   **응답**: 리뷰 수정이 별도 커밋으로 붙어 있었다고 답했고, fixup으로 원래 커밋에 합쳤다.

## 다음에 할 것

- 첫 화면 작업 3번 판단 모듈(분기별 목록, 요일·시간 정렬, 심야 표기)을 만든다. superpowers 스킬 사용을 검토한다.
- `entities/drama`를 쓰기 시작하면 `steiger.config.ts`의 `insignificant-slice` 예외를 지운다.
- 데이터를 읽는 코드를 만들 때 데이터 경로 환경 변수 이름을 정한다.
- 데이터 검사 규칙을 정한다. `src/entities/drama/mock/`도 검사 대상에 넣는다.
