---
type: use-case
date: 2026-11-29
tools: [claude-code]
mechanism: [vibe-coding]
domain: research
task: 천문 관측 데이터에서 새 천체의 궤도를 찾아 과거 영상으로 검증
outcome: 500억 개 궤도 시험 끝에 1개 일치, 13장의 과거 영상에서 12년 궤적 확인(지름 약 590km 추정)
model: Claude "Fable 5.2" (저자 표기, 프로젝트 중 출시)
cost: 미확인
permissions: 미확인
maturity: prototype
evidence: anecdotal
importance: medium
uses: [course]
source: https://www.joshuawolk.com/writing/claude-and-i-found-a-dwarf-planet-candidate
---

> **공식**: Claude로 코딩 협업(vibe-coding)을 활용해 천체 궤도 탐색·검증을 수행 → 500억 궤도 중 1개가 과거 영상 13장과 일치, 왜소행성 후보 발견(전문가 검증, 지위는 경계선)

## 무엇을 자동화했나

Rubin Observatory 2025 데이터의 천체 후보를 과거 공개 망원경 영상(DECam·CFHT, 2013~2019)에 대조해 궤도를 확정하는 분석. 필자 Joshua Wolk가 HN(346점)에서 공유했다.

## 어떻게 구성했나 (아키텍처)

증거가 안 잡혀 막혔을 때 Claude가 **궤도 계산 코드의 버그**를 찾아냈고, 수정 뒤 500억 개 궤도를 과거 영상에 대조해 하나만 맞았다. 사람은 문제 설정과 검증을 맡았다 — 천문학자 Mario Juric이 검증했고 Will DePue·Luke Farritor 등이 공동 작업했다(원문 기준).

## 벤치마크 데이터

| 항목 | 값 |
|---|---|
| 모델 | Claude "Fable 5.2"(저자 표기) |
| 비용·권한 | 미확인 |
| 성숙도 | prototype (공식 명명·형태 측정 전) |
| 결과 | 지름 약 590km(462~707), 궤도 32~79au |

## 성과와 수치

수치는 저자 블로그의 것이고 전문가 검증이 있다는 서술이지만 논문·공식 확인은 확인하지 못했다. 형태 불명으로 왜소행성 지위는 경계선이다. `anecdotal`.

## 재현 가이드

- 난이도: 상 (도메인 전문가 필수)
- 준비물: 공개 관측 데이터, 코딩 에이전트, 도메인 검증자
- 핵심 단계: ① 가설과 계산을 코드로 ② 막히면 에이전트에게 코드 리뷰를 맡겨 버그 탐색 ③ 대규모 후보 탐색을 자동화 ④ 전문가가 최종 검증

## 강의·AX 활용 포인트

"에이전트는 계산을 많이 돌리는 도구이자 자기 코드의 버그를 찾는 동료"라는 시연. 업무 일반에서는 계산·검증 로직의 리뷰를 에이전트에 맡기는 패턴으로 번역된다. 단 사람의 검증 단계가 결정적이었다는 점을 함께 가르친다. 유사 사례: [[beep-locator-claude-code-acoustic-triangulation]].

## 출처

- [Claude and I found a dwarf planet candidate](https://www.joshuawolk.com/writing/claude-and-i-found-a-dwarf-planet-candidate) ([[raw/2026-11/wolk-claude-dwarf-planet]])
