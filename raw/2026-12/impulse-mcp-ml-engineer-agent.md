# Impulse: MCP로 연결하는 ML 엔지니어 에이전트

> 원문: https://www.impulselabs.ai/ (2026-12-19 WebFetch)
> HN: https://news.ycombinator.com/item?id=50936869 "Show HN: We built an ML engineer agent that topped OpenAI's MLE-bench" (2026-12-17)

## What It Is

자연어로 예측 과제를 설명하면 Claude Code·Codex 등 MCP 호환 에이전트를 통해
데이터 정제 → 다중 알고리즘 학습·평가 → 최고 성능 모델을 라이브 API로 배포까지
자동화하는 ML 엔지니어 에이전트. 원격 MCP 서버(`https://api.impulselabs.ai/api-mcp-http`,
OAuth 인증)로 제공되며 `/impulse:connect`·`/impulse:analyze`·`/impulse:deploy` 등의
명령으로 에이전트에 통합된다.

## 3단계 파이프라인

1. 데이터 준비 — 정제·포맷팅·중복 제거
2. 모델 학습 — 여러 알고리즘 동시 학습 후 홀드아웃 테스트로 평가
3. 배포 — 최고 성능 모델을 라이브 API 엔드포인트로 배포

## 벤치마크 (OpenAI MLE-bench, 2026-04-24 제출 마감 — 75개 실제 Kaggle 대회 기반)

- MLE-bench Lite: 메달률 86.36% (1위, 2위 80.30%)
- MLE-bench High: 메달률 66.67% (1위, 2위 46.67%)

## 재현성

NBA·NHL·월드컵 예측 공개 모델 제공. 제출 상세는 GitHub
`github.com/impulse-ai/mlebench-medals`에 있으나, 알고리즘 선택·하이퍼파라미터
튜닝 등 구체적 방법론은 마케팅 페이지에 공개되지 않음(벤더 주장, 정량 재현 세부는
미확인).
