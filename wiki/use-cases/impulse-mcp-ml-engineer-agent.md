---
type: use-case
date: 2026-12-17
tools: [claude-code, codex]
mechanism: [mcp]
domain: dev-automation
task: 예측 모델 데이터 준비·학습·배포 ML 파이프라인 전체 자동화
outcome: OpenAI MLE-bench Lite 메달률 86.36%·High 66.67%로 1위(각 2위 대비 +6~20%p)
model: 미확인
cost: 미확인
permissions: OAuth 인증 원격 MCP 서버, 배포 승인 범위 미확인
maturity: production
evidence: claimed
importance: medium
uses: [course, ax]
source: https://www.impulselabs.ai/
---

> **공식**: Claude Code·Codex로 MCP(원격 서버 연결)를 활용해 ML 예측 모델 파이프라인
> 전체를 수행 → OpenAI MLE-bench Lite/High 양쪽에서 메달률 1위

## 무엇을 자동화했나

사용자가 "이 데이터로 이런 걸 예측해줘"라고 자연어로 과제를 설명하면, Impulse가
Claude Code·Codex 등 MCP 호환 에이전트를 통해 데이터 준비 → 모델 학습·평가 →
배포까지 ML 엔지니어링 전 과정을 대신한다. ML 전문지식 없이도 예측 모델을 만들어
쓸 수 있게 하는 것이 목표다.

## 어떻게 구성했나 (아키텍처)

원격 MCP 서버(`https://api.impulselabs.ai/api-mcp-http`, OAuth 인증)로 제공되며,
에이전트에서 `/impulse:connect`·`/impulse:analyze`·`/impulse:deploy` 같은 슬래시
명령으로 호출한다. 내부 파이프라인은 3단계:

1. **데이터 준비** — 정제·포맷팅·중복 제거
2. **모델 학습** — 여러 알고리즘을 동시에 학습시켜 홀드아웃 테스트 데이터로 평가
3. **배포** — 최고 성능 모델을 라이브 API 엔드포인트로 배포

## 벤치마크 데이터

| 항목 | 내용 |
|---|---|
| 모델 | 미확인 (내부적으로 어떤 알고리즘·LLM을 쓰는지 공개 안 함) |
| 비용 | 미확인 |
| 권한 설계 | OAuth 기반 원격 MCP 연결. 배포(라이브 API 엔드포인트 생성)에 대한 승인 절차는 공개 자료에서 확인 안 됨 |
| 성숙도 | production (NBA·NHL·월드컵 예측 공개 모델 운영 중) |

## 성과와 수치

- OpenAI MLE-bench(75개 실제 Kaggle 대회 기반, 2026-04-24 제출 마감)에서:
  - **Lite**: 메달률 86.36% — 1위(2위 80.30%)
  - **High**: 메달률 66.67% — 1위(2위 46.67%)
- 출처: 벤더 자체 공개 자료([claimed]). 제출 상세는 `github.com/impulse-ai/mlebench-medals`에
  있다고 안내하나, 알고리즘 선택·하이퍼파라미터 튜닝 등 구체적 방법론은 이 마케팅
  페이지에서 확인되지 않는다.

## 재현 가이드

**난이도: 중** (MCP 서버 연결 자체는 쉽지만, 벤치마크 재현에는 제출 저장소 확인 필요)

1. Claude Code·Codex 등 MCP 호환 에이전트 환경 준비
2. Impulse 원격 MCP 서버(`api.impulselabs.ai/api-mcp-http`)에 OAuth로 연결
3. `/impulse:connect`로 데이터 소스 연결 → `/impulse:analyze`로 예측 과제 정의
4. 학습된 모델 중 최고 성능 모델을 `/impulse:deploy`로 라이브 API화
5. (검증하려면) `github.com/impulse-ai/mlebench-medals` 저장소에서 제출 상세 확인

## 강의·AX 활용 포인트

- 강의: "MCP로 전문 영역(ML 엔지니어링)을 에이전트에 위임하기"의 구체 사례 — 범용
  코딩 에이전트가 MCP를 통해 특화 워크플로우를 어떻게 흡수하는지 보여준다.
- AX: 데이터팀 없이도 예측 모델을 만들려는 중소 조직에 참고가 되는 패턴이나,
  모델·비용·배포 권한이 공개되지 않은 벤더 주장이므로 도입 전 자체 검증이 필요하다.

## 출처

- [Impulse Labs](https://www.impulselabs.ai/)
- [HN — Show HN: We built an ML engineer agent that topped OpenAI's MLE-bench](https://news.ycombinator.com/item?id=50936869)
- raw: [[raw/2026-12/impulse-mcp-ml-engineer-agent]]
