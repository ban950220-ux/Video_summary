# 영상요약 개발 (Claude Code 진입점)

먼저 `AGENTS.md`를 읽는다. 저장소 공통 규칙은 그 파일에만 있다. 다음으로 `AI_HANDOFF.md`와 `docs/v1/DESIGN.md`, `docs/v1/PROGRESS.md`를 읽는다. 이전 대화에 의존하지 않는다.

## 플러그인 사용 규칙 (2026-12-21 사용자 결정)

개발 요청을 받으면 먼저 작업 크기를 판정하고, 첫 응답에 "큰 작업/작은 작업"과 사용할 스킬을 한 줄로 밝힌다.

- 큰 작업(새 기능, 구조 변경, 파일 3개 이상 수정)은 아래 순서를 모두 따른다.
  1. 설계: `superpowers:brainstorming`, 승인 후 `superpowers:writing-plans`. 기존 코드 파악은 `feature-dev:code-explorer` 에이전트에 맡긴다.
  2. 구현: `superpowers:executing-plans`(인라인 실행이 기본)와 `superpowers:test-driven-development`.
  3. 병합 전: `superpowers:requesting-code-review`. 운영 배포 전에는 `engineering:deploy-checklist`.
  4. 마무리: `claude-md-management:revise-claude-md`로 배운 점을 이 파일에 반영한다.
- 작은 작업(한두 파일 수정, 설정 변경, 배포)은 설계 문서와 단계화를 생략하고 바로 진행한다.
- 크기와 무관하게 항상:
  - 버그, 테스트 실패, 예상 밖 동작은 고치기 전에 `superpowers:systematic-debugging`.
  - "완료/통과/수정됨"이라고 말하기 전에 `superpowers:verification-before-completion`.
- 상황별: 화면(UI) 작업은 `frontend-design:frontend-design`, 기술 선택 비교는 `engineering:architecture`, 세션이 길어져 느려지면 `context-compactor:context-compactor`.
- 스킬을 건너뛸 때는 이유를 한 줄로 말한다. 플러그인이 없는 환경이면 같은 순서를 직접 따른다.
- 위 규칙은 작업 절차만 정한다. 경계·안전·비용·배포 승인 규칙은 `AGENTS.md`가 우선한다.

### 이 저장소에서
- 설계·계획 문서: `docs/v1/` 아래에 둔다. superpowers 기본 위치(`docs/superpowers/`)는 쓰지 않는다.
- 진행 기록: `docs/v1/PROGRESS.md`.
- 검증 명령: v1 코드는 `npm run test:v1`, `npm run lint:v1`. 전체는 `npm run check`, `npm test`.
- Node 버전: `.node-version`(24.22.2)을 쓴다. SQLite 3.54가 든 Node(24.22.3, 22.24.0 등)에서 `tests/groq-summary.test.mjs` 20건이 실패하던 문제는 2026-12-30에 고쳤다. 버전이 다르면 `npx -y node@24.22.2 --test <파일>`로 돌린다.
- 배포: GitHub Actions "Deploy v1 (manual)"을 `check` 모드, 통과하면 `deploy` 모드 순서로 실행한다. 위임 범위는 `AGENTS.md`의 "배포 위임" 절을 따른다.
