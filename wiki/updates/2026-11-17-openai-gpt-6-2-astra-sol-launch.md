---
type: update
date: 2026-11-17
tools: [codex, chatgpt]
importance: high
uses: [ax]
source: https://openai.com/index/introducing-gpt-6-2-astra-sol/
---

# OpenAI, GPT-6.2 Astra·Sol 출시 — "지능당 비용 최강", 그러나 인플루언서 평가는 강하게 엇갈림

## 무엇이 있었나

OpenAI가 11-17 GPT-6.2 Astra와 Sol을 내놨다(HN 1,348점). Anthropic IPO 이틀 전이었다. Latent Space(11-18)와 공식 글 기준:

- **제공**: ChatGPT Work·Codex(Plus·Pro·Enterprise·Edu)와 API(`gpt-6.2-astra`, `gpt-6.2-sol`). 가격(100만 토큰당): Astra 입력 $8·캐시 $0.40·출력 $40, Sol $2·$0.10·$10(전작 유지). 둘 다 컨텍스트 1M·출력 128K.
- **성능(제3자·자사 혼재)**: Artificial Analysis Intelligence Index에서 Astra 62(Fable 5.2는 65), Sol은 9월 Astra와 같은 수준을 비용 약 15%로. Latent Space 결론은 "세계 최고 모델은 여전히 Anthropic, 지능당 비용은 OpenAI". OpenAI 자사 보고로 Agents' Last Exam 1.1에서 Fable 5.2 대비 +5.5점을 비용 약 5%로 달성했다고 한다. Mercor OpenWorldEngineer는 Astra 67.2% vs Fable 5.2 54.6%.
- **안전 평가**: OpenAI가 Astra를 "AI 자기개선" 항목 High로 분류 — 외부 공개 모델로는 처음.
- **엇갈린 사용 평가**: Matt Shumer는 몇 주 테스트 후 "사실상 쓸 수 없다", 자기 Opus·Fable 에이전트가 Astra의 하위 에이전트 작업을 상당수 반려했다고 했다. Pietro Schirano는 문제 상당수를 하네스 탓으로 돌렸다. Latent Space는 반응이 과장된 면과 타당한 면이 섞였고 RL 부산물(어색한 출력)이 눈에 띄지만 "업무 자동화에는 여전히 쓴다"고 평했다. 여러 사용자의 체감이 겹치는 부분은 토큰 절약·한도 문제([[2026-11-26-openai-gpt-6-2-token-reduction-usage-limits]]).
- 같은 날 Microsoft가 Ignite에서 자체 코딩 모델 MAI Code 2·Code 2 Flash를 GitHub Copilot·Foundry에 제공, Terminal-Bench 4.1 71.2%를 Fable 5.2 대비 88% 저렴하게 달성했다고 주장(자사 보고, 미검증).

## 왜 중요한가

가격·효율 경쟁이 전면에 섰다. 모델 선택 기준이 "최고 성능"에서 "과제당 비용 대비 성공률"로 이동한다는 신호다 — [[harnesstax-coding-agent-harness-cost-benchmark]]와 같은 방향.

## 활용 포인트

- 도구 선정: 같은 에이전트 루프에서 모델만 바꿔 과제당 비용·재작업 횟수를 직접 재 보는 소규모 파일럿이 필요하다. 개인 후기만으로 갈아타지 않는다.

## 출처

- [OpenAI — Introducing GPT-6.2 Astra and Sol](https://openai.com/index/introducing-gpt-6-2-astra-sol/)(본문 미열람, 제목·HN 수준) · [Latent Space](https://latent.space/p/ainews-gpt-6-2-astra-the-2-frontier-model-is-better-and-20-600-cheaper-but-has-mixed-reviews-6-2-sol/) — 수치는 이 글 인용
