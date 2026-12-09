# Armil: Verifiable Recursive Self-Improvement of AI Infrastructure (논문, 2026-12-08경)

## 출처
- arXiv: https://arxiv.org/abs/2612.11567
- Papers with Code trending (paperswithcode.co), 2026-12-10 확인, paper_age_days ≈ 2.9

## 초록 요지

LLM이 자신을 실행하는 커널·런타임을 스스로 최적화할 수 있게 됐지만, 모델이 자기
수정본 위에서 돌면서 그 수정본을 다시 최적화하는 재귀 구조에서는 집계 지표만으로
승격을 결정하면 조용한 수치 오류가 베이스라인에 섞여 이후 세대의 올바른 수정까지
거부하게 되는 위험이 있다. Armil은 "검증 가능한 재귀적 자가개선(VRSI)" 시스템 —
자가 호스팅 옵티마이저가 자기 실행 스택을 개선하고, 독립 연산자 검증(Aritheia)과
자동 승격 컨트롤러(Armil)의 통과 후에만 다음 세대로 진행.

## 핵심 수치 (실측, 논문 자체 실험)
- 서빙: DeepSeek V4.1 Flash, 8-GPU 스택, 11세대 승격, 100만 토큰 컨텍스트 유지,
  처리량 10.17배↑(동시성128, 분당정답 75.40→766.51), 재생시간 88.5%↓(493.3s→56.7s)
- 학습: Claude Fable 5.1, TPU 워크로드 4종 중 2종 1.61~1.64배 가속, 그래디언트·
  검증손실 검사 통과
- VRSI-Bench: 결함 심은 후보 4개 — 재생/출력허용오차는 통과하나 Aritheia는 거부.
  정상 후보(fusion)는 양쪽 통과.
- 대조실험(집계지표만 사용): 결함있는 역전파 커널이 3세대 걸쳐 승격, 이후 올바른
  수정을 0.96배속이라는 이유로 거부, 최종 검증손실 9.1~9.5% 악화.

## 처리
- use-case 페이지로 신규 작성: [[armil-verifiable-recursive-self-improvement]]
  (tools: claude, mechanism: cli-pipeline, domain: dev-automation, evidence: measured)
- case-catalog.md 개발자동화 섹션에 추가
- index.md 적용 사례 섹션 2026-12-10 신규 항목에 추가
