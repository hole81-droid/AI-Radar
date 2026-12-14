---
type: update
date: 2026-12-11
tools: [codex, chatgpt]
importance: high
uses: [ax]
source: https://openai.com/index/introducing-gpt-6-3-astra/
---

# OpenAI, GPT-6.3 Astra 출시 — "11번째 생일 선물", 6.2 비판 한 달 만의 수정판

## 무엇이 있었나

OpenAI가 창립 11주년에 맞춰 2026-12-11 GPT-6.3 Astra를 공개했다. [[2026-11-17-openai-gpt-6-2-astra-sol-launch|11-17 GPT-6.2 Astra·Sol 출시]] 이후 한 달 만의 수정판으로, Latent Space는 "11번째 생일 선물"이라 표현했다. GPT-6 Astra 라인([[2026-09-04-openai-gpt-6-astra-launch]] 이후 Sol·Luna·Terra 런칭이 이어진 계열)의 최신 반복이다.

- **배경**: GPT-6.2는 사용자·인플루언서 평가가 강하게 엇갈렸고(Matt Shumer "사실상 쓸 수 없다" 등) 매출 성장에도 기여하지 못했다. CEO Sam Altman이 직접 "6.2에 대해 사람들이 싫어한 부분이 분명히 있었다"고 인정했다.
- **성능**: 855개 웹사이트 프롬프트 비교에서 평가자들이 6.2 대비 6.3이 만든 사이트를 거의 5건 중 4건꼴로 선호(자체 평가 기준 디자인 선호도 80%↑). Simon Willison 인용 기준 Terminal-Bench 4.1에서 Gemini 4 Neon·Claude Fable 5.2를 능가하면서 Fable 5.2 대비 1/10 비용, 6.2 대비 지능 2점 개선을 출력 토큰 소폭 증가로 달성했다고 주장(자사 발표, 미검증). Latent Space는 "과제당 비용 3배 저렴"으로 표현.
- **코딩**: 기존 코드 관례(컨벤션) 준수가 개선됐고, 테스트 실패 시 자동으로 수정.
- **신기능**: 음성·영상을 직접 인지(오디오/비디오 네이티브 이해, 기존엔 변환 과정을 경유), 3D 렌더링 강화, 최대 24시간 지속되는 "persistent mode"(중간 재질문 없이 계속 작업), 투자은행·재무모델링 업무 안정성 향상.
- **제공**: ChatGPT·Codex 전 유료 플랜(Plus·Pro·Business·Edu·Enterprise) + API `gpt-6.3-astra`. Plus·Pro·Business 사용량 6.2 대비 3배 확대, API 응답속도(표준·고속 모드 모두) 25%↑. API 가격은 6.2와 동일(입력 $8·출력 $40, 100만 토큰당).
- 효율 개선 배경으로 OpenAI는 인프라·추론 스택을 업그레이드해 비용 구조를 다졌다고 밝혔고, 벤치마크에 과제당 추정 비용 지표를 신설해 기업 구매 판단을 돕겠다고 설명했다.

## 왜 중요한가

- 플래그십 모델을 한 달 만에 전면 교체한 것은 드문 속도다 — "사용자 피드백 즉시 반영"이라는 긍정적 신호와 "6.2가 상업적으로 실패했다"는 신호가 동시에 읽힌다.
- [[2026-11-17-openai-gpt-6-2-astra-sol-launch]]가 정리한 "지능당 비용 경쟁" 구도가 한 세대 더 진행됐다 — 이번에도 가격표는 그대로 두고 효율(토큰·속도)·사용량·멀티모달 범위만 늘리는 패턴이 반복된다. Codex 사용자에게도 같은 모델이 바로 적용돼 코딩 에이전트 품질에 직결된다.

## 활용 포인트

- 도구 선정: 6.2에서 겪은 하네스 반려·어색한 출력 문제가 6.3에서 실제로 해소됐는지는 사용자 평가가 쌓이기 전까지 보류하고 소규모 파일럿으로 직접 확인할 것.
- AX: 기존 GPT-6.2 Astra 기반 워크플로를 쓰는 조직은 가격 변동 없이 사용량·속도 혜택을 받는다 — 별도 마이그레이션 없이 체감 성능이 올라가는 사례. "과제당 비용" 지표가 벤치마크에 추가된 점은 모델 비교를 할 때 성능표보다 이 지표를 먼저 보라는 신호.
- 강의: "같은 가격에 사용량·속도가 늘어나는" 모델 개선 패턴을 설명할 때, 경쟁사 Gemini 4 Neon·Claude Fable 5.2와의 벤치마크 주장(Terminal-Bench 4.1)을 비교 소재로 쓸 수 있다 — 단, 독립 검증 전이므로 "자체 발표"임을 명시할 것.

## 출처

- [OpenAI — Introducing GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/)
- [9to5Mac — OpenAI updates ChatGPT with Astra GPT-6.3 model (2026-12-11)](https://9to5mac.com/2026/12/11/openai-gpt-6-3-astra-announcement/)
- [Simon Willison — GPT-6.3 Astra](https://simonwillison.net/2026/Dec/11/gpt-63-astra/)
- [Latent Space AINews](https://latent.space/p/ainews-template-substack-style-c0d3c3f9f64c1b07/)
- [Fortune — Sam Altman on GPT-6.3](https://fortune.com/2026/12/11/openai-launches-new-frontier-model-gpt-6-3-ceo-sam-altman-says-it-is-not/)
- 관련: [[2026-11-17-openai-gpt-6-2-astra-sol-launch]] · [[2026-09-04-openai-gpt-6-astra-launch]] · [[2026-11-26-openai-gpt-6-2-token-reduction-usage-limits]] · [[chatgpt]] · [[codex]]
- raw: [[raw/2026-12/openai-gpt-6-3-astra-launch]]
