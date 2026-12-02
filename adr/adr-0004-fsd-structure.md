# ADR-0004 FSD 폴더 구조

- 상태: 채택
- 날짜: 2026-12-03
- 관련 작업 기록: [[2026-12-03 FSD 폴더 구조와 Steiger 검사|log-2026-12-03-fsd-structure]]

## 배경

- 첫 화면을 만들기 전에 코드를 어떤 폴더 기준으로 나눌지 정해야 했다.
- dorama에는 작품 목록, 별표, 플래너, 공유 링크처럼 서로 독립된 기능이 있다. 판단(정렬, 거르기, 링크 해석, 요일과 시간 계산)은 화면 컴포넌트가 아니라 모듈에 둔다는 규칙도 있다.
- FSD(Feature-Sliced Design)는 계층 이름으로 `app`, `pages`를 쓴다. Next.js도 `app`(App Router)과 `pages`(Pages Router)를 라우팅 폴더 이름으로 쓴다. `src/app`, `src/pages`에 두면 Next.js가 라우팅 폴더로 읽는다([Next.js 문서: src 폴더](https://nextjs.org/docs/app/api-reference/file-conventions/src-folder)).

## 판단 기준

한 기능의 코드를 기능 단위로 모아 확인할 수 있는가를 기준으로 삼았다. 개인 취향이 크게 작용한 기준이다.

## 결정

- 폴더는 FSD를 따른다. 기능마다 슬라이스로 나눠 경계가 분명해지고, 판단을 `model`, `lib` 세그먼트에 둔다는 규칙과도 맞는다.
- Next.js 라우팅 폴더는 루트 `app/`에 두고, 이 폴더의 파일은 FSD 계층을 다시 내보내기만 한다. FSD 공식 Next.js 가이드가 권하는 방식이다([FSD 문서: Usage with Next.js](https://feature-sliced.design/docs/guides/tech/with-nextjs)).
- FSD의 `app`, `pages` 계층은 `src/_app`, `src/_pages`로 이름을 바꾼다. Next.js 라우팅 폴더와 이름이 겹치지 않게 하기 위해서다. FSD 가이드도 이 이름을 쓴다.
- 쓰는 계층만 만든다. 빈 계층 폴더를 미리 두지 않는다.
- 구조는 Steiger(`@feature-sliced/steiger-plugin`)로 CI와 커밋 전에 검사한다.

## 검토한 대안

- FSD 없이 Next.js에서 흔히 쓰는 `components/`, `lib/` 구조: 한 기능에 관련된 코드가 `components/`와 `lib/`로 나뉘어 흩어진다. 기능 단위로 코드를 모아 보는 기준에 맞지 않았다.

## 결과

- 라우팅 파일과 실제 화면 코드가 다른 폴더에 있어서, 페이지 하나를 추가할 때 `app/`의 라우팅 파일과 `src/_pages`의 슬라이스를 함께 만든다.
- `'use client'`를 쓸 수 있는 곳은 슬라이스가 생길 때 FSD 계층 기준으로 정한다.

## 다시 검토할 조건

- 슬라이스가 늘어 계층 사이 import 규칙 때문에 같은 코드를 여러 곳에 두는 일이 반복되면 구조를 다시 본다.
- Next.js가 라우팅 폴더 규칙을 바꾸면 `_` 접두사가 계속 필요한지 다시 본다.
