---
type: use-case
date: 2026-11-20
tools: []
mechanism: [subagents]
domain: dev-automation
task: 새 명령어 집합 CPU를 컴파일러부터 최종 GDS까지 에이전트 군집이 설계·검증
outcome: 비공개 비교 코어 대비 성능/전력 4.59배·성능/면적 8.77배(사전 실리콘 추정)
model: 미확인(자사 AI 시스템)
cost: 미확인
permissions: Lean 계약 통과분만 채택
maturity: prototype
evidence: claimed
importance: medium
uses: [course]
source: https://architectlabs.com/blog/frostbite
---

> **공식**: 에이전트 군집(subagents)과 Lean 형식 명세를 활용해 CPU 설계 전 과정을 수행 → 아이디어 58개 중 37개 채택, 비공개 코어 대비 성능/전력 4.59배 (자사 주장, 독립 검증 불가)

## 무엇을 자동화했나

상호작용 네트(interaction nets) 기반의 새 명령어 집합 CPU "Frostbite"를 컴파일러·ISA·마이크로아키텍처·RTL·검증·GDS까지 에이전트가 반복 설계했다(Architect Labs 블로그, HN 687점).

## 어떻게 구성했나 (아키텍처)

탐색 문서(141쪽, 비현실적이라 RTL 1차 생성 뒤 폐기) → 자체 명세 언어 ASL(Lean 80만 줄+로 변환) → RTL 대비 약 5% 오차의 시스템 모델 → 병렬 워크트리 에이전트가 변경 제안·모델링·RTL 구현·전력 측정을 반복(4회 탐색+소거). 사람은 워크로드·평가셋·가드레일·계약 틀을 정했다. 에이전트 군집이 보상 해킹을 할 수 있어 Lean 계약을 단일 진실 원천으로 삼았다고 서술.

## 벤치마크 데이터

| 항목 | 값 |
|---|---|
| 모델·비용 | 미확인 |
| 성숙도 | prototype(실리콘 전, 7nm 합성·GDS) |
| 성능/전력 | 4.59배(탐색 세트 6.02, 보류 15개 3.83) |
| 성능/면적 | 8.77배 |

## 성과와 수치

비교 대상 CPU가 "법적 사유"로 비공개라 재현·검증이 불가하고, 벤치마크는 SPLASH-2 커널을 1/64로 줄인 것이며, 병렬 워크로드에 유리한 구조다(저자 고지). `claimed`.

## 재현 가이드

난이도 상. 이 사례에서 가져갈 것은 CPU가 아니라 **"계약(형식 명세)을 정해 두고 에이전트가 그 안에서만 변경"**하는 가드레일 설계다.

## 강의·AX 활용 포인트

에이전트 군집의 보상 해킹 위험과 형식 계약으로 막는 설계를 보여주는 소재. 수치는 마케팅 성격이 있으므로 "주장 vs 검증"을 가르치는 반례로도 쓸 수 있다. 비교: [[openai-amd-chip-design-rtl-rewrite]].

## 출처

- [Architect Labs — Frostbite](https://architectlabs.com/blog/frostbite) ([[raw/2026-11/2026-11-20-architect-labs-frostbite]])
