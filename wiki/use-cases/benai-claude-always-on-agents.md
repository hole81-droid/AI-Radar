---
type: use-case
date: 2026-12-28
tools: [claude]
mechanism: [cron-routines]
domain: personal-productivity
task: Claude가 알아서 작업을 시작하고 노트북을 닫아도 클라우드에서 계속 진행한 뒤 완료 시 알림을 보내도록 설정
outcome: 4가지 트리거 방식(수동 시작/예약/이벤트 발생 즉시 트리거 등) 정리, 정량 성과는 미확인
model: 미확인
cost: 미확인
permissions: 미확인
maturity: production
evidence: anecdotal
importance: medium
uses: [course]
source: https://www.youtube.com/watch?v=5ulv7Ca1y5M
---

# Ben AI, Anthropic 공식 가이드 기반 "Claude 24/7 상시 가동" 4가지 설정법

> **공식**: Claude(Claude Duet + cron 성격의 트리거 설정)를 활용해 "에이전트를 언제·어떻게
> 깨울 것인가"를 설계 → 노트북을 닫아도 작업이 클라우드에서 계속 진행되고 완료 시 알림
> (일화, 정량 미확인)

## 무엇을 자동화했나

Anthropic이 공식 아티클 "Building always-on agents"에서 설명한 개념 — Claude가 스스로
작업을 시작하고, 사용자의 기기가 꺼져 있어도 클라우드에서 작업을 이어가며, 끝나면
사용자에게 메시지를 보낼 수 있다 — 을 실제로 **언제 어떻게 트리거할 것인가**라는 설정
단계로 분해한 튜토리얼이다. "자동화 자체"가 아니라 **자동화를 깨우는 방아쇠 설계**가
핵심 주제다.

## 어떻게 구성했나 (아키텍처)

영상은 4가지 트리거 방식을 챕터로 구분해 비교한다(타임스탬프 기준):

1. **Way #1** (01:38) — 기본적인 수동/즉시 실행형 상시 세션 구성
2. **Way #2** (04:45) — 예약(scheduled) 기반 반복 실행
3. **Way #3** (06:43) — Claude Duet을 이용한 클라우드 지속 실행(노트북을 닫아도 작업 유지)
4. **Way #4** (10:28) — **다른 도구에서 이벤트가 발생하는 순간 Claude를 즉시 트리거**하는
   방식(예: 외부 서비스의 상태 변화를 감지해 그 즉시 에이전트를 깨우는 구조)

영상 제작자는 어느 방식을 자신이 고를지와 설정 단계를 순서대로 안내하고, 스킬·프롬프트
템플릿을 담은 무료 툴킷을 함께 배포한다(제작자 자체 배포, 품질·내용은 검증 불가).

## 벤치마크 데이터

| 항목 | 내용 |
|---|---|
| 모델 | 미확인 |
| 비용 | 미확인 |
| 권한 | 미확인(영상에서 권한 설계를 구체적으로 다루지 않음) |
| 성숙도 | production (기반 기능인 Claude Duet은 기존 [[2026-10-21-anthropic-claude-duet-launch]] 참조로 정식 출시 상태) |

## 성과와 수치

정량 수치는 공개되지 않았다(일화 수준). 4가지 방식의 비교 기준(설정 난이도·반응
속도·지속성)도 영상 안에서 제작자의 주관적 추천으로만 제시돼, 벤치마크로 인용하기는
이르다.

## 재현 가이드

- **난이도**: 중 (기능 자체는 Claude UI에서 설정 가능하지만, "이벤트 발생 즉시 트리거"
  방식은 외부 도구 연동이 필요해 상대적으로 손이 더 간다)
- **준비물**: Claude 유료 플랜, Claude Duet 접근 권한, (Way #4를 쓰려면) 트리거로 쓸
  외부 도구의 이벤트/웹훅
- **핵심 단계**:
  1. 자동화하려는 작업이 "한 번 실행"인지 "반복 실행"인지 "이벤트 반응형"인지부터
     구분한다
  2. 반복 작업이면 예약 트리거(Way #2), 장시간 작업이면 Claude Duet의 클라우드 지속
     실행(Way #3)을 먼저 검토한다
  3. 외부 시스템의 상태 변화에 바로 반응해야 하는 작업만 이벤트 트리거(Way #4)로
     구성한다 — 설정 복잡도가 가장 높으므로 꼭 필요한 경우로 한정
  4. 완료 알림 경로(메시지)를 먼저 확인해, 결과를 놓치지 않는지 점검한다

## 강의·AX 활용 포인트

- **course**: "에이전트를 어떻게 자동화하는가"보다 "에이전트를 언제 깨울 것인가"라는
  트리거 설계 축을 별도로 가르칠 수 있는 소재 — 수동 실행·예약·이벤트 반응형을
  구분해 업무 특성에 맞는 트리거를 고르게 하는 프레이밍으로 쓸 수 있다.
- **ax**: 조직 도입 시 "상시 가동 에이전트"를 검토한다면, 이벤트 트리거형(Way #4)이
  가장 강력하지만 외부 시스템 연동·권한 설계 부담도 가장 크다는 점을 먼저 설명해야
  한다 — 영상 자체는 권한·비용을 다루지 않아 이 부분은 별도 확인이 필요하다.

## 출처

- [Ben AI — "Anthropic Just Revealed How to Make Claude Work 24/7"](https://www.youtube.com/watch?v=5ulv7Ca1y5M) (2026-12-28)
- [Anthropic — Building always-on agents](https://claude.com/resources/articles/building-always-on-agents)
- [Claude Duet 공식 페이지](https://claude.com/product/claude-duet) · 기존 [[2026-10-21-anthropic-claude-duet-launch]]
- raw: [[raw/2026-12/benai-claude-always-on-agents]]
