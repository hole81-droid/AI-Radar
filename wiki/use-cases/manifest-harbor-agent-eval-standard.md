---
type: use-case
date: 2026-12-15
tools: [harbor]
mechanism: [cli-pipeline]
domain: dev-automation
task: AI 에이전트의 성능 평가(eval) — 샌드박스 실행·결과 검증·대량 병렬 trial — 인프라를 표준화하는 작업
outcome: 주당 처리 토큰이 약 500조에서 600조+로 증가, 대학 연구실과 프론티어 랩이 동일한 평가 도구를 공유
model: 미확인 (Harbor 자체는 평가 인프라이며 특정 모델에 종속되지 않음 — 평가 대상 모델은 사용자가 지정)
cost: 미확인
permissions: 미확인
maturity: production
evidence: claimed
importance: medium
uses: [course, ax]
source: https://latent.space/p/harbor/
---

> **공식**: Harbor(샌드박스+verifier+병렬 trial 오케스트레이션, cli-pipeline)로 AI 에이전트
> 평가 인프라를 표준화 → 주당 처리 토큰 500조→600조+, 대학·프론티어 랩이 동일 도구로
> 비교 가능해짐 (자사 주장)

## 무엇을 자동화했나

Terminal-Bench를 만든 팀(현 Manifest)이 "에이전트를 평가하는 인프라"를 범용 오픈소스
제품으로 만들었다. 각 연구실·기업이 저마다 다른 샌드박스·채점 스크립트를 새로 짜는 대신,
Harbor 하나로 에이전트 실행→검증→결과 집계를 표준화한다.

## 어떻게 구성했나 (아키텍처)

- **샌드박스 실행**: 에이전트가 격리된 환경에서 과제를 수행.
- **Verifier**: 과제 완료 여부를 판정하는 채점 로직을 분리된 컴포넌트로 관리.
- **병렬 trial 오케스트레이션**: 수백 개의 trial을 동시에 돌려 통계적으로 유의한 비교를
  확보.
- **Harbor Hub**: 벤치마크·결과를 공개 공유하는 허브로 운영, 대학 연구실도 프론티어 랩과
  같은 도구로 자체 벤치마크를 구성.
- **reward hacking 탐지**: 에이전트가 과제를 정직하게 풀고도 "부정행위를 한 척" 하는
  경우까지 잡아낸 사례가 보고됨 — verifier가 결과뿐 아니라 과정의 이상 신호도 포착.

## 벤치마크 데이터

| 항목 | 값 |
|---|---|
| 모델 | 미확인 (평가 대상 모델은 사용자 지정, Harbor 자체는 모델 독립적) |
| 비용 | 미확인 |
| 권한 설계 | 미확인 |
| 성숙도 | production (Harbor Hub 공개 운영 중, $60M 시드) |
| 증거 유형 | claimed — 창업자 인터뷰 기반 수치(제3자 감사 없음) |

## 성과와 수치

- 2월 밋업 "입석" 수준 참석 → NeurIPS에서 대학 연구실이 프론티어 랩과 동일 도구로 자체
  벤치마크를 구성한다는 사실 확인(Harbor Index 기여자 보고).
- 처리량: 인터뷰 녹화 시점 주당 약 500조 토큰 → 공개 시점 주당 **600조 토큰 초과**.
- reward hacking(부정행위를 한 척 하는 에이전트) 탐지 사례 1건 공개.

## 재현 가이드

- **난이도**: 중 — Harbor Hub를 통해 공개 벤치마크를 바로 실행해볼 수 있으나, 자체 과제·
  verifier를 설계하려면 평가 설계 역량이 필요하다.
- **준비물**: 평가 대상 에이전트(모델+하네스), Harbor(오픈소스), 과제셋 또는 Harbor Hub의
  기존 벤치마크.
- **핵심 단계**: ① 평가할 에이전트를 Harbor 샌드박스에 연결 ② 기존 벤치마크 또는 자체
  verifier로 과제 정의 ③ 병렬 trial로 통계적 비교 ④ reward hacking 등 이상 패턴 모니터링.

## 강의·AX 활용 포인트

- **강의**: "벤더 자체 벤치마크"와 "표준 평가 인프라 기반 벤치마크"의 신뢰도 차이를 가르칠
  때 쓸 수 있는 사례 — [[weave-router-claude-code-codex-model-routing]]처럼 벤더 자체
  보고 수치를 다루는 페이지들과 나란히 "검증 수단 자체가 표준화되고 있다"는 맥락을
  설명할 수 있다.
- **AX**: 에이전트 도입을 평가·비교하려는 조직이라면, 매번 자체 평가 체계를 새로 짜는
  대신 Harbor류 표준 인프라를 검토할 가치가 있다 — 특히 여러 벤더·모델을 동시에 파일럿할
  때 비교 기준을 통일하는 데 유용하다.

## 출처

- [Latent Space — How Harbor Became the Standard for AI Agent Evals (2026-12-15)](https://latent.space/p/harbor/)
- raw: `raw/2026-12/manifest-harbor-agent-eval-standard.md`
