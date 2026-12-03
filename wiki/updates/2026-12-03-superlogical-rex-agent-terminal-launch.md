---
type: update
date: 2026-12-03
tools: [claude-code]
importance: medium
uses: [course, ax]
source: https://www.superlogical.com/updates/rex-available-to-everyone
---

# Rex — "에이전트가 구동할 수 있는 터미널" 신설 법인 Superlogical, 웨이트리스트 없이 전면 공개

## 무엇이 있었나

신설 법인 Superlogical이 2026-12-03, 터미널 앱 **Rex**를 웨이트리스트 없이 전면
공개했다. Rex는 터미널 프론트엔드와 멀티플렉서 백엔드를 결합해 여러 머신의 세션을
관리하는 동시에, **Claude Code 같은 AI 코딩 에이전트가 명령을 자동 실행·모니터링할 수
있도록** 설계된 "에이전트와 스크립트가 구동할 수 있는 터미널"이다.

- 베타는 2026-10-05 macOS 전용으로 시작, 약 140,000명에게 초대장을 보냈고 수만 명이
  일일 사용자였다.
- 지원 플랫폼: macOS 15+(네이티브), iOS/iPadOS 18+(App Store), 서버용 Rex Server
  (Linux·FreeBSD·Windows). Windows 클라이언트는 2027년 초 베타 예정.
- 완전 무료, 계정 불필요, 자체 호스팅 가능, 텔레메트리·추적 없음(발표문 자체 주장).
- HN에 두 스레드가 동시에 올라 합산 1,000점+를 기록(612점·480점) — AI 에이전트
  오케스트레이션과 원격 터미널 접근을 통합한 컨셉에 대한 반응이 크다.

## 왜 중요한가 (비개발자 관점)

Claude Code·Codex 같은 코딩 에이전트는 보통 로컬 터미널에서 돌아가는데, "에이전트가
24시간 원격 머신에서 알아서 돌고, 사람은 아이패드나 전화기로 들여다보기만 하는" 운용
방식에 대한 수요가 커지고 있다는 신호다. Rex는 그 수요를 정면으로 겨냥한 전용 터미널
도구로, 개발자가 아니어도 "내 코딩 에이전트가 지금 뭘 하고 있는지" 원격으로 확인하는
경험이 조금 더 쉬워질 가능성을 보여준다.

## 활용/시사점

- **강의**: Claude Code·Codex를 "로컬 1회 실행"에서 "상시 가동형 에이전트 운영"으로
  넘어가는 실습 소재로 쓸 수 있다 — [[rjcorwin-claude-code-solo-to-agent-fleet-gamedev]]가
  자체 제작한 인프라(tmux+자체 중계서버)를 기성 도구로 대체하는 비교 대상이 된다.
- **AX**: 사내에서 에이전트를 상시 가동하려는 조직이라면, 자체 인프라를 구축하기 전에
  이런 범용 도구의 보안·거버넌스 적합성(원격 접근·자체 호스팅 여부)을 먼저 검토할
  근거가 된다. 정량적 비교·벤치마크는 공식 발표문에 없다.

## 출처

- [Superlogical — Rex is now available to everyone](https://www.superlogical.com/updates/rex-available-to-everyone)
- [Hacker News — "Rex is now publicly available"](https://news.ycombinator.com/) (612점)
- [Hacker News — "Rex is now available to everyone"](https://news.ycombinator.com/) (480점)
- [[raw/2026-12/superlogical-rex-launch]]
