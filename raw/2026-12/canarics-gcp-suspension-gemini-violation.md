# Google, Gemini 약관위반 의심으로 2인 스타트업 GCP 프로젝트 전체 정지

> 원문: https://canarics.com/blog/google-suspended-our-gcp-project (2026-12-17, 2026-12-19 WebFetch)
> HN: https://news.ycombinator.com/item?id=50938539 (452점)

## 요지

Canarics(라트비아, 2인 스타트업 — 정비소·주차장용 AI 음성 에이전트 제작)의
Google Cloud 프로젝트 전체가 갑자기 정지됐다.

- **의심된 위반**: "AI/ML 서비스 이용 제한" 17조 — AI 서비스로 경쟁 제품을 만들거나
  모델을 리버스엔지니어링하는 것을 금지하는 조항. 창업자는 Google이 자사를 Gemini
  경쟁사로 오판한 것으로 추정.
- **영향**: Cloud Run·Firestore·Firebase Auth·Storage 등 전 서비스가 동시에
  다운 — 고객(정비소·주차장 차단기)의 전화 응대가 끊겼다. 정지는 약 6.5시간
  지속됐고, 몇 달치 통화기록·분석데이터·출시 몇 주 된 "산타콜러" 기능을 분실.
- **해결**: HN에 글을 올린 뒤 2시간 만에 Google 담당자가 연락, 당일 복구.
- **교훈**: Azure를 보조 플랫폼으로 병행 운영했던 덕에 완전 정지는 면함 — 단일
  클라우드 의존의 위험을 보여주는 사례.
