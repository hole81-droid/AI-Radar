---
type: update
date: 2026-11-30
tools: [chatgpt]
importance: high
uses: [ax]
source: https://openai.com/index/people-must-remain-in-control-of-the-future/
---

# OpenAI, "초지능 능력 상한" 공개 제안 — Altman·Brockman 공동 명의

## 무엇이 있었나

OpenAI가 2026-11-30 "People Must Remain in Control of the Future"를 공식 발표했다.
Sam Altman·Greg Brockman·OpenAI 공동 명의 문서로, 핵심은 두 가지 원칙이다.

1. **능력 상한(capability limits)** — 초지능이 인간 지능을 얼마나 앞설 수 있는지에 "진화하는
   (evolving)" 상한을 둔다. 안전에 대한 확신이 커질수록 상한을 넓힌다.
2. **안전 임계값** — 특정 능력 이정표를 넘기 전에 그에 맞는 안전장치가 실제로 작동 중임을
   입증해야 한다.

구체적으로는 "perplexity"(모델 IQ에 근사한 지표)와 기타 평가를 업계 공통 임계값의 기준으로
쓰자고 제안했고, 첫 임계값의 핵심 기준은 **모니터링 가능성(monitorability)**으로 잡았다.
경쟁 랩들 간 진행 지표 공개와 공통 안전기준 공유를 주장한다. 자사 실행 근거로 2026년 9월
고급 모델 학습을 일시중단하고 안전 작업을 완료한 사례(경쟁 비용을 감수)를 들었다.

문서는 Anthropic을 직접 언급하지 않는다 — 공동성명이 아니라 각자 발표다.

## 왜 중요한가 (비개발자 관점)

같은 주(11-30~12-01) Anthropic Dario Amodei도 자체 "페이싱" 후속편을 내며 신모델 학습을
6주 지연한다고 밝혔다([[2026-09-12-anthropic-dario-amodei-ai-slowdown-plan]] 12-01 후속 참조).
두 최대 경쟁사가 비슷한 시기에 각자 "능력 상한·안전 임계값" 담론을 공식 문서로 못박은
것은, 09-12 이후 이어진 "AI 감속" 논쟁이 성명 수준에서 **구체적 지표(perplexity 등)와
단계적 임계값 설계**로 넘어가고 있다는 신호다. 다만 09-19 반독점 집단소송(두 회사의
"조율된 감속"을 담합으로 규정)의 쟁점과는 구분해야 한다 — 이번 문서들은 서로를 언급하지
않는 개별 발표다.

## 활용/시사점

- **AX**: 벤더가 스스로 "이 지표를 넘으면 안전장치부터 입증하겠다"는 임계값 설계를
  공개하기 시작했다는 것은, 기업 고객이 벤더의 로드맵·모델 출시 지연 가능성을 사업
  계획에 반영해야 한다는 신호다. 모델 출시 주기가 "역량이 되면 바로 출시"에서
  "임계값 통과 입증 후 출시"로 바뀔 수 있다.
- 벤더가 자체적으로 제시하는 "perplexity 기반 능력 지표"는 아직 업계 표준이 아니다 —
  실제 채택 여부와 제3자 검증 체계가 따라오는지 후속 확인이 필요하다.

## 관련 페이지

- [[2026-09-12-anthropic-dario-amodei-ai-slowdown-plan]] — Anthropic 쪽 페이싱 계획과 12-01 후속
- [[2026-09-22-openai-third-party-safety-assessments]] — OpenAI의 기존 제3자 평가 확대 조치

## 출처

- [OpenAI — People Must Remain in Control of the Future](https://openai.com/index/people-must-remain-in-control-of-the-future/)
- raw/2026-12/openai-superintelligence-ceiling-proposal.md
