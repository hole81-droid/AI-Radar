---
type: use-case
date: 2026-11-26
tools: [claude-code]
mechanism: [cli-pipeline, skills]
domain: sales
task: 영업·마케팅(GTM) 리스트 구축·캠페인 데이터 작업을 코딩 에이전트로 자동화
outcome: 약 4,000만 기업 전수 분류 약 $1,500, 자격 리드당 $1~10 (제작사 추정)
model: 미확인 (프론티어 모델을 오케스트레이션에 쓴다고만 언급, 라우터 도입 예정)
cost: 4,000만 기업 분류 약 $1,500(기업당 약 1,500토큰), 자격 리드당 $1~10, 예약 통화당 $10~100
permissions: 미확인
maturity: production
evidence: claimed
importance: medium
uses: [ax, course]
source: https://latent.space/p/how-clay-builds-gtm-agents-jeff-barg-head-of-ai/
---

> **공식**: Clay로 Pi 하네스 기반 코딩 에이전트(CLI+샌드박스)를 활용해 GTM 리스트·캠페인 구축을 수행 → 4,000만 기업 분류 약 $1,500, 사용량 절반이 외부 하네스(Claude Code 등) (제작사 추정)

## 무엇을 자동화했나

세일즈·마케팅팀의 리드 리스트 구축, 기업 데이터 보강(enrichment), 캠페인 설계. 제작사 Clay의 AI 총괄 Jeff Barg가 Latent Space 인터뷰(11-26)에서 설명했다.

## 어떻게 구성했나 (아키텍처)

- **Sculptor**(2025-09 출시)는 처음에 "조회·읽기·수정 도구를 부르는 루프"였고 열 추가는 잘했지만 길고 다단계인 캠페인에 약했다. 그래서 **코딩 에이전트로 재구축**했다 — Pi 하네스 위에서 클라우드 샌드박스의 Clay CLI·Bash·Python을 연쇄 호출한다.
- **Audiences**: CRM·Gong 기록을 매칭하는 데이터 레이어로 고객·캠페인 데이터를 한 번에 본다. **Claygents**는 표 셀 단위의 웹 리서치·구조화 추출.
- 작업 큐는 BullMQ, 저장소는 Postgres·ClickHouse·Snowflake, 관찰은 LangSmith. Temporal·LangGraph는 안 쓴다. 제공자 장애·레이트리밋은 스로틀링·일시정지/재개로 처리.
- **평가**: 초기 "LLM 심판이 도구 호출을 채점"은 실사용(표 분석·백만 행)을 놓쳤다. 지금은 유스케이스별로 기대 궤적(예: 데이터 레이어 조회)과 산출물 속성(워크플로가 만들어졌는가)을 검사한다. 응답률 같은 하류 성과는 귀속이 어려워 목표로만 둔다.

## 벤치마크 데이터

| 항목 | 값 |
|---|---|
| 모델 | 미확인(오케스트레이션·심층 리서치는 프론티어, 단순 조회는 최근 모델 아무거나) |
| 비용 | 4,000만 기업 분류 약 $1,500, 자격 리드당 $1~10, 예약 통화당 $10~100 (모두 Jeff 추정) |
| 권한 | 미확인 |
| 성숙도 | production (자사 제품) |
| 규모 | 직원 약 50→600, 사업 약 10배, 사용량 Clay 에이전트 대 외부 하네스 약 50:50 |

## 성과와 수치

전부 인터뷰 중 구두 추정이라 `claimed`다. 사후학습은 추론비가 약 $10M~$100M 규모일 때만 의미가 있다는 판단도 같은 출처의 견해다.

## 재현 가이드

- 난이도: 상 (자체 제품 수준) / 업무 단위 응용은 중
- 준비물: 회사 CRM·통화 기록 접근, 코딩 에이전트(Claude Code 등), 반복 작업을 CLI로 감싼 도구
- 핵심 단계: ① 좁은 전용 도구보다 CLI·코드 실행 같은 범용 도구를 준다 ② CRM 등 데이터를 에이전트가 직접 보게 연결 ③ 실사용 유스케이스 기반 평가 ④ 에이전트가 다른 에이전트의 트레이스를 아직 잘 못 디버깅하므로 스킬은 사람이 쓴다

## 강의·AX 활용 포인트

"전용 도구 루프보다 코딩 에이전트가 낫다"는 설계 전환의 실제 사례다. 영업 조직 AX에서 단가 감각(기업 4천만 개 분류가 약 150만 원 수준이라는 추정)을 잡는 근거로 쓸 수 있다. 벤더 본인의 추정이라는 점은 반드시 병기한다. 관련: [[loop-engineering]].

## 출처

- [Latent Space — How Clay Builds GTM Agents](https://latent.space/p/how-clay-builds-gtm-agents-jeff-barg-head-of-ai/) ([[raw/2026-11/clay-gtm-agents-latent-space]]). 원문 후반 약 1.7만 자는 미확인.
