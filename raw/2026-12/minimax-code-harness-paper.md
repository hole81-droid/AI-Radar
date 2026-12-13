# MiniMax Code: Harness Engineering for Agent Efficiency (원문 요약 보관)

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
