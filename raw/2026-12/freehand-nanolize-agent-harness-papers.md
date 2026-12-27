# Freehand·Nanolize — Papers with Code 트렌딩 (2026-12-28 수집)

## Freehand: The Bitter Lesson Comes to Agent Harnesses

- arXiv: https://arxiv.org/abs/2612.02442 (2612.02442)
- 저자: Microsoft Research (Ze-Zi Zeng, Yu-Ke Zhao, Mu-Zhao Tian, Yifan Yang, Qi Dai 외)
- 코드: https://github.com/microsoft/FreeHand (공식 구현 공개)
- 요지: 행동 규칙·런타임 리마인더·사전 지정 도구 목록·임계값 기반 자동 압축 같은 정교한
  하네스 설계를 걷어내고, ~200단어 설명 + bash 도구 하나 + 모델 자체 컨텍스트 관리 +
  비용/시간 계측기만 남긴 "Freehand" 하네스를 제시.
- 결과: 5개 도메인·3개 프런티어 모델 패밀리에서 OpenCode·Pi·DeepSeek Harness·
  bash-only 하네스(워크플로우·타임아웃은 고정)를 모두 "더 낫고, 더 싸고, 더 빠르게" 능가.
  단, 하위 티어 모델에서는 반대로 각 제작사의 1st-party 하네스가 더 나음.

## Nanolize Code with Agents

- arXiv: https://arxiv.org/abs/2612.10354 (2612.10354)
- 저자: NVIDIA
- 프로젝트 페이지: https://nvlabs.github.io/nanolize/
- 요지: 레거시 코드의 비대함(bloat)이 에이전트의 인지 부하·토큰 비용을 직접 높인다는
  문제의식. 동작을 고정 테스트(behavior check)로 먼저 못박은 뒤, 동작 보존을 유지하며
  코드를 압축 재작성.
- 결과: Detectron2 등 오픈소스 저장소 9개에서 코드 크기 평균 45.3% 감소(behavior check
  715개 전부 통과). C/C++/Rust/Go 포함 14개 저장소에서는 58.8% 감소(603개 체크 통과).
  재작성된 Detectron2에서 에이전트 토큰 사용량 — 예측 작업 36.5% 감소, 엔드투엔드 실행
  35.1% 감소.

## 출처

- https://paperswithcode.co/api/v1/papers/trending (2026-12-28 조회, limit=30)
- https://arxiv.org/abs/2612.02442
- https://arxiv.org/abs/2612.10354
