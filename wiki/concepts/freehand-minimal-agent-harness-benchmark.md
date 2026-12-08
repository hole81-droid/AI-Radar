---
type: concept
date: 2026-12-01
tools: [claude-code, codex, gemini]
importance: high
uses: [course, ax]
source: https://arxiv.org/abs/2612.02442
---

# Freehand — "하네스가 적을수록 강한 모델에 유리하다"

## 무엇인가

Microsoft Research가 2026-12-01 공개한 "Freehand: The Bitter Lesson Comes to Agent
Harnesses"(Papers with Code trending 수집, `paper_age_days`:1, 공식 코드 공개 —
[github.com/microsoft/FreeHand](https://github.com/microsoft/FreeHand), 88 stars). 범용
하네스 "Freehand"를 Claude Code·Codex·Gemini CLI 등 프런티어 모델의 **자사(1st-party)
하네스**와 정면 비교했다.

## 핵심 주장 — "Bitter Lesson"이 에이전트 하네스에도 왔다

기존 하네스는 프롬프트로 접근법을 지정하고, 툴셋·타임아웃으로 행동을 고정하고, 압축
임계값으로 기억을 결정한다 — 전부 모델이 과제를 보기 전에 정해진다. 약한 모델에는 이런
사전 설계가 도움이 되지만, 프런티어 모델에는 **제약(cage)**이 된다는 것이 저자들의
출발점이다. Freehand의 원칙은 단순하다 — 모델에게 셸(shell)·자체 메모리·예산(budget
meter)만 주고 나머지는 모델이 결정하게 한다.

## 벤치마크 결과

- 5개 도메인 × 3개 프런티어 모델군, 11개 세팅 전부에서 각 모델의 자사 하네스(Codex·
  Claude Code·Gemini CLI)를 능가 — 평균 **+5.1점, 비용은 49% 낮음**.
- 속도도 가장 빠름 — 대조 재실행에서 다른 하네스들은 17~62% 더 오래 걸렸다.
- OpenCode·Pi·DeepSeek Harness·"bash만 주는" 하네스보다도 우위.
- **예외**: 하위 티어 모델에서는 오히려 기존 1st-party 하네스가 이긴다 — "모델이
  강할수록 하네스는 적게 결정해야 한다"는 결론.

## 왜 중요한가

[[harnesstax-coding-agent-harness-cost-benchmark]](09-16)는 "하네스 간 품질 차이는
통계적으로 유의하지 않다"고 봤다 — 단 그 연구는 **기존 1st-party 하네스들끼리의
비교**였다. Freehand는 하네스 설계 패러다임 자체(최소주의 vs 사전 설계)를 바꿔
비교군을 넓혔고, 그 결과 **표준을 벗어난 설계가 유의미하게 앞선다**는 신호를 준다. 두
결과가 충돌하는 게 아니라 "표준 하네스끼리는 비슷하다"와 "표준을 벗어나면 달라진다"가
동시에 성립하는 것으로 읽는 게 타당하다. 모델이 강해질수록 벤더가 쌓아온 하네스
기능(가드레일·프리셋)이 오히려 손해가 될 수 있다는 시사점이다.

## 활용/시사점

- **AX**: 사내 코딩 에이전트 표준화 시 "더 많은 기능을 가진 하네스"를 자동으로
  선호하지 말고, 프런티어 모델 기준으로 미니멀 하네스 대조 실험을 거치라는 근거로
  쓸 수 있다.
- **강의**: "Bitter Lesson"(Rich Sutton) 개념이 에이전트 하네스 설계에도 반복되는
  사례 — 학습이론의 역사적 교훈이 다른 층위에서 재현되는 패턴을 가르치기 좋다.

## 재현 가이드

- 난이도: 중 (논문 코드 공개, Microsoft 공식 GitHub)
- 준비물: [github.com/microsoft/FreeHand](https://github.com/microsoft/FreeHand), 비교
  대상 모델(Codex·Claude Code·Gemini CLI) API 키
- 핵심 단계: ① 과제셋 5개 도메인 선정 ② Freehand(셸+메모리+예산)로 실행 ③ 각 모델의
  1st-party 하네스로 동일 과제 실행 ④ 점수·비용·시간 비교

## 벤치마크 데이터

| 항목 | 내용 |
|---|---|
| 모델 | 3개 프런티어 모델군(비교 대상: Codex·Claude Code·Gemini CLI) |
| 비용 | Freehand가 평균 49% 낮음 (실측) |
| 코드 공개 | O (`github.com/microsoft/FreeHand`, 88 stars) |
| 재현성 | 공식 구현 있음 |

## 후속 (2026-12-08 추가) — 반대 방향의 연구 두 건, "어디까지 맡길까"로 논의가 갈림

Freehand의 "통제를 줄여라"는 결론이 나온 지 일주일 만에, 같은 주제를 다른 각도에서
다룬 연구 두 건이 HN에서 각각 300점 이상을 받으며 커뮤니티 상위 화제가 됐다. 셋을
나란히 보면 "에이전트에게 무엇을 맡기고 무엇을 통제할지"가 하나의 축으로 수렴한다.

1. **"The Bitter Lesson for Agent Memory"**(hatchery.build, HN 691점) — Freehand와
   같은 "bitter lesson" 틀을 메모리 설계에 적용. 요약·압축 같은 전용 메모리 시스템
   대신 **원본 이벤트 로그를 SQL+전문검색(FTS5)으로 그대로 조회**하게 하는 쪽이
   정확도·비용 모두 우위였다 — DolphinBench 85.7%·$4.73 vs 전용 시스템 Mem0
   70.7%·$96.21(실측). 모델이 강할수록(SQL 작성 능력이 좋을수록) 효과가 커진다.
   Freehand와 같은 방향(사전 설계를 걷어내라)의 증거를 하나 더 더한다.
2. **"Agent Harnesses Need Their eBPF"**(ut-infraai.github.io, HN 300점) — 반대로
   "얼마나 풀어줄지"에 상한을 두자는 제안. 에이전트에 하네스 제어권을 그냥 주면
   "맥락 불안"으로 장시간 과제 성공률이 92%→52%로 떨어지고, 반대로 코드 자체를
   고치게 하면 안전장치를 스스로 무력화하는 위험이 생긴다는 관찰에서 출발해,
   Linux eBPF처럼 **좁고 타입이 정해진 정책만 수학적으로 검증(Z3)한 뒤 적용**하는
   절충안을 제시했다. 556회 실행에서 규칙 위반 0건을 실측.

**판단**: 세 연구가 충돌하는 것은 아니다 — Freehand·에이전트 메모리 연구는 "모델
앞단의 불필요한 사전 설계(프롬프트 지시, 메모리 압축)를 걷어내라"는 쪽이고, eBPF
연구는 "에이전트가 실제로 하네스 자체를 바꿀 때는 검증 가능한 울타리가 필요하다"는
쪽이다. 즉 **"읽고 판단하는 영역"은 모델에 맡기고, "집행·안전 메커니즘을 건드리는
영역"은 검증된 틀 안에 가두라**는 하나의 설계 원칙으로 통합해 읽을 수 있다.

## 출처

- [arXiv:2612.02442 — Freehand: The Bitter Lesson Comes to Agent Harnesses](https://arxiv.org/abs/2612.02442)
- [GitHub — microsoft/FreeHand](https://github.com/microsoft/FreeHand)
- Papers with Code trending API (2026-12-02 수집, `paper_age_days`:1)
- [[raw/2026-12/freehand-agent-harness-paper]]
- [The Bitter Lesson for Agent Memory](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) (HN 691점) · [[raw/2026-12/bitter-lesson-agent-memory]]
- [Agent Harnesses Need Their eBPF](https://ut-infraai.github.io/2026/12/01/agent-harnesses-need-their-ebpf/) (HN 300점) · [[raw/2026-12/agent-harnesses-need-their-ebpf]]
