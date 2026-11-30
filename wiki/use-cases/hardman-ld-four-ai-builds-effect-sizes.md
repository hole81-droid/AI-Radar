---
type: use-case
date: 2026-11-19
tools: [claude, chatgpt, gemini]
mechanism: [vibe-coding]
domain: education
task: 안전·절차 교육 문서 한 편을 학습효과 연구 근거가 있는 인터랙티브 학습 4종(시뮬레이션·설명하기·대조 사례·점진 소거 예시)으로 AI가 빌드
outcome: 효과크기 g 0.48~0.85의 교수설계 4종을 선택하는 기준과 모델별 적합성 제시(자체 학습성과 수치는 미확인)
model: Claude Opus 5.5(high effort), ChatGPT GPT-6.2 Astra, Gemini 4 Argon 비교
cost: 미확인
permissions: 미확인
maturity: prototype
evidence: anecdotal
importance: medium
uses: [course]
programs: [AI Camp]
source: https://drphilippahardman.substack.com/p/the-4-highest-impact-things-l-and
---

> **공식**: Claude·ChatGPT·Gemini로 코드 기반 학습 인터랙션 빌드를 활용해 사내 안전·절차 문서를 학습 콘텐츠로 변환 → 효과크기가 보고된 4개 설계 유형과 모델별 강약 확인(실제 학습 성과는 미측정)

## 무엇을 자동화했나

L&D(기업 교육) 담당자가 가진 규정·매뉴얼 문서 한 편을 입력으로, 학습효과 근거가 있는 **4가지 학습 형식**을 AI로 만든다. 저자 Philippa Hardman은 세 모델에 같은 문서로 8개 빌드를 시켜 비교했다(11-19 발행).

## 어떻게 구성했나 (아키텍처)

| 형식 | 보고된 효과크기(저자 인용) | 시험 문서 | 구현 요점 |
|---|---|---|---|
| 시뮬레이션 | g=0.85 (Chernikova 2020) | Ladder Association LA455 | 초보자엔 워크드 예시, 숙련자엔 성찰 단계 |
| AI 피드백이 붙는 설명하기 | g=0.55 (Bisra 2018) | Oregon OSHA 잠금·표지 가이드 | 학습자의 설명을 원문 근거와 대조. Claude는 Claude를 호출하는 아티팩트, ChatGPT는 Chrome 내장 모델 |
| 대조 사례 | d=0.50 (Alfieri 2013) | — | 거의 같은 두 설정에서 위험한 쪽과 차이 지목 |
| 점진 소거 워크드 예시 | g=0.48 (Barbieri 2023) | HSE 수작업 취급 차트 INDG383 | 6개 사례, 매번 한 단계씩 제거. 원문 표현 아닌 새 시나리오로 |

방법: 목표 정의 → 목표에 맞는 연구 확인 → 사실을 먼저 브리핑 → **정답 누출(answer leak)** 점검.

## 벤치마크 데이터

| 항목 | 값 |
|---|---|
| 모델 | Opus 5.5(high effort)·GPT-6.2 Astra·Gemini 4 Argon |
| 비용 | 미확인 |
| 권한 설계 | 미확인 |
| 성숙도 | prototype (저자 시험 빌드) |
| 모델 평가 | 시뮬레이션은 Opus 5.5 또는 Astra, 대조 사례는 Astra. Gemini는 페이지 자체로 정답을 누설했고 ChatGPT가 브리프에 가장 충실 |

## 성과와 수치

효과크기는 **원 연구의 메타분석 수치를 저자가 인용한 것**이며 이 빌드의 학습성과가 아니다(주장·일화). 이 글에서 AI 빌드로 실제 학습자를 측정한 결과는 확인하지 못했다.

## 재현 가이드

난이도: 중. 준비물: 사내 규정·매뉴얼 1편, 코드 실행이 되는 Claude/ChatGPT 환경. ① 학습 목표 한 줄 정의 ② 목표에 맞는 형식 선택 ③ 문서의 사실을 먼저 브리핑 ④ 빌드 후 정답이 화면에 드러나는지 점검 ⑤ 원문 문구 대신 새 시나리오로 사례 작성.

## 강의·AX 활용 포인트

- 교육담당자 과정에서 "AI로 콘텐츠를 만든다"가 아니라 "**근거 있는 형식을 고르고 AI에 구현시킨다**"로 틀을 잡는 사례. [[ai-upskilling-pedagogy-trends]]와 연결.
- 모델별 강약은 단일 저자 시험이므로 실습에서 직접 재현해 확인하도록 설계.

## 출처

- [The 4 highest-impact things L&D can build with AI right now](https://drphilippahardman.substack.com/p/the-4-highest-impact-things-l-and) ([[raw/2026-12/hardman-ld-four-ai-builds]])
