# MiniMax Code: Harness Engineering for Agent Efficiency — 수집 메모 (병렬 세션 중복 수집, 둘 다 보존)

## 수집 1 (2026-12-11 세션)

원문: https://arxiv.org/abs/2612.13801 · 코드: https://github.com/minimax-ai/minimax-code (2,952 stars)
(Papers with Code trending API 수집. 2026-12-11 스캔 수집, date_published: 2026-12-08, paper_age_days: 2)

### abstract 전문

Agent harnesses are often dismissed as thin wrappers around a model, yet running the same
M4 checkpoint across eight mainstream coding harnesses on 230 tasks shows that while
top-tier scores converge, per-task token cost varies nearly threefold. Because an agent
that saves compute by exhausting its user merely shifts the bill into a human attention
tax, we formulate whole-system efficiency -- accepted work per unit of scarce resource
under a non-inferiority quality gate -- across three human-centered layers: Token
Efficiency (eliminating quadratic context re-reading), Attention Efficiency (freeing
developers from multi-window supervision via asymmetric model coordination), and
Leverage Efficiency (packaging proven workflows into reusable skills, plugins, and Mini
Apps that compound across tasks). Engineered across all three layers, MiniMax Code
stands on the Pareto frontier -- matching Claude Code's frontier quality using 57% fewer
tokens (less than half the token cost per task), with no harness scoring higher on fewer
tokens -- and is open-sourced under the MIT license.

### 활용

[[freehand-minimal-agent-harness-benchmark]] 2026-12-11 후속 절에 반영 — Freehand·HarnessTax와
같은 "하네스 최소주의" 결론을 실제 오픈소스 제품으로 뒷받침하는 사례.

## 수집 2 (2026-12-13 세션, 소급)

- URL: https://arxiv.org/abs/2612.13801 (Papers with Code trending)
- 사건일: 논문 공개 2026-12-08, Papers with Code trending 포착 2026-12-13. 수집: WebFetch(arxiv abstract)
- 동일 모델 체크포인트(M4)를 8개 코딩 하네스(Claude Code 포함)에 적용, 230개 과제 실행 —
  최상위 점수는 수렴하지만 과제당 토큰 비용은 거의 3배 차이.
- 3개 효율 층위: 토큰 효율(2차함수적 컨텍스트 재읽기 제거), 주의력 효율(비대칭 모델 조율로
  멀티윈도우 감시 부담 감소), 레버리지 효율(워크플로를 스킬·플러그인·Mini App으로 재사용).
- 핵심 수치(벤더 자체 보고, claimed): Claude Code 대비 토큰 57% 절감(토큰 비용 절반 이하),
  더 적은 토큰으로 더 높은 점수를 낸 경쟁 하네스 없음.
- MIT 라이선스 오픈소스, 공식 구현 저장소 2개(has_official_implementation=true).
- Papers with Code 메타: paper_age_days ≈ 4.9(2026-12-13 기준), source=arxiv.

### 활용

[[minimax-code-harness-efficiency]] use-case 페이지로 반영(2026-12-12 세션).
