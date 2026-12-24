---
type: update
date: 2026-12-23
tools: [claude-code]
importance: high
uses: [course, ax]
source: https://borischerny.com/ai/2026/12/21/software-singularity.html
---

# Boris Cherny, "소프트웨어 특이점" — Anthropic 사내 코드의 "거의 100%"를 Claude가 작성

## 무엇이 있었나

Claude Code 팀 창립자 Boris Cherny(Anthropic)가 2026-12-21 개인 블로그에 "The software
singularity"(소프트웨어 특이점)라는 글을 올렸고, Simon Willison이 2026-12-23 자신의
블로그에서 인용하며 다시 화제가 됐다. 핵심은 두 가지 수치다.

- **Claude Code 출시(2025-02) 시점**: Anthropic 사내에서 머지되는 코드 중 Claude가 작성한
  비중은 "한 자릿수 초반%".
- **15개월 뒤(2026-05)**: 80%를 넘김.
- **현재(2026-12)**: "거의 100%" — 본인 직접 인용: **"나는 1년 넘게 손으로 코드를 짠 적이
  없다(I haven't written a line by hand in over a year)."**

Cherny는 이를 "소프트웨어 개발 마찰이 기계어→고급언어→프롬프트형 AI 코드 생성 순으로
수 자릿수씩 줄어들다 결국 소프트웨어를 설계하는 것보다 만드는 게 더 빨라지는 지점"인
"소프트웨어 특이점"으로 명명했다. 같은 글에서 Claude Code 팀의 로드맵 주기가 4~6개월 →
2~3개월 → 1개월로 계속 압축되다가, 결국 **장기 로드맵 수립 자체를 포기**하고 방향성
목표만 세운 뒤 실행을 위임하는 반복 프로세스로 전환했다고 밝혔다.

## 왜 중요한가

- 이 수치는 외부 벤더의 마케팅 주장이 아니라 **Claude Code를 만든 당사자가 자사 내부
  코드베이스를 기준으로** 공개한 1차 증언이라는 점에서 무게가 다르다. "코딩 에이전트가
  실제로 얼마나 쓰이는가"를 둘러싼 숱한 벤치마크·설문과 달리, 이것은 한 회사의 실제
  머지 로그 기준 수치다.
- "로드맵을 포기하고 방향만 정한다"는 대목은 에이전틱 코딩 도구를 쓰는 조직의 관리
  방식이 "무엇을, 언제까지"에서 "어디로, 왜"로 바뀌어야 한다는 구체적 신호다 —
  전통적 분기 로드맵 기반 개발 관리 방식 자체가 도구 변화에 따라 재설계 대상이 될 수
  있음을 시사한다.
- 같은 주(12-21~24) Anthropic은 "#DeClaude" 보이콧 확산([[2026-09-12-anthropic-dario-amodei-ai-slowdown-plan]]
  12-22·12-24 후속 참고)이라는 외부 신뢰 위기를 겪고 있었다 — "내부에서는 거의 모든
  코드를 Claude가 짠다"는 자랑과 "외부 연구자의 접근은 막는다"는 반발이 같은 시기에
  공존하는 대비도 함께 읽을 거리다.

## 활용/시사점

- **강의**: "에이전틱 코딩이 조직의 계획 수립 방식 자체를 바꾼다"는 사례로, 전통적
  스프린트/로드맵 교육 모듈에 대비 사례로 쓸 수 있다 — "무엇을 만들지 표현하는 능력"이
  새로운 핵심 역량이라는 Cherny의 주장은 역량육성 설계에 직접 참고할 각도다.
- **AX**: 한 조직(Anthropic) 내부에서 코드 자동화 비율이 15개월 만에 한 자릿수%→80%→
  거의 100%로 올라간 궤적은, 자사 개발조직의 AI 도입 로드맵에서 "비율 목표"를 설정할
  때 참조할 수 있는 유일하게 공개된 종단 수치다. 다만 Anthropic은 자사 도구(Claude
  Code)를 자사 모델로 쓰는 최적 조건이라는 점은 감안해야 한다 — 일반 기업의 전환
  속도가 같을 것이라 가정할 근거는 아니다.

## 출처

- [Boris Cherny — The software singularity](https://borischerny.com/ai/2026/12/21/software-singularity.html)
- [Simon Willison — Quoting Boris Cherny](https://simonwillison.net/2026/Dec/23/boris-cherny/)
- raw: [[raw/2026-12/borischerny-software-singularity]]
