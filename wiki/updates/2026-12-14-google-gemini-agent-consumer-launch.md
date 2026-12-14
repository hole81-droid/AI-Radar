---
type: update
date: 2026-12-14
tools: [gemini]
importance: high
uses: [ax]
source: https://gemini.google/overview/agent/
---

# Google, 소비자용 "Gemini agent" 전면 개편 출시 — 쇼핑·전화·일정관리를 무료로

## 무엇이 있었나

Google이 2026-12-14 Gemini 앱의 에이전트 기능을 전면 개편한 **"Gemini agent"**를
출시했다. 기존 Spark([[2026-06-30-google-gemini-spark-macos-mcp]])·Tasks에 이은
세 번째 소비자용 에이전트 시도다.

- **할 수 있는 일**: 여러 작업을 한 번에 맡기면 앱과 웹을 가로질러 처리 — 이메일의
  약속을 캘린더에 반영, Gmail 답장 초안 작성, 가격 비교·할인 찾기.
- **프로액티브 브리핑**: 일정·메일을 종합한 아침 브리핑을 제공하되, 평소엔 조용히
  있다가 일정 충돌·미납 청구서·긴급 메시지 같은 중요한 일에만 먼저 말을 건다.
- **전화 대행**: 미국·캐나다·호주에서 실제 현지 업체에 전화를 건다. 미국에서는
  Google Pay로 결제까지 가능.
- **네이티브 연동**: Gmail·Calendar·Drive에 별도 설정 없이 바로 연결.
- **통제권**: 작업 진행을 지켜보고, 언제든 개입하고, 발송·예약·구매의 최종 승인은
  사용자가 쥔다 — "10대에게 용돈 한도를 주듯" 사용자가 에이전트의 지출 한도를 설정.
- **공개 범위**: 미국·캐나다·호주·한국(순차 롤아웃)에서 Android·iOS·웹·macOS·Windows
  전체 플랫폼. 18세 이상 개인 Google 계정 대상, **완전 무료**(단 사용량 제한 있음).

## 왜 중요한가

Gemini 앱 월간 활성 사용자 10억 명([[2026-08-11-google-gemini-1-billion-users]])
기반 위에, 에이전트 기능을 **유료 구독 없이** 전면 배포했다는 점이 핵심이다.
OpenAI Dots(Pro·Business Premium 전용 유료,
[[2026-09-29-openai-devday-2026-dots-gpt-6-1-sol]])·Meta Muse와 정면 경쟁하는
구도에서, Google은 가격이 아니라 **무료 배포 규모**로 승부를 건 셈이다. 같은 날
공개된 OpenAI Skydive([[2026-12-14-openai-skydive-computer-use-agent]])와 비교하면
Skydive는 "내 컴퓨터를 대신 조작"(화면·음성 스트리밍), Gemini agent는 "내 삶의
잡무를 대신 처리"(이메일·일정·쇼핑·전화)로 접근 축이 다르다 — 소비자 AI 에이전트
경쟁이 "어떤 표면을 차지할 것인가"로 갈라지고 있다.

## 활용 포인트

- **AX**: 한국이 출시 초기 4개국에 포함돼 국내에서 바로 체험 가능 — 전화 대행·결제는
  아직 미국 한정이라 국내에서는 이메일·일정 비서 기능 위주로 평가하게 될 것.
  "에이전트에게 지출 한도를 미리 설정"하는 UX는 기업의 에이전트 권한 설계
  (얼마까지 자율 승인할지)에도 참고할 모델.
- **강의**: "무료 소비자 에이전트가 실제로 전화를 걸고 결제까지 한다"는 사례로
  에이전트 자율성의 현재 체감 수준을 보여주는 소재. 동시에 Meta Muse Wonder
  ([[2026-10-12-meta-muse-wonder-launch]])처럼 보도자료 수치와 실제 체감이 어긋났던
  전례가 있으니, 발표 수치만으로 단정하지 말고 실사용 후기를 뒤따라 확인할 것.

## 출처

- [Google — Gemini agent 공식 소개](https://gemini.google/overview/agent/)
- [CNBC — Google overhauls its Gemini AI agent to better compete with Muse and Dots](https://www.cnbc.com/2026/12/14/google-gemini-ai-agent-redesign.html)
- [9to5google — 'Gemini agent' in the Gemini app is a new continuous chat](https://9to5google.com/2026/12/14/gemini-app-agent/)
- raw: [[raw/2026-12/google-gemini-agent-consumer-launch]]
