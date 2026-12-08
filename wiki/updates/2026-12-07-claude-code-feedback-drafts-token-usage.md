---
type: update
date: 2026-12-07
tools: [claude-code]
importance: medium
uses: [course, ax]
source: https://twitter.com/game00dev/status/2129709935953076495
---

# Claude Code, 기본값으로 사용자 토큰을 써 자체 버그 리포트를 작성해온 사실이 뒤늦게 화제

## 무엇이 있었나

Claude Code가 2026년 8월 v2.1.238부터 **기본값으로**, 도구가 반복 실패하거나 요청을
들어줄 수 없거나 실수가 발생하면 스스로 짧은 피드백(버그 리포트) 초안을 작성해
로컬에 저장해온 사실이 스크린샷과 함께 X·HN에 공유되며 화제가 됐다(HN 569점,
2026-12-07). Anthropic은 이를 "Claude-drafted feedback"이라 부른다.

- **토큰 비용**: 초안 하나당 수백 토큰, Opus 5.5 공시 요금 기준 1센트 미만.
- **전송 여부**: 초안은 `~/.claude/feedback/drafts/`에 로컬 저장되며, 공식 문서에
  따르면 사용자가 직접 보내기 전까지 Anthropic 서버로 전송되지 않는다 — 무단
  전송에 대한 초기 우려는 이 확인으로 누그러졌다.
- **끄는 법**: 설정에서 `feedbackDrafts`를 "off"로 두거나 `/config`에서 변경한다.
  세션 1회만 끄려면 환경변수 `CLAUDE_CODE_SEND_FEEDBACK=0`을 쓴다.

## 왜 중요한가

기능 자체의 토큰 비용은 미미하지만, **사전 공지 없이 기본값으로 켜진 백그라운드
동작**이라는 점이 반복적으로 문제가 됐다(Remote Control 자동 활성화 등 유사 사례가
최근 체인지로그에도 있다). 사용자가 직접 발견하기 전까지 존재를 몰랐다는 점에서,
벤더가 설명하지 않는 기본 동작이 쌓일 수 있다는 일반적 교훈을 준다.

## 활용/시사점

- **AX**: 사내에서 Claude Code 같은 에이전틱 도구를 표준 하네스로 채택했다면, 기본
  설정값을 주기적으로 감사(설정 diff 점검)하는 절차를 함께 마련해 둘 필요가 있다 —
  이번 사례처럼 토큰·프라이버시에 영향을 주는 기본값이 공지 없이 바뀔 수 있다.
- **강의**: "에이전트 도구의 기본값을 확인하는 습관"을 Claude Code 실습 과정의
  체크리스트 항목으로 넣을 만하다 (`/config`에서 feedbackDrafts·Remote Control 등
  백그라운드 기능 점검).

## 출처

- [HN 토론](https://news.ycombinator.com/item?id=50788769) (569점, 2026-12-07)
- [Claude Code is spending your tokens writing bug reports about itself, and it's on by default — Notebookcheck](https://www.notebookcheck.net/Claude-Code-is-spending-your-tokens-writing-bug-reports-about-itself-and-it-s-on-by-default.1470412.0.html)
- [[raw/2026-12/claude-code-feedback-drafts-token-usage]]
