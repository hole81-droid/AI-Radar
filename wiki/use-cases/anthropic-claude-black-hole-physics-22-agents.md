---
type: use-case
date: 2026-11-19
tools: [claude]
mechanism: [subagents]
domain: research
task: 이론물리 미해결 문제 22개를 에이전트별로 배정해 6주간 병렬 탐색
outcome: 블랙홀 물리 미해결 문제 2건 해결(Hawking-Page 3-loop 계산, 최소 블랙홀 질량 상한 Λ≈9.1266), 물리학자 검증
model: Claude Fable 5.2
cost: 미확인
permissions: 미확인
maturity: prototype
evidence: claimed
importance: high
uses: [course, ax]
programs: [AI Agent Service — Mastery Course]
source: https://www.anthropic.com/research/claude-black-hole-physics
---

> **공식**: Claude(Fable 5.2)로 문제당 1개 에이전트 병렬 운영(subagents)을 활용해 이론물리 미해결 문제 탐색을 수행 → 6주 백그라운드 실행으로 2건 해결, 물리학자 검증·Lean 형식 검증

## 무엇을 자동화했나

Anthropic 연구원 Hongbin Chen이 "Claude 능력 시험" 사이드 프로젝트로 진행. Claude가 블랙홀·부트스트랩 관련 미해결 문제 22개를 제안했고 문제별 에이전트를 배치했다. 논문 초안 작성까지 Claude가 최소 지시로 수행했다.

## 어떻게 구성했나 (아키텍처)

- 문제당 에이전트 1개, 에이전트끼리 서로의 진행 보고를 읽고 협업. 특별한 설정 없이 약 6주 백그라운드 실행.
- 교차 검증: Hawking-Page 건은 에이전트 소그룹이 계산 대부분을 **독립적으로 2회** 수행해 문헌과 대조했고, 다른 물리학자의 독립 결과와도 일치했다. 부트스트랩 건은 다른 에이전트 2개가 같은 답에 독립 도달, Lean으로 9월 형식 검증.
- 사람: 문제 목록 요청·에이전트 설정, 물리학자의 최종 확인.

## 벤치마크 데이터

| 항목 | 값 |
|---|---|
| 모델 | Claude Fable 5.2 |
| 비용 | 미확인(글에 없음) |
| 권한 | 미확인 |
| 성숙도 | prototype(이론 연구, 응용 없음) |
| 기간 | 약 6주 |
| 성공률 | 22개 후보 중 2건 해결(글 기준). 이전 Claude 에이전트는 61회 병렬 시도 후 실패 |

## 성과와 수치

Λ ≈ 9.1266(기존 해석적 상한 c/8.5 대비), 최적성 증명 포함. 수치는 Anthropic 자사 연구 블로그 서술이며 외부 논문 심사 전이다 — `claimed`. 일부 증명은 OpenAI 모델의 구면 패킹 증명과 같은 전략을 따랐다고 서술.

## 재현 가이드

- 난이도: 상(도메인 검증자 필수)
- 준비물: 병렬 에이전트 실행 환경, 문제 목록, 검증 가능한 도메인 전문가, 형식 검증기(선택)
- 핵심 단계: ① 에이전트에게 후보 문제 제안 ② 문제별 에이전트 배정·보고 공유 ③ 중요 계산은 독립 2회 실행 ④ 전문가·형식 검증기로 확인

## 강의·AX 활용 포인트

"산출물을 독립 재실행과 외부 검증으로 걸러낸다"는 설계가 핵심 교훈이다. 업무 번역: 분석·감사·실험 업무에 같은 계산을 별도 에이전트가 두 번 하게 하는 이중 수행 패턴. 관련: [[2026-11-20-anthropic-alpoge-riemann-hypothesis-claim]], [[wolk-claude-dwarf-planet-candidate-search]].

## 출처

- [Anthropic Research](https://www.anthropic.com/research/claude-black-hole-physics) ([[raw/2026-11/2026-11-19-anthropic-black-hole-physics]]) — HN 580점
