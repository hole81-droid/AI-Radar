# Evolving Agent Interfaces (Agent S4) — arXiv 2610.28601

- 원문: https://arxiv.org/abs/2610.28601
- 코드: https://github.com/simular-ai/agent-s (has_official_implementation=true, Papers with Code 집계)
- Papers with Code trending(2026-12-16 실측): paper_age_days ≈ 4.9, tasks: agents

## 요약

컴퓨터 사용(computer-use) 에이전트는 사람이 미리 설계한 고정 인터페이스(예: 스프레드시트를
셀 단위로 타이핑)에 묶여 있어, 더 나은 조작 방법이 있어도 쓰지 못하고 새 앱·모델이 나올 때마다
인터페이스를 다시 손으로 설계해야 하는 병목이 있다.

Agent S4는 "인터페이스 설계 자체를 에이전트의 역량으로" 바꾼다. 메타에이전트가 과거 작업
궤적(trajectory)을 분석해 사용법 지식이 담긴 "인터페이스 저장소"를 구성하고, 모집단 기반
진화(population-based evolution)로 미검증 과제에서의 성능을 기준 삼아 저장소를 선별 —
특정 과제에만 맞는 변경이 아니라 일반화되는 개선만 채택한다.

## 핵심 수치

- Qwen 3.8-27B + 진화된 인터페이스: OSWorld V2 성공률 25.9% — 고정 인터페이스 대비 4.7배,
  Claude Opus(20.6%)·GPT-5.5(13.0%)를 더 낮은 비용으로 능가.
- ScienceBoard: 58.6% 성공 vs 41.4%(기준).
- 같은 저장소를 GPT-5.6 Luna에 적용해도 held-out 과제에서 2.2점 개선(모델 간 이식 가능).

## 저자

Saaket Agashe, Yuzhe Yang, Gonzalo Gonzalez-Pumariega, Bhuvan Koduru, Chih-Lun Lee,
Jiachen Yang, Ang Li, Xin Eric Wang.
