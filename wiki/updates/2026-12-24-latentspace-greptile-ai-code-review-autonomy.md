---
type: update
date: 2026-12-24
tools: []
importance: medium
uses: [course, ax]
source: https://latent.space/p/greptile/
---

# Latent Space — 고객이 Greptile 공식 기능보다 먼저 AI 코드리뷰 봇에 PR 머지 권한을 넘긴 사례

## 무엇이 있었나

Latent Space가 AI 코드리뷰 스타트업 **Greptile**의 공동창업자·CEO Daksh Gupta와의
인터뷰를 공개했다(2026-12-24). Greptile은 PR(pull request) 자동 리뷰 API로 출발했는데,
고객사가 리뷰 결과를 코딩 에이전트에 다시 연결해 "Greptile이 버그 지적 → 에이전트가
수정 → Greptile이 재검토"하는 피드백 루프("Grep Loop")를 자체 구성했고, 일부 고객은
**Greptile이 공식 기능으로 내놓기도 전에** PR을 자동 머지하도록 권한을 넘겼다.

Greptile v6 Base 리뷰 모델(요청당 $1)은 "심각·치명적 버그의 69.8%"를 잡아낸다고 발표했다
(벤더 자체 수치). CEO는 "오늘 어떤 변경을 통과시킬지는 diff가 결제(billing) 코드를
건드리는지에 크게 좌우된다"며, 민감 영역은 여전히 사람 판단이 필요하다고 선을 그었다.
에이전트 특유의 리스크도 짚었다 — 사람과 달리 에이전트는 나쁜 제안이 오면 멀쩡한 코드를
고쳐버릴 수 있고, 두 번째 검증 에이전트가 첫 번째의 실수를 못 잡을 위험도 있다는 것.

## 왜 중요한가

"에이전트에게 어디까지 권한을 줄 것인가"라는 질문에 벤더가 기능을 설계하기 전에
**고객이 먼저 실전에서 답을 내려버린 사례**다. 리뷰·수정·재검토를 도는 에이전트 루프
구조 자체는 다른 영역(연구 가속의 [[loop-engineering]] 등)에서도 반복되는 패턴이며,
코드 리뷰처럼 "검증 가능한 작업"에서 자율성이 먼저 확장되고 있음을 보여준다.

## 활용 포인트

- 강의: "사람이 결과를 검증할 수 있는 작업부터 에이전트 자율성이 확대된다"는 원칙을
  설명할 때, 코드 리뷰(정답이 비교적 명확) 영역의 구체 사례로 쓸 수 있다.
- AX: PR 자동 머지 같은 고위험 자동화를 도입할 때 "민감 영역(결제·보안 코드)은
  배제"하는 식의 범위 설계가 실제 운영 사례에서도 반복된다는 참고점.
- 벤더 자체 발표치(69.8% 등)이며 독립 검증 없음. 어떤 LLM을 쓰는지는 공개되지 않음.

## 출처

- [Latent Space — The Death of Human Code Review? (Greptile CEO Daksh Gupta)](https://latent.space/p/greptile/)
- raw: [[raw/2026-12/latentspace-greptile-ai-code-review-autonomy]]
