# Anthropic — Claude Desktop "Umber Finch" 트로이목마 공개 + "연구 탈취" 바이럴 의혹 (수집 메모)

- 1차/2차 소스:
  - https://cybernews.com/security/anthropic-claude-desktop-umber-finch-tracking/
  - https://dev.to/mmontuori/inside-claude-desktops-encrypted-device-check-binary-umber-finchbin-3fa9
  - Hacker News — "Anthropic engineer confirms putting a trojan in Claude Desktop" https://news.ycombinator.com/item?id=51080837 (2,720점)
  - Hacker News — "Check if Claude's trojan ran on your device" https://news.ycombinator.com/item?id=51093851 (256점)
  - Hacker News — "Time to DeClaude" https://news.ycombinator.com/item?id=51093837 (430점)
  - Hacker News — "Anthropic is stealing researchers' work and banning their accounts?" https://news.ycombinator.com/item?id=51086611 (1,623점, 원 X 게시물: https://x.com/centendwiz/status/2137249654743941211)
  - https://www.howtogeek.com/claude-is-accused-of-copying-research-and-banning-the-people-behind-it/
  - https://explainx.ai/blog/anthropic-claude-unpublished-research-emails-steinegger-claim-claimed-vs-verified-december-2026
- 수집: WebSearch 3회(트로이목마/연구탈취/Karpathy 교차확인) + HN Algolia front_page(points>40)

## 핵심 발견 — 트로이목마

- 개발자가 Claude Desktop을 리버스엔지니어링해 암호화된 ~256KB WASM 모듈("Umber
  Finch")을 발견 — 서버 키로 복호화되면 153개 시스템 질의를 실행하고 암호화된 보고서를
  반환.
- Anthropic 엔지니어 Addy Osmani가 HN에서 직접 확인: 일부 계정에 대한 테스트, 계정
  공유·재판매 농장 적발 목적, 대화 내용은 읽지 않음, 현재 비활성화됨.
- 비판: 암호화·원격 활성화·불투명 데이터 전송 구조 자체가 고지·동의·옵트아웃 없이
  심어졌다는 점. 커뮤니티가 당일 탐지 도구를 공개.

## 핵심 발견 — "연구 탈취" 의혹 (미확인)

- X 사용자 centendwiz가 "Anthropic이 전 세계 연구자의 연구를 훔치고 계정을 정지한다"
  주장, #DeClaude 바이럴.
- Stanford 연구자 Jacob West-Roberts 등이 Claude가 비공개로만 논의한 미발표 아이디어를
  가져갔다고 의심 제기. 일부 연구자는 Anthropic 직원으로부터 선제적 연락을 받았다고 전함.
- 검증 상태: **문서화된 구체적 사례 없음.** Anthropic은 한 연구자에게 "당신의 트랜스크립트가
  이 추측에 쓰이지 않았음을 확신한다"고 반박.
- 사실로 확인되는 유일한 앵커: Claude Conjectures 그랜트 약관(연구 제출물 비밀 아님,
  유사성 이의제기 포기 조항) — 기존 [[2026-12-17-anthropic-claude-conjectures-biology]] 참조.

## 처리

- 트로이목마: 확인된 사실 → [[2026-09-12-anthropic-dario-amodei-ai-slowdown-plan]] 12-28
  후속 절 + [[anthropic]] 플레이어 페이지 타임라인에 반영.
- 연구 탈취 의혹: 미확인 바이럴 주장 → 같은 후속 절에 "미확인"으로 명시해 반영,
  [[2026-12-17-anthropic-claude-conjectures-biology]]에도 교차링크.
