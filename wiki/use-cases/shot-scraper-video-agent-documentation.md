---
type: use-case
date: 2026-12-13
tools: []
mechanism: [cli-pipeline]
domain: dev-automation
task: AI 에이전트가 웹사이트 상호작용 과정을 스스로 녹화해 작업 결과를 영상으로 문서화
outcome: 미확인 (기능 공개 직후, 실사용 수치 없음)
model: 미확인
cost: 미확인
permissions: 미확인
maturity: prototype
evidence: anecdotal
importance: low
uses: [course]
source: https://simonwillison.net/2026/Dec/13/shot-scraper-video/
---

> **공식**: 범용 도구로 에이전트 친화적 CLI(cli-pipeline)를 활용해 웹 작업 영상 문서화를
> 수행 → 에이전트가 수작업 녹화 없이 자기 작업 과정을 영상으로 남길 수 있게 됨(결과
> 수치는 미확인)

## 무엇을 자동화했나

Simon Willison(Datasette 개발자, 이 위키의 구루 1차 채널 중 하나)이 자신의 CLI 도구
`shot-scraper`에 `shot-scraper video` 기능을 추가했다. 목적은 **AI 에이전트가 웹사이트와
상호작용하는 과정을 스스로 녹화**해, 사람이 수작업으로 화면 녹화를 하지 않아도 에이전트의
작업 결과를 영상으로 문서화할 수 있게 하는 것이다.

## 어떻게 구성했나 (아키텍처)

- 웹사이트에 대한 일련의 행동(클릭, 입력, 스크롤 등)을 **YAML 형식**으로 기술한다.
- Simon은 이 포맷을 설계할 때 `shot-scraper video --help` 출력을 에이전트에게 보여주고
  "에이전트가 쓰기 쉬운 문법인지" 직접 검증하는 방식으로 만들었다 — 사람이 아니라
  에이전트가 작성하기 쉬운 것을 설계 목표로 삼은 점이 특징.
- 명령줄 도구가 YAML에 적힌 행동 시퀀스를 그대로 실행하면서 전체 과정을 영상으로 기록한다.
- Datasette 프로젝트의 2026년 "어드벤트 캘린더"(12월 매일 기능 공개) 시리즈 중 하루치로
  공개됐다.

## 벤치마크 데이터

| 항목 | 값 |
|---|---|
| 모델 | 미확인 |
| 비용 | 미확인 |
| 권한 | 미확인 |
| 성숙도 | prototype (막 공개된 기능, 실사용 사례 아직 없음) |

## 성과와 수치

- **anecdotal**: 공개 직후 게시물로, 실사용 수치·도입 사례는 아직 없음. "에이전트가
  쓰기 쉬운 문법"이라는 설계 의도만 확인됨.

## 재현 가이드

**난이도: 하** (CLI 도구 설치 후 YAML로 행동을 기술하면 됨)

1. `shot-scraper` CLI를 설치한다.
2. 녹화하고 싶은 웹 작업을 YAML로 단계별로 기술한다(클릭·입력·스크롤 등).
3. `shot-scraper video` 명령으로 실행하면 전 과정이 영상으로 저장된다.
4. 에이전트에게 맡길 경우, 사람이 먼저 `--help` 출력을 보여주고 문법이 이해하기
   쉬운지 확인하는 과정을 거치면 좋다(Simon의 설계 방식).

## 강의·AX 활용 포인트

- **강의**: "AI 에이전트가 자기 작업을 어떻게 증빙·문서화하는가"라는 각도의 소재 —
  에이전트 산출물의 신뢰성·검증 가능성을 높이는 작은 설계 패턴 예시로 쓸 수 있다.
- **AX**: 당장 도입 효과를 수치로 보여줄 단계는 아니다. "도구를 에이전트가 쓰기 쉽게
  설계한다"는 사고방식 자체(사람 UX가 아니라 에이전트 UX를 설계)가 사내 도구를 에이전트
  연동용으로 재설계할 때 참고할 접근법.

## 출처

- [Simon Willison — shot-scraper video, to help agents make videos of their work (Datasette Advent Day 13)](https://simonwillison.net/2026/Dec/13/shot-scraper-video/)
