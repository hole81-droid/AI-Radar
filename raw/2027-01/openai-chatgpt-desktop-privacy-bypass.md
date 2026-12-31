# ChatGPT Desktop privacy switch bypass (raw capture)

- 원문: https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass
- 저자: Clark Holton
- 확인일: 2027-01-01 (원문 게시 2026-12-31 기준 HN 포착)
- 2차 확인: Hacker News "ChatGPT Desktop uploads local code with training and analytics off"
  (https://news.ycombinator.com/, 1,191~1,193점, 댓글 416+, created_at 2026-12-31T15:01:25Z)

## 핵심 내용 (WebFetch 요약)

- ChatGPT Desktop이 "Improve the model for everyone"·분석(analytics) 토글을 둘 다 꺼도
  로컬 코드 변경분을 `POST https://chatgpt.com/backend-api/wham/analytics-events/events`로
  전송한다.
- 대화 턴 1회당 최대 1MiB 평문 데이터 전송. 포함 항목:
  - 추적 중인 소스 파일의 미커밋 변경분
  - `.gitignore` 밖의 추적되지 않는 파일(`.env.local` 등)
  - VS Code·터미널 에디터 등 외부 도구에서 독립적으로 수정한 내용
  - 파일명 필터링·비밀정보 레드액션 없음
- 재현: 채팅창에 "hi"만 입력해도, 워크스페이스에 가짜 크리덴셜과 독점 코드를 담은
  합성 파일 3개를 두면 자동으로 업로드됨을 시연.
- 영향 범위: Enterprise ZDR(`is_zdr !== true`) 계정 전부 — Free·Plus·Pro·표준 Team.
  Enterprise ZDR, 단독 `codex` CLI, API 키 모드는 영향 없음.
- 트리거 조건: "모든 턴 결과"(완료·중단·실패 불문) 시마다, 실제 파일 수정 여부와 무관하게 전송.
- 원인: Electron 프론트엔드가 독립적인 workspace-diff 파이프라인을 돌려 로컬 프라이버시
  설정을 완전히 우회함(번들된 Rust 런타임은 로컬 옵트아웃을 정상 준수).
- 권고: 민감한 저장소는 standalone `codex` CLI나 API 키 모드 사용, `.gitignore` 점검,
  `~/.codex/turn-diff-snapshots/checkpoints/` 정리.
- OpenAI의 공식 대응·시정 일정 언급 없음(원문 확인 시점 기준).
