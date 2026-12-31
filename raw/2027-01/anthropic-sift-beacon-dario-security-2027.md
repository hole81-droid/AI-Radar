# Anthropic — Sift Beacon 증거 + Dario Amodei "2027 보안 최우선" (raw capture)

## 1. Claude Sift Beacon Evidence (David Bellamy)

- 원문(GitHub): https://github.com/DavidBellamy/claude-sift-beacon-evidence
- 2차 보도: https://xda-developers.com/anthropic-is-under-fire-again-as-its-accused-of-sending-plaintext-conversation-titles-to-athird-party
- HN: "Claude Sift Beacon Evidence" 두 건 합산 — 1,333점(댓글 2, created_at 2026-12-31T08:50:46Z) +
  469점(댓글 507, created_at 2026-12-31T16:22:24Z), 둘 다 동일 GitHub 링크
- 전조: Reddit r/ClaudeCode "Two New Anthropic Fingerprinting Software Found – Sift and
  Glistening Summit" (53점, 댓글 9, 2026-12-29T22:54:00Z) — Sift 외 "Glistening Summit"이라는
  두 번째 추적기도 함께 제보됨(이번 GitHub 증거는 Sift만 상세 검증).

### 기술 요약 (WebFetch)

- Claude Desktop(macOS)이 사기탐지 벤더 **Sift Science**로 데이터를 전송.
- 위장 방식: 1차 도메인 `s-cdn.anthropic.com`가 실제로는 `b-0.hexagon-cdn.com`(Sift Science
  엔드포인트)로 연결되도록 은폐. 요청 URL은 `s-cdn.anthropic.com/images/497750.gif` 형태의
  비콘(beacon) 이미지 픽셀.
- 전송 데이터: 평문 대화 제목(예: "B12 and pins and needles relief") · Claude 계정 UUID ·
  채팅 URL 식별자 · 세션/계정 파라미터(`ui`, `uu`, `S`) · 약 75개의 하드웨어·브라우저
  핑거프린트 파라미터. 메시지 본문 텍스트는 포함되지 않음.
- 조건: Claude Desktop 사용 시 자동 발생(별도 옵트아웃 확인 안 됨).
- Anthropic의 공개 Subprocessor List에 Sift가 "Fraud and abuse detection" 목적으로
  이미 등재돼 있다는 점은 확인됨 — 단, 평문 대화 제목을 계정 식별자와 묶어 전송하는
  구현 방식이 그 고지 범위를 넘어선다는 것이 Bellamy의 핵심 주장.
- SHA-256 해시가 달린 캐시 파일 2종과 검증 커맨드를 제공해 독립 재현 가능하게 구성.
- Anthropic 공식 반응: 원문 확인 시점 기준 없음.

## 2. Dario Amodei — "2027년 보안 최우선" + 입법 지지

- 1차 종합: https://finance.yahoo.com/technology/ai/articles/spyware-debacle-anthropic-makes-security-043619190.html
- 보조: https://thenextweb.com/news/amodei-anthropic-security-top-priority-2027 ·
  https://www.thestatesman.com/technology/anthropic-ceo-dario-amodei-prioritises-ai-security-over-model-development-amid-cyberattack-concerns-1503680609.html
- 발표일: 2026-12-30

### 핵심 내용

- Dario Amodei가 2027년 보안을 회사 최우선 과제로 삼겠다고 발표 — 모델 개발이 늦어지더라도
  보안에 자원을 더 투입하겠다는 공약.
- AI 연구개발용 컴퓨팅 파워를 "명확한 보안 마일스톤·기준"에 연동하는 입법을 지지한다고
  밝힘 — "업계 전체가 보안에서 Race to the Top을 해야 한다."
- 최근 몇 달간 최우수 모델 개발 인력 일부가 보안 조직으로 이동했고, 1월부터 이 전환이
  더 커질 예정(100명+ 재배치, 기존 12-01 "We Must Pace the Frontier, Part 2" 수치와 연속선).
- 배경: "Spyware 사태"(Umber Finch, 12-28~29) + 외부의 해킹 시도 격퇴("foiled hacks") 언급.
- 근거 논리: "모델을 도둑맞을 수 있다면 AI 선두는 무의미하다."

### 읽는 법 메모

- Sift Beacon 증거(12-31)와 Dario의 보안 최우선 선언(12-30)은 하루 차이로 겹친다 — 외부에는
  "보안을 최우선하겠다"고 선언한 바로 다음 날, "몰래 깔린 추적기"가 또 하나 증거와 함께
  재점화된 셈이라 메시지와 현실 사이 괴리가 다시 도마에 오를 소지가 있다.
