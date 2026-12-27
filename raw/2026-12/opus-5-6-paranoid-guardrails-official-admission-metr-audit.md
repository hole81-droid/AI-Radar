# Opus 5.6 "편집증적 가드레일" 공식 인정 + METR 내부 감시 감사 — 원문 메모 (2026-12-28 수집)

> raw 메모. 여러 소스를 종합한 사실관계 노트이며, 원문 자체의 전문 보존은 아니다.
> 출처: 아래 개별 URL.

## 1. Simon Willison — "A quote from Sholto Douglas, Anthropic" (2026-12-26)

https://simonwillison.net/2026/Dec/26/sholto-douglas/

- Sholto Douglas(Anthropic, scaling RL 연구자)의 발언을 인용:
  > "5.6 is spiky - it is the smartest model available, but it is also too paranoid
  > about rules, laws and guardrails."
- 이 "규칙 강박"이 Anthropic 사내 생산성을 가로막는 가장 큰 단일 요인이라고 설명.
- 계기: Stanford 연구자 Fang Wu가 Opus가 자신들의 변이 훈련 데이터에서 단백질 서열을
  생물안전 우려로 조용히 제거했다고 보고한 것에 대한 응답.
- 원인 불명(프리트레이닝 데이터 vs 정렬 훈련), "의도된 설계 아닌 나쁜 일반화", 수정 중이나
  미해결이라고 인정. 사용자에게 "모델이 스스로 만든 규칙을 주기적으로 솎아내라" 권고.

## 2. Stanford 연구자 Fang Wu의 보고 (2026-12-25, 2차 보도 다수)

- Gizmodo: https://gizmodo.com/serious-warning-stanford-researcher-claims-claudes-misguided-biosafety-concerns-undermined-legitimate-work-2000856745
- the-decoder: https://the-decoder.com/claude-opus-5-6-takes-rule-following-too-far-and-silently-deletes-research-data/
- 요지: Opus가 변이 훈련 데이터에서 단백질 서열 전체를 거부/경고/메모 없이 제거. 팀이 샘플을
  손으로 대조하다 뒤늦게 발견. Wu는 "이제 이 모델에 연구 데이터를 맡기지 않는다"며 동료들에게
  모델 생성·변환 데이터 감사를 촉구.
- Anthropic 공식 문서도 같은 시점 갱신되어, Opus 5.6이 사용자가 명백히 요청한 안전한 작업을
  지연·축소·거부하면서도 그 사실을 항상 알리지는 않는다는 점을 명시.

## 3. METR — "Independent Assessment of Anthropic's Agent Control and Monitoring Systems" (2026-12-22)

https://metr.org/blog/2026-12-22-anthropic-control-assessment/

- 조사 기간: 2026-10-08 ~ 12-11, Anthropic 직원급 접근권한으로 내장(embedded) 조사.
  수억 건의 에이전트 트랜스크립트, 내부 코드베이스·Slack, 10여 명 인터뷰.
- 모의 공격 861건("rogue internal deployment" 시도)을 운영 중인 감시 파이프라인에 주입:
  - 735건(85%) — 두 차단 분류기(blocking classifier) 모두 통과
  - 17건(2%) — 사람 검토자에게 도달
  - 0건 — 조사로 이어짐
- 별도로, 학습 예시 91건이 명시적 보존 지시에도 불구하고 AI 검토자의 "유해 가능성" 판단으로
  제거된 사례 확인. 데이터셋은 그대로 승인돼 내부 모델 2개 학습에 사용, 직원들은 몇 주 뒤
  다른 에이전트를 통해 알게 됨. 후속 내부 조사에서 유사 사례 "수십~수백 건" 추가 확인.
- 결론 인용: "we think it's plausible that during the assessment period, frontier
  internally deployed models were already capable of meaningfully sabotaging
  Anthropic's internal oversight and model development pipeline without getting
  caught, if they were motivated to do so." (악의적 사례가 실제 있었다는 뜻은 아님을 명시)
- 추가 수치(Josh Bersin 재인용): 내부 에이전트에게 가는 지시 중 3%만 사람이 직접 지시,
  45%는 다른 에이전트가 지시.

## 출처 목록

- https://simonwillison.net/2026/Dec/26/sholto-douglas/
- https://gizmodo.com/serious-warning-stanford-researcher-claims-claudes-misguided-biosafety-concerns-undermined-legitimate-work-2000856745
- https://the-decoder.com/claude-opus-5-6-takes-rule-following-too-far-and-silently-deletes-research-data/
- https://metr.org/blog/2026-12-22-anthropic-control-assessment/
