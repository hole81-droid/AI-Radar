---
type: use-case
date: 2026-12-01
tools: [claude]
mechanism: [cli-pipeline]
domain: customer-support
task: 이커머스 판매자를 위한 AI 고객지원 에이전트(주문상태·반품·환불 문의 1차 응대)
outcome: 성수기 중 주 모델(Claude) 계정이 정지됐지만 멀티 프로바이더 폴백 설계로 머천트는 장애를 체감하지 못함
model: Claude Opus 5.5 (주 모델) + 폴백 모델(미확인, 사전 연결)
cost: 미확인
permissions: 미확인
maturity: production
evidence: claimed
importance: medium
uses: [ax]
source: https://weli.dev/blog/anthropic-suspended-us-in-the-most-critical-time-of-the-year/
---

> **공식**: Claude(Opus 5.5)로 cli-pipeline 방식 고객지원 에이전트를 활용해 이커머스
> 주문·반품·환불 문의 자동응대를 수행 → 성수기 중 계정 정지에도 멀티 프로바이더 폴백으로
> 고객사(머천트)는 장애를 전혀 체감하지 못함

## 무엇을 자동화했나

Weli는 온라인 쇼핑몰(이커머스) 판매자를 위한 AI 고객지원 에이전트를 만드는 스타트업이다.
Claude를 주 모델로 써서 머천트의 주문 상태·반품·환불 문의에 1차 응대하고, 매 변경을
배포하기 전 **스크립트화된 고객지원 대화를 자동 실행하는 테스트 스위트**로 품질을
검증한다.

## 어떻게 구성했나 (아키텍처)

- **주 모델**: Claude Opus 5.5로 실제 고객 문의 응대.
- **회귀 테스트 파이프라인**: 배포 전 자사 에이전트에 스크립트화된 지원 대화를 반복
  실행 — 이 자동화 테스트 트래픽이 Anthropic Trust & Safety의 "distillation(증류)
  의심" 플래그에 걸린 것으로 추정.
- **멀티 프로바이더 폴백**: 단일 모델·단일 공급자에 의존하지 않도록 설계 단계에서부터
  대체 모델을 미리 연결해둔 것이 핵심 — 정지 사고가 실제로 터졌을 때 이 설계가
  비즈니스를 구했다.

## 벤치마크 데이터

| 항목 | 내용 |
|---|---|
| 모델 | Claude Opus 5.5(주) + 폴백 모델(미확인) |
| 비용 | 미확인 |
| 권한 설계 | 미확인 |
| 성숙도 | production |
| 근거 유형 | claimed(창업자 블로그 1차 글 + HN 토론, 제3자 검증 없음) |

## 성과와 수치

- 사건: 블랙프라이데이 다음 주(연중 최대 성수기) Anthropic이 "distillation 의심"으로
  24시간 내 답변을 요구 → Weli는 수 시간 내 코드·로그를 제시했으나 **1주일간 무응답** →
  이후 계정이 정지(케이스 번호·이의제기 경로 없음).
- 결과: **머천트들은 장애를 전혀 체감하지 못함** — 폴백 모델이 이미 연결되어 있었기
  때문. 정량적 다운타임·전환 비용 수치는 공개되지 않음(claimed, 자기 보고).
- HN 토론(480점+)은 Anthropic의 자동화된 리스크 통제가 정당한 유료 고객을 오탐으로
  정지시키고 이의제기 경로가 없다는 점을 주요 쟁점으로 다룸.

## 재현 가이드

- **난이도**: 중. 기술적으로 복잡한 구현은 아니나, 벤더 1곳에 묶이지 않도록 처음부터
  아키텍처를 설계해야 한다는 조직적 의사결정이 선행돼야 한다.
- **준비물**: 주 모델 API(Claude 등) + 대체 모델 API(최소 1개) + 런타임 라우팅/폴백
  전환 로직.
- **핵심 단계**:
  1. 고객 응대 로직을 특정 벤더 API에 하드코딩하지 않고 모델 호출 계층을 추상화.
  2. 폴백 모델을 "장애 시에만 쓰는 비상용"이 아니라 상시 연결·주기적 헬스체크 대상으로
     유지.
  3. 자동화 테스트 트래픽이 벤더의 오남용 탐지(특히 distillation 탐지)에 걸릴 수
     있음을 인지하고, 필요하면 사전에 벤더와 소통 경로를 확보.
  4. 벤더 계정 정지 시 수동 전환이 아니라 자동 전환되도록 설계.

## 강의·AX 활용 포인트

- **강의**: "AI 벤더 1곳에만 의존하지 말라"는 리스크 관리 원칙을 실제 사고 사례로
  가르칠 수 있는 교재 — 이론이 아니라 실전에서 비즈니스를 구한 사례.
- **AX**: 프로덕션에 AI를 투입하는 조직이라면, 벤더의 자동화된 오남용 탐지(계정 정지)가
  오탐을 일으킬 수 있고 이의제기 경로가 불투명할 수 있다는 점을 전제하고, 핵심 업무일수록
  멀티 프로바이더 이중화를 기본값으로 둘 근거가 된다.

## 출처

- [weli.dev — Anthropic suspended us in the most critical time of the year](https://weli.dev/blog/anthropic-suspended-us-in-the-most-critical-time-of-the-year/)
- [Hacker News 토론](https://hn.today/s/anthropic-suspended-us-in-the-most-critical-time-of-the-year) (480점+)
- [[raw/2026-12/weli-anthropic-suspension]]
