---
type: use-case
date: 2026-12-08
tools: [claude-code]
mechanism: [cli-pipeline, skills]
domain: dev-automation
task: 코딩 에이전트 하네스를 토큰·주의력(attention)·재사용(leverage) 3개 층위로 재설계해 같은 모델로도 과제당 비용을 낮추는 작업
outcome: Claude Code 대비 토큰 57% 절감(토큰 비용 절반 이하)을 주장, 같은 토큰 예산에서 더 적게 쓰면서도 더 높은 점수를 낸 경쟁 하네스는 없었음(벤더 자체 보고)
model: M4(동일 체크포인트를 8개 하네스에 공통 적용, 벤더명 미세분 공개)
cost: 미확인(절감률만 공개, 절대 비용 수치는 없음)
permissions: 미확인
maturity: prototype
evidence: claimed
importance: medium
uses: [course, ax]
source: https://arxiv.org/abs/2612.13801
---

> **공식**: MiniMax Code(cli-pipeline+skills 기반 신규 하네스)로 토큰·주의력·재사용
> 3층위 효율을 재설계 → Claude Code 대비 토큰 57% 절감을 주장(벤더 자체 보고, claimed)

## 무엇을 자동화했나

MiniMax가 자사 코딩 에이전트 하네스 "MiniMax Code"를 공개하며, **"하네스는 모델을 감싸는
얇은 포장일 뿐"이라는 통념**에 반박하는 벤치마크를 제시했다. 동일한 모델 체크포인트(M4)를
8개 주요 코딩 하네스(Claude Code 포함)에 얹어 230개 과제로 돌린 결과, 최상위권 점수는
수렴하는데 **과제당 토큰 비용은 거의 3배까지 벌어졌다** — "하네스가 비용을 아끼면 그만큼
사람의 주의력(attention) 소모로 떠넘겨진다"는 문제의식에서 출발해 3개 층위의 효율을
동시에 다루는 설계를 제시했다.

- **토큰 효율(Token Efficiency)**: 매 턴마다 전체 컨텍스트를 다시 읽는 2차 함수적
  재읽기(quadratic context re-reading)를 없애는 구조.
- **주의력 효율(Attention Efficiency)**: 비대칭 모델 조율로 개발자가 여러 창을 동시에
  감시해야 하는 부담을 줄임.
- **레버리지 효율(Leverage Efficiency)**: 검증된 워크플로를 재사용 가능한 스킬·플러그인·
  "Mini App"으로 패키징해 반복 작업을 축적된 자산으로 전환.

## 어떻게 구성했나 (아키텍처)

"전체 시스템 효율"을 **품질 하한선(non-inferiority quality gate)을 지킨 상태에서, 희소
자원 1단위당 받아들여지는 작업량**으로 정의하고, 이 지표를 코딩 에이전트 설계의 기본
단위로 삼았다. 즉 모델 교체가 아니라 **하네스 엔지니어링 자체**가 효율을 가르는
변수라는 틀이다. MIT 라이선스로 코드를 오픈소스 공개했다(공식 구현 저장소 2개 보유,
`has_official_implementation=true`).

## 벤치마크 데이터

| 항목 | 내용 |
|---|---|
| 모델 | M4(동일 체크포인트, 벤더명 미세분 공개) |
| 비용 | 미확인 — Claude Code 대비 "57% 토큰 절감"만 공개, 절대 금액 비공개 |
| 권한 | 미확인 |
| 성숙도 | prototype(논문+오픈소스 코드, 프로덕션 배포 사례 미확인) |
| 증거 유형 | claimed — **MiniMax 자사 발표**. harnesstax처럼 제3자 독립 통계 검정을 거친
것이 아니라, 벤더가 자사 제품을 자사 벤치마크로 홍보한 결과다. |

## 성과와 수치

- 8개 하네스·230개 과제 공통 실험에서 **동일 품질대에서 토큰 비용이 최대 약 3배 차이**
  (벤더 보고).
- MiniMax Code는 Claude Code보다 **57% 적은 토큰(토큰 비용 절반 이하)**으로 "프론티어급"
  품질을 달성했다고 주장. 더 적은 토큰으로 더 높은 점수를 낸 경쟁 하네스는 없었다고
  명시(벤더 자체 보고, **독립 검증 없음**).

## 재현 가이드

- 난이도: 중 — 오픈소스 코드가 있어 직접 구동은 가능하나, 비교 실험(8개 하네스·230개
  과제) 전체를 재현하려면 상당한 컴퓨팅·시간이 필요하다.
- 준비물: 동일 모델 API 키, 비교 대상 하네스 설치, 과제셋 확보.
- 핵심 단계: ① 동일 모델 체크포인트 고정 ② 하네스별 토큰·턴 수 로깅 ③ 품질 하한선
  통과 여부 확인 ④ 토큰/주의력/레버리지 3개 지표로 결과 분해.

## 강의·AX 활용 포인트

- **AX**: [[harnesstax-coding-agent-harness-cost-benchmark]](통제실험·통계검정을 거친
  제3자 연구)와 나란히 읽으면 "벤더 자체 벤치마크"와 "독립 검증 연구"의 신뢰도 차이를
  구분해 가르치는 좋은 대조 자료가 된다 — 이 페이지의 수치는 **검증 전 주장**으로
  다뤄야 한다.
- **강의**: "같은 모델, 다른 하네스"가 비용에 미치는 영향을 설명할 때 쓸 수 있는 최신
  사례. 토큰/주의력/레버리지 3층 분해 틀 자체는 하네스 설계를 가르칠 때 재사용 가능한
  프레임워크다.

## 출처

- [arXiv — MiniMax Code: Harness Engineering for Agent Efficiency (2612.13801)](https://arxiv.org/abs/2612.13801)
- [Papers with Code — trending](https://paperswithcode.co/api/v1/papers/trending)
- 관련: [[harnesstax-coding-agent-harness-cost-benchmark]] · [[freehand-minimal-agent-harness-benchmark]]
