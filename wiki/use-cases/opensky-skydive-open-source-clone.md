---
type: use-case
date: 2026-12-16
tools: [chatgpt, gemini]
mechanism: [computer-use-agent, cli-pipeline]
domain: dev-automation
task: 음성·텍스트 명령으로 데스크톱 전체(앱 열기·클릭·스크롤·타이핑)를 제어하는 컴퓨터 사용 에이전트를 오픈소스로 구현
outcome: "공개 수일 만에 4.7k 스타·665 포크, 단순 명령 지연 266ms, 클라우드·로컬 모델 백엔드 교체 가능"
model: "ChatGPT(OpenAI 로그인)·Gemini Live 중 선택, 로컬은 Qwen3-VL·Ollama 등도 지원 — 단일 모델 고정 아님"
cost: 미확인 (모델별 API 비용은 사용자가 쓰는 provider에 종속, 자체 과금 없음)
permissions: "로컬 Whisper로 음성 처리(기본), MIT 라이선스, 데스크톱 전체 제어 권한은 OS 수준 승인에 의존"
maturity: prototype
evidence: measured
importance: medium
uses: [course, ax]
source: https://github.com/saadkamal/opensky
---

> **공식**: 개인 개발자가 Electron+Node.js(computer-use-agent 방식)를 활용해 OpenAI
> Skydive와 동등한 음성/텍스트 데스크톱 제어를 오픈소스로 재현 → 공개 수일 만에 4.7k
> 스타, 로컬 음성인식+멀티 모델 백엔드로 클라우드 종속 없이 구동

## 무엇을 자동화했나

OpenAI가 2026-12-14 공개한 상시형 컴퓨터 사용 에이전트 **Skydive**(음성으로 Mac을
직접 조작, 최대 분당 300클릭 → [[2026-12-14-openai-skydive-computer-use-agent]])가
Pro·Business Premium 한정 공개된 지 이틀 만에, 개발자 Saad Kamal이 macOS·Windows·
Linux 전체를 지원하는 오픈소스 대항마 **Opensky**를 내놨다. 앱 열기, 버튼 클릭,
스크롤, 타이핑 등 데스크톱 조작 전반을 음성·텍스트 명령으로 수행한다.

## 어떻게 구성했나 (아키텍처)

- **프레임워크**: Electron + Node.js 24 — macOS·Windows·Linux 크로스플랫폼.
- **음성 인식**: Whisper를 로컬에서 실행(Mac·Windows), 오디오를 원격 서버로 보내지
  않는 것이 기본값.
- **모델 백엔드 선택제**: ChatGPT(OpenAI 로그인)·Google Gemini Live 같은 클라우드
  모델부터 Qwen3-VL·Ollama·MonstarX Studio 같은 완전 로컬 모델, OpenRouter 호환
  API까지 교체 가능 — 특정 벤더에 고정되지 않는 구조.
- **라이선스/거버넌스**: MIT, 74개 언어 문서화, 테스트·CI 파이프라인 구비.

## 벤치마크 데이터

| 항목 | 값 |
|---|---|
| 모델 | 사용자가 ChatGPT/Gemini Live/로컬모델 중 선택(고정 모델 없음) |
| 비용 | 미확인(자체 과금 없음, provider별 API 비용에 종속) |
| 권한 | 로컬 Whisper 기본(오디오 미전송), OS 수준 클릭·입력 권한 필요, MIT 라이선스 |
| 성숙도 | prototype (v0.9.1, 4.7k 스타·665 포크) |
| 지연 | 단순 명령 266ms (공식 벤치마크 수치) |

## 성과와 수치

- **measured**: GitHub 저장소 기준 v0.9.1·4.7k 스타·665 포크, 단순 명령 지연 266ms —
  저장소 자체 공개 지표.
- Skydive 공개(12-14) 이후 48시간 내 유사한 오픈소스 클론이 최소 2종(Opensky,
  더 경량화된 Rust 구현 DeskDive) 등장 — 폐쇄형 에이전트 기능이 커뮤니티에서
  얼마나 빨리 재현되는지 보여주는 사례. DeskDive 쪽 수치는 미확인.

## 재현 가이드

- **난이도**: 중 (Electron 앱 빌드·OS 접근성 권한 설정 필요)
- **준비물**: Node.js 24, OS별 접근성/자동화 권한 허용, 클라우드 모델 사용 시 해당
  provider 계정(ChatGPT·Gemini)
- **핵심 단계**:
  1. 저장소 클론 후 Electron 앱 빌드
  2. 음성 입력은 로컬 Whisper, 텍스트 입력은 그대로 모델에 전달
  3. 모델 provider 설정(클라우드 또는 로컬) 선택
  4. OS 접근성 권한 승인 후 데스크톱 조작 테스트

## 강의·AX 활용 포인트

- **course**: "폐쇄형 에이전트 기능이 공개된 인터페이스 설계만으로 며칠 안에
  재현된다"는 사례 — 에이전트 제품의 해자가 모델보다 데이터·배포망·안전장치에
  있다는 논의의 출발점.
- **ax**: 사내 PoC로 데스크톱 자동화를 검토할 때, 클라우드 종속 없는 로컬 음성
  처리 구조를 참고할 수 있다. 다만 prototype 단계이며 보안 검토는 자체적으로
  필요하다(접근성 권한 범위가 넓음).

## 출처

- [GitHub — saadkamal/opensky](https://github.com/saadkamal/opensky)
- [Hacker News — Opensky: Open-source alternative to OpenAI Skydive (590점)](https://news.ycombinator.com/item?id=50920909)
- 비교 맥락: [[2026-12-14-openai-skydive-computer-use-agent]]
