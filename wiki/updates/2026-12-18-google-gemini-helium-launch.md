---
type: update
date: 2026-12-18
tools: [gemini]
importance: medium
uses: [course, ax]
source: https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/
---

# Google, 효율형 모델 "Gemini Helium" 출시 — 신설 Gemini Agent의 기본 모델

## 무엇이 있었나

Google이 2026-12-18 Gemini Helium을 출시했다(HN 504점). 프론티어 모델이 아니라
**대용량 작업의 속도·비용 효율**에 최적화된 모델로, 더 큰 모델 Gemini Hydrogen 대비
"출력 토큰 40% 이상 절감"하면서 비교 가능한 지능 수준을 유지한다고 주장한다.
신설된 "Gemini Agent"의 기본 모델로 쓰인다 — 가벼운 모델과 무거운 모델 사이
효율 구간을 메우는 포지션이다.

- **벤치마크(벤더 발표치)**: Zapier AutomationBench v1.5(업무 자동화) 52.0%,
  Artificial Analysis Intelligence Index(확장 사고 모드) 55점, 고사고 모드 코딩
  작업 최대 2배 빠름, 라이브 코딩 비용 20~30% 절감, 코딩 작업 개발자 취소율 40% 감소.
- **가격·제공**: 입력 $1.50/백만 토큰·출력 $7.50/백만 토큰, 컨텍스트 100만 토큰.
  Gemini API·AI Studio·Gemini 앱 전체 사용자·Search AI Mode·Workspace·엔터프라이즈
  제품에 동시 적용.

## 왜 중요한가

Google이 같은 주 사이버보안 특화 Gemini Titanium([[2026-12-16-google-gemini-titanium-launch]]),
결정모델 Gemini Decision 2([[2026-12-15-google-gemini-decision-2-launch]]), 음성 모델
Gemini Live/Live Duplex([[2026-12-16-google-gemini-live-duplex]])에 이어 또 다른
세분화 모델을 냈다 — "하나의 프론티어 모델"이 아니라 **용도별 전문 모델 포트폴리오**
전략이 뚜렷해지고 있다. Helium은 그중 "비용 민감한 대량 업무"를 겨냥한 축이다.

## 활용 포인트

- AX: 코딩·문서분석처럼 물량이 많은 업무에서 "프론티어 모델 대비 저렴한 모델로도
  충분한가"를 판단할 때 참고할 벤치마크(Zapier AutomationBench 52.0%, 코딩 취소율
  40%↓ 등). 전부 벤더 자체 발표치임을 유의.
- 강의: 모델 선택 기준(품질 vs 비용 vs 속도)을 설명할 때 같은 패밀리 안에서의
  세분화 사례로 쓸 수 있다.

## 출처

- [Google Blog — Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)
- [HN(504점)](https://news.ycombinator.com/item?id=50953587)
- raw: [[raw/2026-12/google-gemini-helium-launch]]
