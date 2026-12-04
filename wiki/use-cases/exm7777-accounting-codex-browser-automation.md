---
type: use-case
date: 2026-12-04
tools: [codex]
mechanism: [cli-pipeline, browser-agent]
domain: finance
task: 월말 회계 — 영수증 다운로드·송장 대조
outcome: 처리 시간 3시간 이상 → 1시간 이내 (약 3배)
model: GPT-6.1 Sol Medium Ultrafast
cost: 미확인
permissions: 미확인
maturity: prototype
evidence: claimed
importance: low
uses: [course]
source: https://www.promppy.com/item/2810192
---

> **공식**: Codex+agent-desktop+browser-use로 cli-pipeline·browser-agent 조합을 활용해 월말 영수증 다운로드·송장 대조를 수행 → 처리 시간 3시간↑ → 1시간 이내

## 무엇을 자동화했나

개인 사용자(X 계정 @EXM7777)가 매달 반복하는 "영수증 다운로드 후 송장과 대조"하는 월말
회계 업무를 자동화했다.

## 어떻게 구성했나 (아키텍처)

Codex(핵심 자동화 엔진)에 agent-desktop(로컬 환경 제어)과 browser-use(웹 브라우저
자동화)를 결합한 3종 도구 조합. 구체적인 스킬 구성·서브에이전트 분업·단계별 워크플로우는
원문(2차 출처, X 게시물 요약)에 나오지 않는다.

## 벤치마크 데이터

| 항목 | 내용 |
|---|---|
| 모델 | GPT-6.1 Sol Medium Ultrafast |
| 비용 | 미확인 |
| 권한 설계 | 미확인 |
| 성숙도 | prototype (개인 1인 사용) |

## 성과와 수치

- 처리 시간 3시간 이상 → 1시간 이내 (약 3배 단축) — **본인 주장(claimed), 2차 요약
  출처(promppy.com이 X 게시물을 재정리), 원문 직접 대조는 못 함**

## 재현 가이드

- 난이도: 하 (추정) — 기성 도구 3종 조합, 코드 작성 불필요해 보임
- 준비물: Codex, agent-desktop, browser-use
- 핵심 단계: ① Codex를 오케스트레이터로 설정 ② agent-desktop으로 로컬 파일·환경 제어
  ③ browser-use로 영수증 발급 사이트 탐색·다운로드 ④ 송장과 대조

## 강의·AX 활용 포인트

- **강의**: "코딩 없이 기성 에이전트 도구 3종을 조합"하는 가장 낮은 진입장벽의 자동화
  예시로 쓰기 좋다 — 단 수치 검증이 안 됐다는 점을 함께 짚을 것.
- 반복 월말 정산류 업무가 개인 수준에서도 에이전트 조합으로 자동화되고 있다는 신호.

## 출처

- [Promppy — Codex(코덱스)와 에이전트를 활용한 회계 업무 자동화 사례](https://www.promppy.com/item/2810192) (2차 출처, 원문 X 게시물 미대조)
