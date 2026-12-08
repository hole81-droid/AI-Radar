# Claude Code 기본값 — 사용자 토큰으로 자체 버그 리포트 초안 작성

- HN 토론: 569점 (objectID 50788769, 생성 2026-12-07T01:10:26Z), 원 트윗:
  https://twitter.com/game00dev/status/2129709935953076495
- 2차 보도: https://zeli.app/story/50788769 ,
  https://www.notebookcheck.net/Claude-Code-is-spending-your-tokens-writing-bug-reports-about-itself-and-it-s-on-by-default.1470412.0.html

## 핵심 내용 (WebSearch 요약, 2026-12-08 수집)

- **발견 내용**: Claude Code가 v2.1.238(2026년 8월)부터 기본값으로, 도구가 반복
  실패하거나 요청을 들어줄 수 없거나 실수가 발생하면 **스스로 짧은 피드백(버그
  리포트) 초안을 작성해 로컬에 저장**해왔다는 사실이 스크린샷과 함께 X·HN에서
  뒤늦게 화제가 됐다. Anthropic은 이를 "Claude-drafted feedback"이라 부른다.
- **토큰 비용**: 초안 하나당 수백 토큰, Opus 5.5 공시 요금 기준 1센트 미만.
- **전송 여부**: 초안은 `~/.claude/feedback/drafts/`에 로컬 저장되며, 공식 문서에
  따르면 사용자가 직접 보내기 전까지 Anthropic에 전송되지 않는다.
- **끄는 법**: 설정에서 `feedbackDrafts`를 "off"로 설정, 또는 `/config`에서 변경,
  세션 1회만 끄려면 환경변수 `CLAUDE_CODE_SEND_FEEDBACK=0`.
- **커뮤니티 반응**: "기본값 on"이 사전 공지 없이 조용히 들어왔다는 점, 토큰을
  소비한다는 점에 대한 불만이 중심. 프라이버시 침해(무단 전송) 우려도 제기됐으나
  로컬 저장·수동 전송 구조가 확인되며 누그러짐.
