---
type: use-case
date: 2026-12-11
tools: [agent-s4]
mechanism: [computer-use-agent, subagents]
domain: dev-automation
task: 컴퓨터 사용(computer-use) 에이전트가 고정된 인터페이스 대신 스스로 인터페이스를 설계·진화시켜 작업 성공률을 높이는 작업
outcome: "OSWorld V2 성공률 25.9%(고정 인터페이스 대비 4.7배↑), Claude Opus(20.6%)·GPT-5.5(13.0%)를 더 낮은 비용으로 상회"
model: Qwen 3.8-27B(실험 모델), 동일 인터페이스 저장소를 GPT-5.6 Luna에도 이식해 2.2점 개선 확인
cost: 미확인 (상대적으로 "더 낮은 비용"만 공개, 절대 금액 미기재)
permissions: 미확인
maturity: prototype
evidence: measured
importance: medium
uses: [course]
source: https://arxiv.org/abs/2610.28601
---

> **공식**: Agent S4(메타에이전트+모집단 기반 진화, subagents 방식)로 컴퓨터 사용 에이전트의
> 인터페이스 자체를 설계·진화 → OSWorld V2 성공률 4.7배↑, Claude Opus·GPT-5.5를 더 낮은
> 비용으로 상회 (실측)

## 무엇을 자동화했나

컴퓨터 사용 에이전트는 보통 사람이 미리 짜놓은 고정 인터페이스(예: 스프레드시트를 셀
하나하나 클릭·타이핑)에 묶여, 더 효율적인 조작법이 있어도 쓰지 못하고 새 애플리케이션·새
모델이 나올 때마다 인터페이스를 사람이 다시 설계해야 하는 병목이 있었다. Agent S4는 이
"인터페이스 설계" 자체를 에이전트가 수행하는 작업으로 바꿨다.

## 어떻게 구성했나 (아키텍처)

- **메타에이전트**: 과거 작업 궤적(trajectory)을 분석해, 특정 애플리케이션을 다루는 "사용법
  지식"이 담긴 인터페이스 저장소(interface repository)를 구성한다.
- **모집단 기반 진화(population-based evolution)**: 여러 후보 인터페이스 저장소를 만든 뒤,
  학습에 쓰지 않은 검증용(held-out) 과제에서의 성능으로 선별한다 — 특정 과제 하나에만 맞는
  변경이 아니라 **일반화되는 개선**만 다음 세대로 남긴다.
- **모델 독립성**: 진화된 인터페이스 저장소는 다른 모델(GPT-5.6 Luna)에 그대로 적용해도
  성능이 오른다 — 인터페이스 지식이 특정 모델에 종속되지 않는다는 뜻.

## 벤치마크 데이터

| 항목 | 값 |
|---|---|
| 모델 | Qwen 3.8-27B(주 실험), GPT-5.6 Luna(이식 검증) |
| 비용 | 미확인 — Claude Opus·GPT-5.5 대비 "더 낮은 비용"만 공개 |
| 권한 설계 | 미확인 |
| 성숙도 | prototype (논문+오픈소스 코드, 프로덕션 배포 사례 미확인) |
| 증거 유형 | measured (저자 자체 벤치마크, 독립 재현 여부 미확인이나 수치가 구체적 벤치마크 기반) |

## 성과와 수치

- **OSWorld V2**: Qwen 3.8-27B + 진화된 인터페이스가 **25.9%** 성공 — 고정 인터페이스
  대비 **4.7배**, Claude Opus(20.6%)·GPT-5.5(13.0%)를 더 낮은 비용으로 상회.
- **ScienceBoard**: 58.6% 성공 vs 41.4%(기준 대비 +17.2%p).
- 같은 인터페이스 저장소를 GPT-5.6 Luna에 적용해도 held-out 과제에서 **2.2점** 개선 —
  모델 간 이식 가능성 확인.

## 재현 가이드

- **난이도**: 상 — 메타에이전트·모집단 진화 루프를 직접 구동하려면 다수의 평가 라운드가
  필요하고, 범용 컴퓨터 사용 벤치마크(OSWorld·ScienceBoard) 환경 구축이 선행돼야 한다.
- **준비물**: 오픈소스 코드(`github.com/simular-ai/agent-s`), 대상 애플리케이션의 작업
  궤적 데이터, 평가용 held-out 과제셋.
- **핵심 단계**: ① 기존 고정 인터페이스로 기준선 측정 ② 메타에이전트로 궤적 기반 인터페이스
  저장소 생성 ③ held-out 과제로 저장소 후보를 선별하는 진화 루프 실행 ④ 다른 모델에
  이식해 일반화 여부 재검증.

## 강의·AX 활용 포인트

- **강의**: "에이전트에게 작업만 맡기지 않고 작업 방법 자체도 맡긴다"는 다음 단계의
  에이전트 설계 패턴을 보여주는 사례 — 하네스/인터페이스 설계를 다루는 수업에서
  [[freehand-minimal-agent-harness-benchmark]](하네스가 결정을 적게 할수록 유리하다는
  같은 문제의식)와 비교하면 좋다.
- **AX**: RPA·화면 자동화를 도입한 조직이 "사람이 설계한 매크로"의 한계를 겪고 있다면,
  고정 스크립트 대신 에이전트가 스스로 조작 패턴을 개선하는 방향이 있다는 것을 보여주는
  초기 근거 — 다만 prototype 단계이며 비용·권한 데이터가 없어 바로 도입 판단에는 못 쓴다.

## 출처

- [arXiv — Evolving Agent Interfaces (2610.28601)](https://arxiv.org/abs/2610.28601)
- [GitHub — simular-ai/agent-s](https://github.com/simular-ai/agent-s)
- [Papers with Code — trending](https://paperswithcode.co/api/v1/papers/trending)
- raw: `raw/2026-12/agent-s4-evolving-agent-interfaces.md`
