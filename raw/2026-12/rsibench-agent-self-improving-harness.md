# RSIBench: Can AI Agents Improve Their Own Harnesses? (2026-12-24)

- arXiv: 2612.41450 — https://arxiv.org/abs/2612.41450
- Hugging Face Papers: https://huggingface.co/papers/2612.41450 (업보트 180, 2026-12-27 기준)
- Papers with Code: https://paperswithcode.co/api/v1/papers/trending (trending, paper_age_days 2,
  has_official_implementation: true, code_repository_count: 1)

## 초록 요약 (HF ai_summary 등 기반)

재귀적 자기개선(RSI)은 "AI 시스템이 스스로를 개선하고, 개선된 버전이 같은 과정을 반복한다"는
루프에 기반한다. 에이전트 하네스(컨텍스트·도구·피드백 활용 방식)가 모델 사용 방식을 점점
더 많이 좌우하면서, 하네스를 진화시키는 것이 이 루프를 단기간에 실현할 그럴듯한 방법으로
떠올랐다. RSIBench는 "오늘의 에이전트가 자기 하네스를 스스로 개선할 수 있는가, 그 개선이
처음 보는 과제에 일반화되는가, 어떤 하네스 변경이 도움이 되는가"를 검증하는 벤치마크다.

- 설계: 모델 가중치는 고정, 에이전트가 과거 작업 궤적을 바탕으로 오픈소스 "Pi" 하네스를
  직접 수정. 학습용 과제에서 성능이 오르면 해당 수정을 채택해 다음 라운드로 진행.
- 평가: 최종 하네스를 **홀드아웃(학습에 쓰지 않은) 과제**로 평가해 과적합 개선을 걸러냄.
- 범위: 7개 모델 × 터미널/환경학습/SW엔지니어링/과학 4개 영역 × 100개 과제.
- 지표: RSI lift = 최종 하네스의 홀드아웃 점수 − 초기 하네스의 홀드아웃 점수.
- 결과: **Claude Opus 5 RSI lift +8.33%p**(전 영역에서 개선) vs **GPT-5.5 +0.55%p**(전체
  개선폭 작고 불균일 — 과학 영역 학습과제에서는 개선했으나 해당 영역 홀드아웃 과제에서는
  오히려 8.33%p 손실, 영역 간 전이 양상도 모델마다 상이).

## 처리
→ [[wiki/concepts/loop-engineering]]에 "실증 벤치마크" 절로 반영 (2026-12-27 스캔).
별도 use-case 페이지는 만들지 않음 — 단일 기업의 업무자동화 사례가 아니라 벤치마크
연구 논문이라 개념 페이지에 흡수하는 것이 CLAUDE.md 기준에 맞음.
