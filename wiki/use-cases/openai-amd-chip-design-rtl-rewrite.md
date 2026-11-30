---
type: use-case
date: 2026-11-18
tools: [codex]
mechanism: [cli-pipeline]
domain: dev-automation
task: 칩 설계 RTL(SystemVerilog)을 모델이 재작성하고 시뮬레이션·EDA 도구로 검증
outcome: Jalapeño 벡터·행렬 유닛 면적 약 10~13% 감소, AMD GPU IP PPA 최대 14% 개선(약 1년 진척을 5개월 미만에)
model: GPT-o3 mini(2025 초 시작) → GPT-6.2 Astra(벤치)
cost: 미확인
permissions: 시뮬레이션·Synopsys 검증 통과분만 채택, 최종 반영은 설계사(AMD) 결정
maturity: production
evidence: claimed
importance: medium
uses: [ax, course]
source: https://openai.com/index/advancing-chip-design-with-our-models/
---

> **공식**: OpenAI 모델로 RTL 재작성 + 시뮬레이션·EDA 검증 파이프라인(cli-pipeline)을 활용해 칩 블록 설계 최적화를 수행 → 셀 면적 10~15% 감소, AMD GPU IP PPA 최대 14% 개선 (OpenAI·AMD 주장)

## 무엇을 자동화했나

OpenAI 자체 추론 칩 Jalapeño([[2026-06-24-openai-jalapeno-chip]])와 AMD GPU·CPU 블록의 하드웨어 기술(SystemVerilog)을 모델이 고쳐 쓰는 작업. 모델이 회로 로직·파이프라인·데이터 이동 변경을 제안한다.

## 어떻게 구성했나 (아키텍처)

제안 → 시뮬레이션으로 동작 보존 확인 → Synopsys 도구가 전력·성능·면적(PPA) 평가 → 통과분만 채택. Synopsys와는 EDA 도구를 설계 전문가처럼 쓰는 "GPT-Synopsys"를 학습할 계획(미출시). Jalapeño 변경은 실리콘 bring-up에서 검증됐다고 한다.

## 벤치마크 데이터

| 항목 | 값 |
|---|---|
| 모델 | GPT-o3 mini(초기), RISC-V 벤치는 GPT-6.2 Astra 최고 |
| 비용 | 미확인(벤치는 런당 약 112,000 토큰) |
| 권한 | 검증 도구 통과분만, 반영 결정은 사람·설계사 |
| 성숙도 | production(일부 설계는 제조 전달) |

## 성과와 수치

곱셈기 하나는 셀 면적 약 15%↓·지연 2→1사이클. AMD CPU 주요 블록은 한 자릿수 % 개선. 오픈소스 RISC-V 코어(PicoRV32·Ibex) 9,881회 채점에서 Astra가 약 0.7·0.75점. 한계: 벤치는 소형 코어, 명세 설계에서 일부 기능 생략 가능, 실패 설계는 0점 평균. 전부 OpenAI 공개 글 기준 `claimed`.

## 재현 가이드

- 난이도: 상(EDA 도구·검증 환경 필요)
- 핵심 단계: ① 변경 제안 ② 자동 검증(시뮬·PPA) ③ 통과분만 사람이 채택. "모델 제안 + 자동 검증 게이트"는 코드 리팩터링·문서 변환에도 적용되는 일반 패턴이다.

## 강의·AX 활용 포인트

핵심은 **검증 도구가 게이트**라는 점. 제조업·반도체 AX 사례 소재. 같은 시기 [[architect-labs-frostbite-ai-designed-cpu]]와 비교하면 "이미 있는 설계 개선"(검증 용이) vs "처음부터 설계"(검증 어려움)의 대비가 된다.

## 출처

- [OpenAI — Advancing chip design with our models](https://openai.com/index/advancing-chip-design-with-our-models/) ([[raw/2026-11/2026-11-18-openai-chip-design]]) — HN 225점
