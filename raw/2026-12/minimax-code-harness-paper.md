# MiniMax Code: Harness Engineering for Agent Efficiency (arXiv:2612.13801) — 수집 메모

원문: https://arxiv.org/abs/2612.13801 · 코드: https://github.com/minimax-ai/minimax-code (2,952 stars)
(Papers with Code trending API 수집. 2026-12-11 스캔 수집, date_published: 2026-12-08, paper_age_days: 2)

## abstract 전문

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

## 활용

[[freehand-minimal-agent-harness-benchmark]] 2026-12-11 후속 절에 반영 — Freehand·HarnessTax와
같은 "하네스 최소주의" 결론을 실제 오픈소스 제품으로 뒷받침하는 사례.
