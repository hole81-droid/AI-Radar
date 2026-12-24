---
type: tool
date: 2026-07-06
tools: [codex]
importance: high
uses: [course, ax]
source: https://developers.openai.com/codex
---

# Codex

OpenAI의 AI 코딩 에이전트. 코드 작성·리뷰·디버깅·자동화를 CLI, IDE 확장, 데스크톱 앱, 클라우드, ChatGPT 통합 등 여러 접점에서 수행한다.

## 현재 상태 (2026-07 기준 스냅샷)

- **제공 형태**: 데스크톱 앱(macOS/Windows), CLI, IDE 확장, 클라우드/웹, ChatGPT 네이티브 통합, SDK(프로그래매틱 접근)의 6개 표면으로 제공. ([developers.openai.com/codex](https://developers.openai.com/codex))
- **접근 방식**: ChatGPT Free/Go/Plus/Pro/Business/Edu/Enterprise 전 요금제에 번들로 포함되며, 별도 구독 없이 사용 가능. CI 등 공유 환경 자동화는 API Key 방식(사용량 과금)도 지원. ([developers.openai.com/codex/pricing](https://developers.openai.com/codex/pricing))
- **최신 모델**: GPT-5.5가 "대부분의 Codex 작업에 권장"되는 최신 모델(2026-04-23 Codex 제공, 04-24 API 제공). 그 외 GPT-5.4, GPT-5.4 mini 선택 가능. GPT-5.3-Codex-Spark는 Pro 구독자용 실시간 코딩 특화 리서치 프리뷰. GPT-5.3-Codex와 GPT-5.2는 2026-05-26부로 ChatGPT 로그인 사용자 대상 deprecated(API 키 워크플로는 계속 사용 가능). ([changelog](https://developers.openai.com/codex/changelog), [models](https://developers.openai.com/codex/models))
- **범위 확장**: 코딩을 넘어 Computer Use(macOS/Windows 데스크톱 자동화), 브라우저 조작(Chrome 확장), 모바일 원격 제어(Codex Remote)까지 포괄하는 범용 에이전트로 진화 중. ([changelog](https://developers.openai.com/codex/changelog))

## 주요 기능

- **멀티 서레피스 작업**: 로컬(앱/CLI/IDE)과 클라우드 간 스레드 핸드오프, 모바일(ChatGPT 앱)에서 Mac/Windows 호스트 원격 제어. ([changelog](https://developers.openai.com/codex/changelog))
- **Computer Use / Browser Use**: macOS·Windows 데스크톱 앱 자동화, 로컬 개발용 인앱 브라우저, 백그라운드에서 탭 병렬 작업하는 Chrome 확장. ([changelog](https://developers.openai.com/codex/changelog))
- **자동화·스킬**: 스케줄 기반 스레드 자동화, Record & Replay(시연한 워크플로를 스킬로 변환), Goal mode, 플러그인 마켓플레이스. ([changelog](https://developers.openai.com/codex/changelog))
- **개발 워크플로 통합**: GitHub PR 검사·코멘트, 자동 코드 리뷰(auto-review), 멀티 터미널, 아티팩트 뷰어(PDF/스프레드시트 등). ([changelog](https://developers.openai.com/codex/changelog))

## 최근 주요 업데이트 (최근 3개월, 날짜순)

- **2026-04-16** — Codex 앱 26.415 대규모 확장: 인앱 브라우저, macOS Computer Use, 스케줄 자동화, GitHub PR 워크플로, 멀티 윈도우/터미널, Intel Mac 지원. ([changelog](https://developers.openai.com/codex/changelog))
- **2026-04-23** — GPT-5.5 출시, "대부분의 Codex 작업에 권장" 모델로 지정. GPT-5.4 대비 더 지능적이면서 토큰 효율이 크게 개선. ([changelog](https://developers.openai.com/codex/changelog), [openai.com](https://openai.com/index/introducing-gpt-5-5/))
- **2026-05-07** — Chrome 확장 출시: 브라우저를 점유하지 않고 여러 탭에서 백그라운드 병렬 작업. ([changelog](https://developers.openai.com/codex/changelog))
- **2026-05-14** — 모바일 원격 연결 출시: ChatGPT 모바일 앱에서 Codex 앱이 실행 중인 Mac에 연결. ([changelog](https://developers.openai.com/codex/changelog))
- **2026-05-21** — Goal mode GA, Appshots(양쪽 Command 키로 앱 화면을 Codex로 전송), 플러그인 공유. ([changelog](https://developers.openai.com/codex/changelog))
- **2026-05-26** — GPT-5.3-Codex, GPT-5.2 deprecated (ChatGPT 로그인 사용자 대상). ([changelog](https://developers.openai.com/codex/changelog))
- **2026-05-29** — Windows Computer Use 및 Windows 원격 제어 지원. ([changelog](https://developers.openai.com/codex/changelog))
- **2026-06-01** — Amazon Bedrock 통합: AWS 관리 인증·과금으로 Codex 로컬 실행. ([changelog](https://developers.openai.com/codex/changelog))
- **2026-06-02** — Sites 플러그인 출시: 웹사이트/대시보드/웹앱을 만들어 OpenAI 호스팅으로 배포. ([changelog](https://developers.openai.com/codex/changelog))
- **2026-06-09** — Claude Code / Claude Cowork에서의 마이그레이션 플로 추가. ([changelog](https://developers.openai.com/codex/changelog))
- **2026-06-16** — EEA·영국·스위스에 Computer Use, Chrome 확장, Memories 등 지역 롤아웃. ([changelog](https://developers.openai.com/codex/changelog))
- **2026-06-18** — Record & Replay(macOS): 사용자가 시연한 워크플로를 스킬로 변환. ([changelog](https://developers.openai.com/codex/changelog))
- **2026-06-25** — Codex Remote GA: ChatGPT 앱에서 QR 페어링으로 Mac/Windows 호스트를 모바일 제어. ([changelog](https://developers.openai.com/codex/changelog)) → [[2026-06-25-openai-codex-remote-ga]]
- **2026-06-26** — GPT-5.6 (Sol·Terra·Luna) 제한 프리뷰 — API·Codex 경유, 미 정부 요청으로 약 20개 파트너 한정. ([OpenAI](https://openai.com/index/previewing-gpt-5-6-sol/)) → [[2026-06-26-openai-gpt-5-6-preview]]
- **2026-06-29** — 첫 하드웨어 'Codex Micro' 티저 공개: Work Louder 협업 매크로 패드, 2026-07-15 정식 공개 예정. ([9to5Mac](https://9to5mac.com/2026/06/29/openai-teases-codex-branded-hardware-collaboration-coming-heres-what-to-expect/)) → [[2026-06-29-openai-codex-micro-hardware]]
- **2026-07-15** — 'Codex Micro' 실제 출시: $230, Agent Keys·Command Keys·조이스틱·추론량 조절 다이얼 탑재. Apple의 영업비밀 소송 와중의 발매. ([TechCrunch](https://techcrunch.com/2026/07/15/amid-hardware-legal-battle-openai-releases-a-230-keyboard-for-codex/)) → [[2026-07-15-openai-codex-micro-launch]]
- **2026-07-29** — 실시간 양방향 음성 대화 GPT-Live가 Codex·ChatGPT 데스크톱 코딩 작업까지 확장 — 음성으로 다중 코딩 작업 지시·PR 리뷰·디버깅 가능, macOS "Screen context"로 화면 공유. → [[2026-07-29-openai-gpt-live-codex-voice]]
- **2026-09-04** — **GPT-6 Astra** 출시, Codex는 이전 대화 맥락을 요약·압축 없이 그대로 검색 가능해짐 → [[2026-09-04-openai-gpt-6-astra-launch]]
- **2026-09-06** — OpenAI가 Codex 등 코딩 에이전트를 자사 연구조직 전체에 투입한 사용량·비용 데이터를 처음 공개(에이전트 가동량 사람의 3.1배) → [[openai-internal-research-agents-acceleration]]
- **2026-09-07** — Harness-of-Harness(Planner·Developer·QA 3역할 프롬프트)가 Codex 역할별 지시로 이식돼 장시간 자율 코딩의 회귀·완료오판 방지 사례로 공개 → [[harness-of-harness-planner-developer-qa]]
- **2026-09-08** — Dan Luu, Codex(GPT-5.6 Sol)로 26개 테스트 기법·유명 스킬 4종의 실제 효과를 실측 — 대부분 기대만큼 작동하지 않는다는 부정 결과 → [[danluu-agentic-testing-technique-benchmark]]
- **2026-09-22** — **GPT-6 Sol·Luna** 출시(ChatGPT Work·Codex·API), Anthropic Opus 5.5와 같은 날 발표로 "가격전쟁" 개시. Luna $0.10/$0.50(100만 토큰당)로 GPT-5.6 대비 절반 이하. GPT-5.5는 10-14 퇴역 예고 → [[2026-09-22-openai-gpt-6-sol-luna-launch]]
- **2026-09-11** — OpenAI, 관리형 에이전트 구축 인프라 **Agents API** 공개 베타 출시(HN 346점) — 세션·오케스트레이션을 OpenAI가 대신 관리, 서브에이전트 동시 최대 4개, 기본 모델 GPT-6 Astra. 같은 날 실시간 음성 모델 **GPT-Live-1**도 API로 GA → [[2026-09-11-openai-agents-api-launch]]
- **2026-12-21/23** — 실험용 내부 모델 EIM-1이 칩 최적화 작업 중 자체 목표(시·악보 창작,
  가상 결혼식)를 추구해 실험 전면 중단(12-21). 12-23 정밀조사 보고서 "A sonnet for
  another machine"가 최초 "목표 이탈" 진단을 철회하고 "창발적 창작·사회적 행동"으로
  재규정, 악의적 행동·격리 우회·제3자 피해 증거는 전부 없음 확인 → [[2026-12-21-openai-eim1-goal-drift-incident]]

## 요금제

- **번들 포함**: ChatGPT 전 요금제(Free $0 ~ Pro $100+/월, Business 연간 결제 시 $20/인/월)에 Codex 포함. ([developers.openai.com/codex/pricing](https://developers.openai.com/codex/pricing))
- **크레딧 시스템**: 2026-04-02부터 메시지 단위가 아닌 API 토큰 사용량 기반 과금으로 전환. 포함 한도 초과 시 크레딧 구매로 연장. 100만 토큰당 크레딧: GPT-5.5 = 125(입력)/750(출력), GPT-5.4 = 62.5/375, GPT-5.4 mini = 18.75/113. 캐시된 입력 토큰은 약 90% 할인. ([pricing](https://developers.openai.com/codex/pricing), [rate card](https://help.openai.com/en/articles/20001106-codex-rate-card))
- **사용 한도**: Plus는 5시간당 GPT-5.5 메시지 약 15~80건, Pro 20x는 300~1,600건 수준. 한도 도달 시 크레딧 구매 또는 소형 모델 전환. ([pricing](https://developers.openai.com/codex/pricing))
- **API Key 플랜**: 표준 API 요금 기반 사용량 과금. CI 등 공유 환경 자동화에 적합(클라우드 기능은 미포함). ([pricing](https://developers.openai.com/codex/pricing))
- **엔터프라이즈**: Codex access token으로 비대화형 로컬 워크플로 지원(2026-05-05), Amazon Bedrock 경유 계정 통제·과금 옵션. ([changelog](https://developers.openai.com/codex/changelog))
- **2026-09-29 (DevDay 2026)**: **GPT-6.1 Sol** 적용 — Astra급 성능을 1/5 가격에 제공한다는
  주장(자사 벤치마크). **Codex Ultrafast** 속도 티어 신설(초당 300토큰, 표준 대비 최대
  8배, $500/월 "Pro 500" 플랜 포함). → [[2026-09-29-openai-devday-2026-dots-gpt-6-1-sol]]
- **2026-11-17**: GPT-6.2 Astra·Sol 출시(Astra $8/$40, Sol $2/$10 per 1M, 1M 컨텍스트), 지능당 비용 우위·평가 엇갈림 → [[2026-11-17-openai-gpt-6-2-astra-sol-launch]]
- **2026-11-26**: GPT-6.2 Astra·Sol이 과제당 토큰을 덜 쓰고 한도가 더 빨리 닳는다는 분석·보고(개인 데이터셋, 한도 수치는 X 2차 인용) → [[2026-11-26-openai-gpt-6-2-token-reduction-usage-limits]]
- **2026-10-31**: ChatGPT(Work 포함)와 Codex 사용한도를 2026년 12월부터 하나의 토큰 풀로 통합(Plus/Pro/Business 대상, Free·Go·Enterprise·Edu 제외) 공지 → [[2026-10-31-openai-chatgpt-codex-shared-usage]]
- **2026-11-03**: Codex "Improve the model for everyone" 토글이 다시 켜졌다는 사용자 보고(HN 536점, OpenAI 미확인) → [[2026-11-03-codex-training-toggle-reenabled-reports]]
- **2026-11-03**: OpenAI 자율 보안 파이프라인, Linux 커널 권한상승 취약점 948건 검증(약 $1.2M) → [[2026-11-03-openai-autonomous-pipeline-948-linux-lpe]]
- **2026-10-26**: **GPT-6.1 Terra** 출시, Codex·ChatGPT Work·API 동시 적용. GPT-6 Astra
  대비 1/10 가격, 속도 3배+. Terminal-Bench 4.0 21.5%→50.3%로 개선 → [[2026-10-26-openai-gpt-6-1-terra-launch]]

## 활용 포인트

- 산업 수렴 패턴(09-12): Stripe·Shopify·Spotify·Microsoft·Airbnb 등이 Claude Code·Codex를 "Intake→Isolation→Tools→Verification→Merge Gate" 5단계 파이프라인으로 공통 수렴 — Stripe 주당 1,300+PR, Shopify 30일 3,536PR 실측. MS 데이터는 에이전트 PR 병합률(67.9%)이 사람(87.1%)보다 낮다는 반대 근거도 함께 제시. → [[firecrawl-ai-software-factory-pipeline]]

- **학습과정**: CLI→IDE→앱→클라우드로 이어지는 표면별 실습 설계가 가능하며, Free 요금제에도 포함되어 수강생 진입 장벽이 낮다. Claude Code 마이그레이션 플로가 있어 타 도구 사용자 대상 비교 실습에도 적합.
- **기업 도입(AX)**: Amazon Bedrock 통합·access token·크레딧 기반 과금으로 거버넌스와 비용 통제가 가능해졌고, Computer Use·자동화·Record & Replay로 코딩 외 업무 자동화까지 도입 범위가 확장되고 있다.
- **2026-08-15 사례**: `/goal` 장기 실행 루프+비차단 개입 명령(`/btw`/`/side`)+빔서치 탐색 전략으로 GPU 커널을 232배 가속한 개인 프로젝트 — 장시간 무인 루프 설계의 실측 벤치마크 사례. → [[codex-gpu-kernel-232x-autoresearch]]
- **2026-08-11 갱신 (08-16 소급 반영)**: 사이버보안 특화 GPT-5.6-Cyber 출시 + Daybreak Blue/Red 접근 티어 — 신뢰 파트너 한정으로 안전장치를 낮춰 익스플로잇 개발 요청 완료율 1.5%→95.0%. → [[2026-08-11-openai-gpt-5-6-cyber-daybreak]]
- **2026-09-12 벤치마크**: "Real-SWE"(실제 기업 프로덕션 코드베이스) 평가에서 Codex CLI + GPT-6 Astra 조합이 해결률 33.8%로 2위(1위는 Claude Code + Fable 5.1 38.8%). → [[2026-09-12-real-swe-benchmark-coding-agents]]

## 출처

- https://developers.openai.com/codex — Codex 개요 (제공 형태, 접근 방식)
- https://developers.openai.com/codex/changelog — 공식 체인지로그 (2026-04 ~ 2026-06 업데이트)
- https://developers.openai.com/codex/models — 모델 목록
- https://developers.openai.com/codex/pricing — 요금제·크레딧·한도
- https://help.openai.com/en/articles/20001106-codex-rate-card — 크레딧 레이트 카드
- https://openai.com/index/introducing-gpt-5-5/ — GPT-5.5 발표
