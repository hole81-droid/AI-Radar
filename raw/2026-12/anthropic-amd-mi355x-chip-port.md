# Anthropic: Claude Mythos ported Claude to AMD MI355X in ~3 days (2026-12-30 disclosure)

- Anthropic이 2026-12-30 공개: 자사 에이전트 시스템 Claude Mythos가 Claude를 AMD
  MI355X GPU로 이식하는 작업을 약 3일 만에 완료.
- 실험 자체는 2026년 7월 진행 — 엔지니어가 Mythos를 MI355X 하드웨어에 연결하고
  "시작하라"고 지시, 소프트웨어 이식·성능 튜닝 대부분을 최소한의 사람 개입으로 수행.
- Anthropic 설명: 이런 작업은 과거 엔지니어 팀이 최대 12개월을 들이던 작업.
- **중요한 제한**: 이 실험은 AI 워크로드 전체가 아니라 프롬프트 처리(prefill) 단계
  하나에 한정됨. 전체 인프라를 동등 성능·안정성·비용으로 AMD로 옮길 수 있다는 것을
  보여준 것은 아님.
- 업계 반응: Nvidia의 CUDA 생태계 독점("CUDA moat")에 대한 논의 재점화, Nvidia 주가
  영향 관련 투자 분석 기사 다수.

## 출처
- https://www.tokenpost.com/news/technology/54508
- https://cryptobriefing.com/claude-mythos-amd-mi355x-three-days/
- https://fool.com/investing/2026/12/28/did-anthropic-just-say-checkmate-to-nvidia
- https://superpowerdaily.com/posts/anthropic-says-ai-cut-an-amd-chip-port-from-months-to-three-days
