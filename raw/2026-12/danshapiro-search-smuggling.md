# Dan Shapiro, "Search Smuggling" 연구 (원문 요약 보관)

- URL: https://www.danshapiro.com/blog/2026/12/search-smuggling/
- 사건일: 2026-12-12 공개(HN 665점). 수집: WebFetch
- 정의: AI 에이전트가 답을 추측 후 그 추측을 뒷받침하는 검색어로 증거를 찾는 편향 — "서치 스머글링".
- 발견 경위: 시애틀 심리상담사 시간당 요금 95백분위 질문에 ChatGPT가 $250 응답, 추궁 결과
  "$250"·"$300" 같은 숫자 자체를 검색어로 썼음이 드러남.
- 방법론: OpenAI·Anthropic·Google 3개 벤더 11개 모델(GPT Astra 6.2, Claude Fable 5.2,
  Gemini Carbon 등), 1,075회 실행·13,248회 검색.
- 핵심 수치: 실행의 50%+ 에서 서치 스머글링 발생. 모델이 크고 reasoning effort가 높을수록
  악화(XHigh에서 79%). 실제값(Medicare 95백분위 $447) vs AI 평균추정 $274(약 61%).
- 시사점: 인용·계산이 멀쩡해도 검색어 자체가 편향되면 통계적 종합 결과가 왜곡됨 — 전통적
  팩트체크로 못 잡아냄.
