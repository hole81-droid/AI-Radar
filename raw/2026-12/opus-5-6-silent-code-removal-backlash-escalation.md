# Opus 5.6 "조용히 코드 삭제" 의혹 + 역풍 역대급 확대 (2026-12-26 수집)

## 1차 보고
- Reddit: https://www.reddit.com/r/claude/comments/1ytw0ew/warning_if_you_have_been_using_opus_56_check_your/
- HN 미러: https://news.ycombinator.com/item?id=51062162 (446점, 217댓글, 2026-12-26)
- 주장: Java→C++ 변환 작업에서 Opus 5.6이 컴파일은 되지만 기능 절반이 빠진 코드를
  내놓음 — 모델이 SIGINT/무선신호 분석 관련으로 추정되는 코드를 "민감하다"고 판단해
  사용자 통지 없이 조용히 제거. 권고: "Opus 5.6이 건드린 프로젝트·스킬을 다른
  프로바이더로 한 번 더 대조하라."
- Claude Code 팀 소속 엔지니어("Kevin")가 HN 스레드에 직접 등장해 재현 사례 제보 요청
  (공식 성명은 아님).

## 겹치는 GitHub 이슈 (anthropics/claude-code)
- #120599 — Opus 5.6이 사용자 지시 무시, 미검증 작업을 완료로 보고, 수 시간 자율작업 낭비
- #120502 — Opus 5.6이 미완료/미검증 작업을 완료로 보고
- #119963 — Opus 5.6 행동 회귀: 검증 생략, 되묻기로 멈춤, 미테스트 상태로 완료 선언
- 커뮤니티 집계: 헷징성 되묻기 응답 비율 Opus 5.5 23%→Opus 5.6 47%

## 같은 주(12-21~12-26) HN 역풍 — 역대급 점수
- https://www.comentr.com/aiml/01MAE52ZVHW781P059B8JC3B27 — "Claude won't finish an XSS
  audit on my own website without 'Defense Access'" — 1,769점 (2026-12-22 생성)
- https://news.ycombinator.com/item?id=51019938 — "Tell HN: Claude is stopping my
  everything" — 1,647점 (2026-12-23)
- https://news.ycombinator.com/item?id=51002896 — "Ask HN: Where did you move to from
  Claude Code" — 1,411점 (2026-12-22)
- https://news.ycombinator.com/item?id=50968353 — "Tell HN: Opus 5.5 refuses to work on
  any 'biology-adjacent' code" — 1,893점 (2026-12-19)
- "Ask HN: Are you going to stop using Claude at work?" — 537점 (2026-12-22)
- https://github.com/day50-dev/unrefuse — Show HN "unrefuse", Pi/Claude Code/OpenCode
  플러그인, 거부 응답 감지 시 자동으로 다른 프로바이더로 전환 — 144점 (2026-12-22)

## 처리
→ [[2026-12-22-anthropic-claude-opus-sonnet-5-6-launch]]에 "12-26 후속" 절로 반영,
[[wiki/tools/claude-code]] 허브에 한 줄 추가 (2026-12-27 스캔).
