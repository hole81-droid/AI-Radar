# The Bitter Lesson for Agent Memory

- 원문: https://hatchery.build/blog/the-bitter-lesson-for-agent-memory
- HN 토론: 691점 (objectID 50779419, 생성 2026-12-06T02:23:58Z)

## 핵심 내용 (WebFetch 요약, 2026-12-08 수집)

- **핵심 주장**: Richard Sutton의 "bitter lesson"(지식 주입보다 일반적 방법이 결국
  이긴다)을 에이전트 메모리 설계에 적용. 특수 메모리 아키텍처(요약·압축·벡터DB) 대신
  **원본 이벤트 로그를 SQL+전문검색(FTS5)으로 그대로 조회하게 하는 쪽이 비용·정확도
  모두에서 더 우수하다**.
- **핵심 인용**: "Letting an agent run SQL queries and FTS5 search over raw event logs
  sets the Pareto frontier on cost and accuracy, beating or matching both bare
  in-context learning and specialised memory systems."
- **벤치마크**:
  - DolphinBench: 85.7% 정확도·$4.73 (vs 전용 메모리 시스템 Mem0 70.7%·$96.21)
  - LongMemEval V1: 94.6%(Small)·92.2%(Medium)
  - BEAM: 10만~1000만 토큰 컨텍스트 전체에서 선두
  - Continual Learning Bench: 원본 로그 방식이 베이스라인 대비 약 2배 성능
- **스케일링 패턴**: 모델이 강할수록(SQL 쿼리 작성 능력이 좋을수록) 효과가 커짐 —
  GPT-6 Luna→GPT-6.1 Sol로 바꾸면 대형 컨텍스트에서 +13.8점. "수면 중 정리"(dreaming,
  sleep-time consolidation) 추가는 프런티어 모델(Opus 5.5)에서는 효과가 거의 없음(-0.011).
- **설계 권고**: 3단 계층 — 캐시된 핫 데이터(즉시 접근)·인덱스 포인터(1단계)·불변
  이벤트 로그(무제한 용량). 생물학적 메모리가 아니라 컴퓨터 메모리 구조를 본뜬 설계.
