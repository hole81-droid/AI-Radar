---
type: update
date: 2026-12-14
tools: [chatgpt]
importance: high
uses: [course, ax]
source: https://venturebeat.com/orchestration/openai-unveils-skydive-a-persistent-audio-visual-agent-that-controls-your-entire-computer-by-voice-in-near-realtime
---

# OpenAI, 음성으로 Mac을 직접 조작하는 "Skydive" 출시 — 기존 컴퓨터 사용 기능보다 최대 26배 빠름

## 무엇이 있었나

OpenAI가 2026-12-14 ChatGPT 데스크톱 앱(macOS)에 **"Skydive"**를 출시했다. 화면을
끊김 없는 실시간 영상으로 계속 받아보면서, 음성 또는 텍스트 지시에 따라 마우스·키보드를
직접 조작하는 상시형 컴퓨터 사용 에이전트다.

- **기술 구조**: GPT-6.1 Terra 기반. 기존 컴퓨터 사용 기능의 "스크린샷 찍고 → 멈추고 →
  다음 행동" 방식 대신, 영상·음성·행동을 **동시에 병렬 스트리밍**으로 처리 — 사용자가
  말을 끝내기 전에 에이전트가 먼저 행동을 시작할 수 있다.
- **속도**: 기본 설정에서 기존 GPT-6.1 Terra 컴퓨터 사용 기능 대비 **17배**, 최고속
  설정에서 **26배** 빠른 반응속도. OSWorld 2.1 벤치마크 기준 작업 완료 시간이 약
  11분→2분(약 5배 단축).
- **기능**: 화면 위에 클릭할 버튼을 직접 원으로 표시하는 등 시각적 안내도 가능. 음성·
  텍스트를 세션 중 자유롭게 전환.
- **안전장치**: 사용자가 마우스를 물리적으로 움직이면 즉시 에이전트 통제권 회수.
  화면의 정지 버튼·단축키·Esc 두 번으로 세션 종료. 메시지 발송·영구 삭제 같은 중대
  행동 전에는 몇 초간 멈춰 확인을 받는다. 실행 전 토큰 단위로 안전성을 점검하는
  실시간 안전 프로브도 적용.
- **개인정보**: 화면 녹화·영상·음성은 저장하지 않는다고 명시. 단 안전 시스템이
  문제를 포착한 경우 텍스트 기록·화면 요약·행동 로그는 30일간 보관.
- **공개 범위**: ChatGPT Pro(EEA·영국·스위스 제외) + Business Premium 전원에 우선
  롤아웃. Windows·Enterprise는 추후 지원 예정. 주간 사용량은 등급별로 차등
  (Pro 100 티어는 주 5시간, Pro 500 기본은 25시간, Pro 500 최고속은 2.7시간).

## 왜 중요한가

"컴퓨터 사용(computer use)" 에이전트는 Anthropic·Google·OpenAI 3사 모두 1년 넘게
내놓아 왔지만 체감 속도가 느려 실사용 장벽이 높다는 평가가 지배적이었다
([[2026-05-16-claude-computer-browser-use-best-practices]] 참조). Skydive는 "스크린샷
루프"라는 근본 구조를 "연속 영상 스트리밍"으로 바꿔 속도 문제를 정면으로 공략했다는
점에서, 단순 기능 추가가 아니라 **컴퓨터 사용 에이전트의 2세대 아키텍처 전환**으로
볼 수 있다. 같은 날 공개된 Google Gemini agent
([[2026-12-14-google-gemini-agent-consumer-launch]])가 "API로 앱·웹을 호출"하는
방식인 것과 달리, Skydive는 **화면을 직접 보고 마우스·키보드로 조작**하는 방식이라 —
API가 없는 구형 소프트웨어·사내 레거시 시스템에도 적용 가능하다는 차별점이 있다.

## 활용 포인트

- **강의**: "에이전트가 느려서 안 쓴다"는 평가가 가장 흔한 컴퓨터 사용 에이전트
  비판이었는데, 이번 사례는 속도 개선이 구체적으로 어떤 아키텍처 변화(순차 처리→병렬
  스트리밍)로 이뤄졌는지 수치로 설명할 수 있는 소재.
- **AX**: API 연동이 안 되는 레거시 사내 시스템 자동화에 컴퓨터 사용 에이전트가
  대안이 될 수 있는지 평가할 때, 이번 세대의 속도 개선치(5배 작업시간 단축)를
  기준선으로 삼을 만하다. 단 Pro/Business Premium 한정 공개라 비용 대비 효과는
  실사용 후기가 쌓인 뒤 재평가 필요.

## 12-18·12-30 후속 — Windows 확장 + Simon Willison 실사용("가장 아이언맨스러운 경험")

2026-12-18 Skydive가 Windows ChatGPT 데스크톱 앱으로도 확장됐다. 같은 시기 프로모션으로
ChatGPT Plus($20/월)·Business Standard 사용자는 2027-01-02까지 주 최대 1시간 무료 체험이
가능했다(Mac·Windows 공통).

구루 1차 채널 Simon Willison이 2026-12-30 블로그에서 직접 사용 후기를 남겼다 — macOS에서
Skydive로 **Bambu Studio(3D 모델링 소프트웨어)를 음성으로 제어**, 간단한 3D 물체를
말로 설명하자 Skydive가 모델을 만들어 **프린터로 직접 전송**했다고 밝히고, "지금까지
경험한 것 중 가장 아이언맨 자비스(Jarvis)스러운 순간"이라고 평가했다. 다만 글 자체는
짧은 소감 형태로, 구체적 프롬프트·소요 시간·실패 사례 등 재현에 필요한 세부는
담지 않았다.

**읽는 법**: 12-14 출시 발표의 "작업시간 5배 단축" 같은 벤치마크 수치가 처음으로,
개발자 커뮤니티가 신뢰하는 1차 채널 인물의 **비업무용 실사용 사례**(3D 프린팅)로
뒷받침됐다 — 컴퓨터 사용 에이전트가 "API 없는 레거시 소프트웨어 제어"라는 원래
차별점을 실제로 보여준 사례로 읽을 수 있다.

## 출처

- [VentureBeat — OpenAI unveils Skydive](https://venturebeat.com/orchestration/openai-unveils-skydive-a-persistent-audio-visual-agent-that-controls-your-entire-computer-by-voice-in-near-realtime)
- [9to5Mac — OpenAI launches Skydive](https://9to5mac.com/2026/12/14/openai-launches-skydive-a-new-way-to-control-your-mac-by-voice-with-chatgpt/)
- 12-18·12-30 후속: [letsdatascience — OpenAI Brings Skydive Voice Control to ChatGPT on Windows](https://letsdatascience.com/news/openai-brings-skydive-voice-control-to-chatgpt-on-windows-46d70c12) · [Simon Willison — Jarvis](https://simonwillison.net/2026/Dec/30/jarvis/)
- raw: [[raw/2026-12/openai-skydive-computer-use-agent]]
