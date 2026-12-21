---
type: use-case
date: 2026-12-18
tools: [openai]
mechanism: [cli-pipeline]
domain: dev-automation
task: 학습 데이터에 없는 신규 칩 아키텍처(Etched)의 추론 커널을 아키텍처 문서만 보고 처음부터 작성·최적화
outcome: 28시간 만에 하드웨어 이론 최대 성능(roofline)의 97% 달성, 기존 숙련엔지니어 최적화 구현도 추가로 처리량 14.2%↑
model: GPT-Ada (2026-12-22 OpenAI Voyager 발표로 모델명 확인, [[openai-voyager-gpt-ada-benchmarks]] 참조)
cost: 미확인
permissions: 미확인
maturity: prototype
evidence: claimed
importance: medium
uses: [course, ax]
source: https://openai.com/index/faster-inference-with-etched/
---

> **공식**: OpenAI 모델로 cli-pipeline(문서 기반 반복 커널 생성·벤치마크 루프)을
> 활용해 Etched의 신규 칩 아키텍처용 추론 커널 작성·최적화를 수행 → 28시간 만에
> roofline(이론 최대 성능)의 97% 달성

## 무엇을 자동화했나

반도체 스타트업 Etched가 자사의 새 추론 전용 칩 아키텍처의 프로그래밍 모델·
아키텍처 **문서만** OpenAI에 제공했다 — 이 아키텍처는 모델의 학습 데이터에
전혀 포함되지 않은 것(제로샷 조건). OpenAI 모델이 이 문서만을 근거로
Kimi-K3 Gated MLA(Multi-Head Latent Attention) 모델용으로 수치적으로 정확한
추론 커널을 처음부터 작성하고, 반복적인 벤치마크·수정을 거쳐 하드웨어 이론
성능 상한(roofline)의 97%까지 끌어올렸다. 별도로 이미 숙련된 커널 엔지니어와
자동화 에이전트가 함께 최적화해 둔 기존 구현(Kimi-K3-2.8T)에 대해서도, 약
30시간 만에 prefill 처리량을 14.2% 추가로 끌어올렸다.

## 어떻게 구성했나 (아키텍처)

- 입력은 Etched의 프로그래밍 모델·아키텍처 문서(텍스트)뿐 — 코드 예제나
  기존 커널 레퍼런스가 모델 학습 데이터에 없는 "제로샷" 조건.
- 모델이 커널 초안 작성 → 실제 하드웨어(또는 시뮬레이터)에서 벤치마크 →
  결과를 보고 수정하는 루프를 반복(구체적 반복 횟수·도구 체인은 공식
  발표에 명시되지 않음, 미확인).
- 검증 기준은 "수치적으로 정확한(numerically exact)" 출력 일치 여부 +
  roofline 대비 처리량.

## 벤치마크 데이터

| 항목 | 내용 |
|---|---|
| 모델 | 미확인 (OpenAI 사내/연구용 모델, 공개 모델명 비공개) |
| 비용 | 미확인 |
| 권한 | 미확인 |
| 성숙도 | prototype (Etched와의 공동 데모, 일반 공개 제품 아님) |

## 성과와 수치 (OpenAI·Etched 공동 발표, claimed — 제3자 검증 없음)

- Kimi-K3 Gated MLA 커널: 28시간 만에 roofline(이론 최대 처리량) 97% 달성.
- Kimi-K3-2.8T(기존 숙련 엔지니어+자동화 에이전트가 이미 최적화한 구현):
  약 30시간 추가 작업으로 prefill 처리량 +14.2%.
- 기타 Etched 하드웨어 성능 수치(OpenAI 발표 기준): Kimi KDA decode +21.25%,
  DeepSeek-V3.1 decode 1개 요청 +27%·16개 동시 요청 +49%·256개 동시 요청 +116%.

## 재현 가이드

- 난이도: 상 (일반 기업이 바로 재현할 범주는 아님 — 신규 하드웨어 벤더와의
  전속 협업·내부 모델 접근이 전제)
- 준비물: 신규 아키텍처 프로그래밍 문서, 벤치마크/시뮬레이션 환경, 긴 반복
  루프를 받아줄 프론티어급 모델
- 핵심 단계: ① 아키텍처 문서만 입력으로 제공(예제 코드 없이) ② 모델이
  초안 커널 작성 ③ 실기기·시뮬레이터 벤치마크 ④ 결과 피드백으로 반복 수정
  ⑤ roofline 대비 수렴 확인

## 강의·AX 활용 포인트

- 강의: "AI가 학습하지 않은 완전히 새로운 시스템(신규 칩)도 문서만으로
  다룰 수 있다"는 제로샷 전이 능력의 구체적 사례 — 에이전트의 일반화
  능력을 설명할 때 쓸 수 있다. [[openai-amd-chip-design-rtl-rewrite]](AMD
  칩 RTL 재작성 사례)와 함께 "AI가 반도체 설계·활용 생태계에 침투하는"
  흐름의 또 다른 사례로 묶어 읽을 수 있다.
- AX: 반도체·하드웨어 스타트업이 신규 아키텍처 출시 초기에 겪는
  "소프트웨어 생태계 부재" 문제(칩은 있어도 이를 활용할 최적화 코드가
  없어 채택이 늦어지는 문제)를 AI로 단축할 수 있음을 보여주는 사례. 다만
  이번 사례는 OpenAI·Etched의 공동 데모이며 독립 검증이 없다 — 일반
  기업이 바로 적용 가능한 사례라기보다는 "가능성 증명(proof of concept)"으로
  읽어야 한다.

## 12-22 후속 — 모델명 확인: GPT-Ada (OpenAI Voyager 프로그램)

OpenAI가 전속 조기접근 프로그램 **Voyager**를 공개하며 이 Etched 사례가 1호 모델
**GPT-Ada**로 수행된 것이었음을 확인했다. Voyager는 칩 설계(RISC-V CPU 코어 90% 성공·
처리량 5배)·소프트웨어 아키텍처(JS 엔진 2일 구축) 등 6개 영역에서 유사한 성과를 추가로
공개했다 — 상세는 [[openai-voyager-gpt-ada-benchmarks]].

## 출처

- [OpenAI — From better models to faster inference with Etched](https://openai.com/index/faster-inference-with-etched/)
- [OpenAI — Voyager](https://openai.com/index/voyager/) (12-22, 모델명 확인)
- raw: [[raw/2026-12/openai-etched-chip-kernel-optimization]]
