# From better models to faster inference with Etched

> 원문: https://openai.com/index/faster-inference-with-etched/ (2026-12-21 WebSearch 정독)
> 2차 보도: https://interestingengineering.com/ai-robotics/openai-models-etched-chips-97-percent-roofline-28-hours

## 핵심 내용

OpenAI와 반도체 스타트업 Etched가 공동으로, OpenAI 모델이 학습 데이터에 전혀
없던 새 칩 아키텍처용 추론 커널을 문서만으로 작성·최적화할 수 있음을 시연했다.

- Etched의 프로그래밍 모델·아키텍처 문서만 입력으로 제공(코드 예제 없음).
- 모델이 Kimi-K3 Gated MLA(Multi-Head Latent Attention) 모델용으로 수치적으로
  정확한 커널을 처음부터 작성.
- 반복 벤치마크·수정을 거쳐 **28시간 만에 roofline(하드웨어 이론 성능 상한)의
  97%**까지 도달.
- 이미 숙련된 커널 엔지니어·자동화 에이전트가 최적화해 둔 기존 구현
  (Kimi-K3-2.8T)에 대해서도 약 30시간 추가 작업으로 prefill 처리량 **+14.2%**.
- 기타 Etched 하드웨어 성능(OpenAI 발표 기준): Kimi KDA decode +21.25%,
  DeepSeek-V3.1 decode 1개 요청 +27%·16개 동시 +49%·256개 동시 +116%.

## 의미

"역사적으로 팀이 몇 주~몇 달 걸리던 일을 몇 시간~며칠 만에" 할 수 있다는 것을
보여준 사례 — 새 칩 아키텍처가 나와도 이를 활용할 소프트웨어(커널) 생태계가
없어 채택이 늦어지는 문제를 AI가 단축할 수 있다는 주장.

## 한계

- 구체적으로 어떤 모델을 썼는지는 공개하지 않음(미확인).
- OpenAI·Etched 공동 발표이며 제3자 독립 검증은 없음 — claimed로 다룰 것.
- 비용·반복 횟수·실패율 등 운영 디테일 비공개.
