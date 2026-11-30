---
type: update
date: 2026-11-30
tools: [claude]
importance: medium
uses: [ax]
source: https://claude.com/resources/articles/claude-mythos-5-2-in-aws-govcloud
---

# Claude Mythos 5.2, AWS GovCloud(US)에 상륙 — 미 공공부문 사이버 방어팀 대상

## 무엇이 바뀌었나

Anthropic은 2026-11-30 검증된 미국 공공부문 보안팀이 Amazon Bedrock의 AWS GovCloud(US)에서 **Claude Mythos 5.2·Opus 5.5·Sonnet 5.5**를 사이버 방어에 쓸 수 있다고 밝혔다. GovCloud에서 Mythos를 제공하는 것은 처음이며, 승인된 고객은 수출통제(ITAR) 대상 워크로드에도 쓸 수 있다.

- 접근 조건: 계정 소유자·관리자가 **Cyber Verification Program**에 신청한다. Mythos 5.2는 검증 기관 중 추가 요건을 충족한 곳에만 열리며 모두 통과하지는 않는다. 검증을 받으면 이미 GovCloud에서 일반 제공 중인 Opus 5.5·Sonnet 5.5의 사이버 안전장치도 완화된다.
- 성과 수치(Anthropic 보고, 주장): 선행 제한 프로그램 참여 기관이 4~7월 사이 **검증된 SW 취약점 최소 129,000건**을 찾았다. Booz Allen은 분석가 1명이 12일 동안 138개 저장소·8개 프로덕션 시스템을 검토했다고 밝혔고, 통상이면 더 큰 팀이 수개월 걸릴 일이라고 추정했다.
- 병목은 발견이 아니라 사람이다: 취약점 검증과 수정 승인이 이제 주된 병목이라, 기관은 발견 속도에 맞춰 인력을 계획해야 한다고 Anthropic이 직접 적었다.

## 왜 중요한가

규제·보안 요건이 가장 까다로운 정부 클라우드로 최상위 모델이 들어갔다는 것은, 금융·방산·공공 고객이 "클라우드 안에서 쓸 수 있느냐"는 도입 장벽이 한 단계 낮아졌다는 신호다. 동시에 "AI가 찾고 사람이 승인한다"는 구조에서 승인 인력이 병목이 된다는 점은 기업의 AX 인력 계획(검증·리뷰 역량 육성)에 그대로 옮겨 볼 만하다. 관련: [[mozilla-claude-mythos-firefox-vulnerability-detection]].

## 활용 포인트

- AX 근거: 고규제 산업의 모델 도입 경로(전용 클라우드 + 사전 검증 프로그램) 사례. 수치는 모두 벤더·파트너 보고이므로 "주장"으로 인용.
- 교육: 에이전트 산출물의 **검증·승인 역량**을 별도 교육 주제로 다룰 근거.

## 출처

- [Claude Mythos 5.2 in AWS GovCloud](https://claude.com/resources/articles/claude-mythos-5-2-in-aws-govcloud) ([[raw/2026-12/anthropic-mythos-5-2-govcloud]]) — HN 135점
