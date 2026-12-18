---
type: update
date: 2026-12-18
tools: [chatgpt]
importance: medium
uses: [course, ax]
source: https://openai.com/index/introducing-gpt-live-1-2/
---

# OpenAI, 음성 모델 "GPT-Live-1.2"에 풀듀플렉스 비디오 추가

## 무엇이 있었나

OpenAI가 음성 모델 GPT-Live를 1.2로 업데이트하며 **풀듀플렉스 비디오**를 네이티브
지원했다(HN, 2026-12-18). 기존에 오디오에서만 되던 "동시에 듣고·말하기" 아키텍처를
비디오까지 확장해, 모델이 음성·영상 프레임을 연속 처리하며 언제 말할지·복잡한
작업을 언제 프론티어 모델에 위임할지 스스로 판단한다.

- **용례**: 가전제품 수리·타이어 교체 같은 단계별 시각 안내, 메뉴·표지판·박물관
  안내판 실시간 번역, 요가 자세 교정 같은 즉각 피드백, 화면 공유로 앱·설정 안내,
  시각장애인 독립 이동 보조.
- **제공 범위**: ChatGPT Plus·Pro·Business·Enterprise 기본값, Free·Go는 경량판
  "GPT-Live-1.2 Quip". iOS·Android에서 실시간 영상·화면공유 지원. API로도 비디오
  포함 접근 가능하며 별도 가격 변동 언급은 없음(기존 구독 등급 포함).
- 이전 버전 대비 추론 개선, 더 자연스러운 대화, 언어 간 억양 일관성, 소음 환경
  화자 구분 개선도 함께 발표됐지만 비디오 지원이 핵심 변화다.

## 왜 중요한가

음성 비서가 "보기"까지 상시 결합하는 쪽으로 가는 흐름의 연장선이다 — Google
Gemini Live/Live Duplex([[2026-12-16-google-gemini-live-duplex]])와 같은 방향의 경쟁.
화면공유·실시간 번역·시각 안내처럼 **그 자리에서 즉시 피드백이 필요한 업무**에서
텍스트 기반 어시스턴트보다 활용 폭이 넓어진다.

## 활용 포인트

- 강의: 음성+비전 멀티모달 에이전트의 실사용 예시(여행 중 실시간 번역, 기기 수리
  안내)로 쓸 수 있다.
- AX: 고객지원·현장 업무(수리·점검) 가이드에 적용 가능성 — 다만 벤더 발표 단계라
  기업 도입 사례·비용 데이터는 아직 없다.

## 출처

- [OpenAI — Introducing GPT-Live-1.2](https://openai.com/index/introducing-gpt-live-1-2/)
- [HN](https://news.ycombinator.com/item?id=50953877)
- raw: [[raw/2026-12/openai-gpt-live-1-2-fullduplex-video]]
