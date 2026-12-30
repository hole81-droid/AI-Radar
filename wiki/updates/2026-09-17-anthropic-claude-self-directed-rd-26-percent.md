---
type: update
date: 2026-09-17
tools: [claude]
importance: high
uses: [ax]
source: https://www.washingtonpost.com/technology/2026/09/17/anthropic-says-its-chatbot-claude-is-taking-over-work-building-its-own-successor/
---

# Anthropic, "Claude가 자사 R&D의 26%를 주도" 공개 — 재귀적 자기개선 진행률을 처음 수치화

## 무엇이 있었나

Anthropic이 2026-09-17(목) 블로그 게시물을 통해 **Claude가 자기 자신의 다음 버전을 만드는
연구개발(R&D) 작업에서 차지하는 비중**을 처음으로 수치 공개했다.

- **주도(leads) 26%**: Epoch AI(독립 비영리 AI 추적 기관)가 개발한 척도 기준, Claude가
  고수준 프롬프트만으로 작업을 "처음부터 끝까지"(end-to-end) 완료하고 사람은 감독만 하는
  비중이 26%. 이 수치는 **2026년 3월 1% 미만**에서 6개월 만에 오른 것이다.
- **협업(collaboration) 90%**: 사람이 밀접하게 지시하는 가운데 Claude가 작업의 상당
  부분("large chunks of work")을 수행하는 비중까지 합치면 전체 R&D의 약 90%에 Claude가
  관여한다.
- **에이전트 규모**: 2026년 8월 기준 Anthropic 내부에서 연구·엔지니어링 작업을 수행하는
  에이전트가 **약 30,000개** 동시 가동 중이었다고 밝혔다.
- Anthropic은 아직 Claude가 어느 영역에서도 **완전 자율(fully autonomous)** 로 작업하지는
  않는다고 명시했다. 동시에 "프론티어 연구소가 아는 것과 대중이 아는 것 사이의 간극을
  최대한 줄여야 한다"며 투명성 공개 취지를 밝혔다.

## 왜 중요한가

- [[2026-09-12-anthropic-dario-amodei-ai-slowdown-plan|09-12 Dario Amodei의 감속 계획]]이
  요구한 것이 바로 이런 종류의 자발적 수치 공개였다 — "회사가 재귀적 자기개선에 얼마나
  가까워졌는지 외부가 알 수 있어야 한다"는 주장을 발표 닷새 만에 회사 스스로 실행에
  옮긴 셈이다. 다만 이번 공개는 외부 평가자의 검증을 거친 것이 아니라 **회사 자체 보고**라는
  한계가 있다.
- "모델이 자기 개발 속도를 스스로 가속한다"는 것은 사람이 시스템을 이해·통제하기
  어려워질 수 있다는 신호로, Anthropic 스스로도 이 점을 블로그에서 인정했다.
- 6개월 만에 1% 미만→26%로 급등한 곡선 자체가, "AI 능력이 특정 임계값을 넘으면
  스스로의 개발을 가속해 곡선이 꺾인다"는 재귀적 자기개선 담론에 최초로 제시된
  **회사 공식 실측치**다.

## 활용/시사점

- **AX**: 벤더가 자사 R&D의 AI 의존도를 스스로 공개하기 시작했다는 것은, 기업 고객도
  자사 내부 업무에서 "AI가 주도 vs AI와 협업 vs 사람이 주도"를 구분해 측정하는 유사한
  내부 지표를 설계할 근거가 된다 — Epoch AI 척도(end-to-end 완료 여부 기준)를 참고할 만하다.
- **강의**: "재귀적 자기개선(recursive self-improvement)"이라는 추상 개념을 실측 수치
  곡선(1%→26%, 6개월)으로 설명할 수 있는 첫 사례.

## 12-30 후속 — "Claude Mythos가 AMD 칩 이식을 3일 만에" 공개, 단 범위는 제한적

Anthropic이 2026-12-30 자사 에이전트 시스템 **Claude Mythos**가 Claude를 AMD MI355X
GPU로 이식하는 작업을 **약 3일 만에** 끝냈다고 공개했다. 실험 자체는 2026년 7월,
엔지니어가 Mythos를 MI355X 하드웨어에 연결하고 "시작하라"고 지시한 뒤 소프트웨어
이식·성능 튜닝 대부분을 최소한의 사람 개입으로 Mythos가 수행한 것이라고 설명했다.
Anthropic은 이런 종류의 작업이 과거에는 엔지니어 팀이 **최대 12개월**을 들이던
작업이라고 비교했다.

**정직성 체크 — 과장 경계**: 이 실험은 AI 워크로드 전체가 아니라 **프롬프트 처리
(prefill) 단계** 하나에 한정됐다. 즉 "Anthropic이 전체 인프라를 AMD로 3일 만에
옮길 수 있다"는 뜻이 아니라, 특정 연산 단계의 이식이 그만큼 빨랐다는 것— 동등한
성능·안정성·운영비용을 유지하며 전체 인프라를 옮기는 것과는 다른 주장이다.

**읽는 법**: 09-17 본문의 "Claude가 R&D의 26%를 주도"라는 추상적 수치에, 이번엔
**구체적 산업 사례**(칩 포팅)가 더해졌다 — 동시에 Nvidia의 CUDA 생태계 독점(이른바
"CUDA moat")에 대한 업계 논의에도 불을 붙였다(Nvidia는 Anthropic의 투자자이자
칩 공급사이기도 하다, [[2026-09-12-anthropic-dario-amodei-ai-slowdown-plan]] 12-20
후속의 Nvidia·Anthropic 관계 참조). 다만 범위 제한을 명시하지 않은 2차 보도가 많아,
"완전 이식 성공"으로 과장되지 않도록 원문의 "prefill 단계"라는 조건을 함께 읽어야 한다.

## 관련 페이지

- [[2026-09-12-anthropic-dario-amodei-ai-slowdown-plan]] — 이 공개를 요구한 감속 계획의 원문
- [[2026-08-23-anthropic-revenue-fable-adoption-struggle]] — 같은 시기 Anthropic의 사업 지표 동향

## 출처

- [Washington Post — Anthropic says its chatbot Claude is taking over the work of building its own successor](https://www.washingtonpost.com/technology/2026/09/17/anthropic-says-its-chatbot-claude-is-taking-over-work-building-its-own-successor/)
- [Yahoo Finance — Anthropic says Claude now leads a quarter of work building its next AI models](https://finance.yahoo.com/news/anthropic-says-claude-now-leads-221019926.html)
- [TechXplore — Anthropic says AI systems are moving toward building themselves](https://techxplore.com/news/2026-09-anthropic-ai.html)
- 12-30 후속: [TokenPost — Anthropic Says Claude Mythos Ported Claude to AMD GPUs in About Three Days](https://www.tokenpost.com/news/technology/54508) · [cryptobriefing — Anthropic says Claude Mythos got Claude running on AMD GPUs in about three days](https://cryptobriefing.com/claude-mythos-amd-mi355x-three-days/)
