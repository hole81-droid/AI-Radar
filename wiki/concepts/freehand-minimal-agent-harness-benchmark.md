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

## 후속 (2026-12-11 추가) — 벤더 자신이 "통제를 줄여라"를 실행에 옮긴 두 사례

같은 주제가 연구 바깥에서도 실측으로 확인됐다. 하나는 Anthropic이 자사 Claude Code에, 다른 하나는
MiniMax가 공개한 오픈소스 하네스에 직접 적용한 사례다.

1. **Anthropic, Claude Code 시스템 프롬프트 80%+ 제거(2026-12-08, Lance Martin, "Unhobbling Agent
   Harnesses")** — Claude Code 팀은 과거 모델의 한계를 보완하려 넣었던 지시문(검증 의례,
   강제 리뷰 단계, 하위 에이전트로의 강제 위임, 대문자 강조어 등)이 **최신 모델에서는 오히려
   비용만 늘린다**는 것을 확인하고 제거했다 — 코딩 평가에서 **측정 가능한 성능 손실 없이**
   시스템 프롬프트의 80% 이상을 걷어냈다. 실측 비용 데이터: "매번 검증하라"는 지시는 정확도
   개선 없이 티켓당 비용을 **23%** 높였고, "모든 툴 호출을 리뷰어가 검사"하게 하는 규칙은
   정확도 개선 없이 비용을 **약 89%** 높였다. 결론 인용: "이전 모델에 딱 맞던 하네스가 새
   모델에는 과잉 제약이 된다." Microsoft의 Freehand 접근("셸·자체 메모리·예산만 주고 나머지는
   모델이 결정하게 하라")을 직접 인용하며 같은 원칙으로 정리했다.
2. **MiniMax, 오픈소스 하네스 "MiniMax Code" 공개(2026-12-08, arXiv:2612.13801, GitHub
   2,952 stars)** — 같은 M4 체크포인트를 8개 주요 코딩 하네스에 태워 230개 과제로 비교했더니
   **최상위권 점수는 수렴하지만 과제당 토큰 비용은 거의 3배까지 벌어진다**는 것을 확인(이
   페이지의 HarnessTax·Freehand 결론과 같은 방향). MiniMax Code는 토큰 효율(2차 컨텍스트
   재읽기 제거)·주의 효율(비동기 모델 조율로 다중 윈도우 감시 부담 해소)·레버리지 효율(재사용
   가능한 Skill·플러그인 패키징) 3개 층위를 설계해 **Claude Code와 동급 품질을 57% 적은
   토큰(과제당 비용 절반 이하)으로 달성** — 토큰당 품질 기준 Pareto 프런티어에 올랐다고 주장
   하며 MIT 라이선스로 공개했다.

**판단**: 두 사례 모두 "모델이 강해질수록 하네스의 사전 설계(지시문·강제 검증 단계)는 비용만
늘리는 과잉 제약이 된다"는 Freehand의 핵심 주장을 **연구가 아니라 실제 제품·오픈소스로** 뒷받침한다.
다만 MiniMax Code의 "57% 절감"은 회사 자체 발표(동일 모델 조건)이고, Anthropic의 23%/89% 비용
증가 수치도 Anthropic 자체 테스트라 — 독립 재현은 아직 없다는 점은 구분해 읽을 것.

## 출처

- [arXiv:2612.02442 — Freehand: The Bitter Lesson Comes to Agent Harnesses](https://arxiv.org/abs/2612.02442)
- [GitHub — microsoft/FreeHand](https://github.com/microsoft/FreeHand)
- Papers with Code trending API (2026-12-02 수집, `paper_age_days`:1)
- [[raw/2026-12/freehand-agent-harness-paper]]
- [The Bitter Lesson for Agent Memory](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) (HN 691점) · [[raw/2026-12/bitter-lesson-agent-memory]]
- [Agent Harnesses Need Their eBPF](https://ut-infraai.github.io/2026/12/01/agent-harnesses-need-their-ebpf/) (HN 300점) · [[raw/2026-12/agent-harnesses-need-their-ebpf]]
- [Unhobbling Agent Harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) (Lance Martin, 2026-12-08)
- [arXiv:2612.13801 — MiniMax Code: Harness Engineering for Agent Efficiency](https://arxiv.org/abs/2612.13801) · [GitHub — minimax-ai/minimax-code](https://github.com/minimax-ai/minimax-code) (2,952 stars)
- Papers with Code trending API (2026-12-11 수집, `paper_age_days`:2)
