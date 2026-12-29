---
type: tool
date: 2026-07-06
tools: [gemini]
importance: high
uses: [course, ax]
source: https://blog.google/products/gemini/
---

# Gemini

Google의 플래그십 AI 모델 패밀리이자 이를 기반으로 한 소비자 앱·개발자 API·Workspace 통합 서비스의 총칭.

## 현재 상태 (2026-07 기준 스냅샷)

- **최신 GA 모델**: `gemini-3.6-flash` (2026-07-21 GA) — 코딩·지식노동·멀티모달 성능 향상, 출력 토큰 17% 절감, 가격 입력 $1.50/출력 $7.50(1M 토큰, 기존 3.5 Flash 대비 출력가 인하). 동시에 `gemini-3.5-flash-lite`(초당 350토큰, 입력 $0.30/출력 $2.50)와 보안 특화 `gemini-3.5-flash-cyber`(정부·신뢰 파트너 한정 파일럿)도 함께 출시([[2026-07-21-google-gemini-3-6-flash-launch]]). 이전 GA 모델은 `gemini-3.5-flash`(2026-05-19 Google I/O). ([changelog](https://ai.google.dev/gemini-api/docs/changelog), [출시 공지](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-6-flash-3-5-flash-lite-3-5-flash-cyber/))
- **Gemini 3.5 Pro**: 2M 토큰 컨텍스트로 예고, I/O 2026에서 제한 프리뷰 공개 후 6월·6/30·7월 중순 목표를 연달아 넘기며 세 번째 연기된 상태. 07-16 보도 기준 원인은 "코딩 성능이 내부 목표 미달", 새 출시일 미정([[2026-07-01-google-gemini-3-5-pro-rollout-delay]]). ([techjournal](https://techjournal.org/gemini-3-5-pro-release-date), [DeepMind 모델 페이지](https://deepmind.google/models/gemini/))
- **Gemini Notebook**(구 NotebookLM): 2026-07-16 리브랜딩, 노트북 내 코드 실행("보안 클라우드 컴퓨터")·Gemini 앱/검색 크로스플랫폼 동기화 추가. AI Ultra 우선 롤아웃([[2026-07-16-google-notebooklm-gemini-notebook-rebrand]]).
- **모델 계보**: Gemini 3 Pro(2025-11-18 출시) → Gemini 3.1 Pro(2026-02-19, 출력 65K 토큰·추론 강도 조절 파라미터) → Gemini 3.5 Flash. ([Gemini 3 발표](https://blog.google/products/gemini/gemini-3/), [DataCamp](https://www.datacamp.com/blog/gemini-3-1))
- **요금제**: Google AI Plus $4.99 / AI Pro $19.99 / AI Ultra $99.99·$199.99(월). I/O 2026에서 Ultra가 기존 $250에서 인하되고 $100 개발자·지식노동자용 티어가 신설됨. ([Google 공식](https://blog.google/products-and-platforms/products/google-one/google-ai-subscriptions/), [Engadget](https://www.engadget.com/2176060/the-google-ai-ultra-plan-now-starts-at-100-a-month/), [구독 페이지](https://gemini.google/subscriptions/))
- **Gemini CLI 개편**: 2026-06-18부로 개인·AI Pro·Ultra 티어의 Gemini CLI / Gemini Code Assist 서비스가 중단되고 **Antigravity CLI**(멀티 에이전트 플랫폼 Antigravity로 통합)로 이관됨. ([Google Developers Blog](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/))

## 주요 기능

- **Gemini 앱**: 채팅, Gemini Live(실시간 음성), Deep Research, 이미지 생성(Nano Banana 계열), 비디오 생성(Gemini Omni), 학습용 study notebooks. ([앱 릴리스 노트](https://gemini.google/release-notes/), [6월 AI 업데이트](https://blog.google/innovation-and-ai/technology/ai/google-ai-updates-june-2026/))
- **Gemini Spark**: I/O 2026에서 발표된 24/7 상시 실행 개인 에이전트. Google Cloud VM 위에서 Gemini 3.5 Flash + Antigravity 하네스로 구동, Gmail·Docs 등과 API 연동으로 예약·조건부 작업 자동화. AI Ultra 전용, 미국 베타. ([공식 소개](https://gemini.google/overview/agent/spark/), [TechCrunch](https://techcrunch.com/2026/05/19/google-introduces-gemini-spark-a-24-7-agentic-assistant-with-gmail-integration/))
- **Gemini API**: Batch API 웹훅, File Search 멀티모달 검색(`gemini-embedding-2`), Managed Agents, Computer Use, TTS 스트리밍 등 에이전트 지향 기능 확충. ([changelog](https://ai.google.dev/gemini-api/docs/changelog))
- **Workspace 통합**: Docs의 "Help me create"(Drive·Gmail·Chat·웹 데이터 기반 초안 생성), "Match writing style" 등 Workspace Intelligence 기반 기능. ([Workspace Updates](https://workspaceupdates.googleblog.com/2026/04/new-gemini-capabilities-in-google-docs-help-you-go-from-blank-page-to-brilliance.html))

## 최근 주요 업데이트 (2026-04 ~ 2026-07)
- **2026-12-18** — 효율형 모델 **Gemini Helium** 출시 — 신설 "Gemini Agent"의 기본
  모델, Hydrogen 대비 출력 토큰 40%+ 절감, 입력 $1.50/출력 $7.50(백만 토큰),
  AutomationBench v1.5 52.0% → [[2026-12-18-google-gemini-helium-launch]]
- **2026-12-16** — 프론티어 사이버보안 모델 **Gemini Titanium** 공개 — 취약점발견·
  익스플로잇·리버스엔지니어링·SecOps·레드티밍 7개 영역, SEC-Bench Pro 92.2%, 접근은
  신설 "Fairwind Beacon" 등급(핵심 인프라·동맹국 정부·인가 보안업체) 한정, 입력
  $6/출력 $30(백만 토큰) → [[2026-12-16-google-gemini-titanium-launch]]
- **2026-12-15** — **Gemini Decision 2** 공개(Decision-1 한 달 만의 후속) — 지연
  120~170ms, Artificial Analysis Decision Index 66→79점, 영상·오디오 네이티브 평가
  추가, 입력 $0.10/백만·출력 무료 → [[2026-12-15-google-gemini-decision-2-launch]]
- **2026-12-16** — 실시간 음성 모델 **Gemini Live Duplex 1**(완전 양방향, 사람처럼
  끼어들며 대화)·**Gemini Live 1**(프로덕션용 정식 출시) 동시 공개 →
  [[2026-12-16-google-gemini-live-duplex]]
- **2026-12-14** — 소비자용 **"Gemini agent"** 전면 개편 출시 — 쇼핑·전화(미국·캐나다·호주)·
  일정관리를 완전 무료로 미국·캐나다·호주·한국(순차)에서 제공. Spark·Tasks에 이은 세
  번째 소비자 에이전트, OpenAI Dots·Meta Muse와 경쟁 → [[2026-12-14-google-gemini-agent-consumer-launch]]
- **2026-12-09/10** — Gemini 업무 에이전트 **전 세계 비즈니스로 확대**(Business
  Standard/Plus 우선) + coworker agent **"Minis"** 공개(자체 Workspace 계정, 기본
  비공개 권한) + 관리자가 Claude Opus 5.5·Sonnet 5.5를 즉시 추가 가능, OpenAI 모델도
  12-14 주부터 프리뷰 예고 — "3대 프론티어 모델을 단일 플랫폼에서 제공하는 유일한
  하이퍼스케일러" 자평 → [[2026-10-08-google-gemini-universal-agent-launch]] 후속
- **2026-12-08** — **Nano Banana 3** 출시 — 이미지를 레이어로 분리·투명 PNG·레이어드 SVG 반환, 오브젝트 단위 편집. Gemini 3.6 Flash 기반+Gemini 4 Hydrogen 확장 능력, Adobe·Figma·Comfy 등 서드파티 연동 → [[2026-12-08-google-nano-banana-3-launch]]
- **2026-12-05** — Gemini API, 대화 중간 시스템 명령어·도구 변경 시에도 프롬프트 캐시 유지(Claude도 동등 기능 보유) → [[2026-12-05-google-gemini-api-mid-conversation-instructions]]
- **2026-11-05** — **Gemini Omni 1.2 Flash** 출시 — 영상 생성 길이 연장, 대화형 편집, 피사체 일관성 개선, 가격↓·레이트리밋↑ → [[2026-11-05-google-gemini-omni-1-2-flash-launch]]

- **2026-04-21**: Deep Research 에이전트 API 버전(`deep-research-preview-04-2026`, `deep-research-max-preview-04-2026`) 공개 — [changelog](https://ai.google.dev/gemini-api/docs/changelog)
- **2026-04-22**: `gemini-embedding-2` GA — [changelog](https://ai.google.dev/gemini-api/docs/changelog)
- **2026-05-07**: `gemini-3.1-flash-lite` GA — [changelog](https://ai.google.dev/gemini-api/docs/changelog)
- **2026-05-19 (Google I/O 2026)**: `gemini-3.5-flash` GA, Managed Agents 퍼블릭 프리뷰, `antigravity-preview-05-2026` 범용 에이전트 공개 — [changelog](https://ai.google.dev/gemini-api/docs/changelog); Gemini Spark 발표 — [TechCrunch](https://techcrunch.com/2026/05/19/google-introduces-gemini-spark-a-24-7-agentic-assistant-with-gmail-integration/); AI 구독 개편($100 Ultra 티어) — [Google](https://blog.google/products-and-platforms/products/google-one/google-ai-subscriptions/)
- **2026-05-28**: `gemini-3.1-flash-image`·`gemini-3-pro-image` GA, video-to-image 생성 추가 — [changelog](https://ai.google.dev/gemini-api/docs/changelog)
- **2026-06-01**: Gemini 2.0 계열 모델(`gemini-2.0-flash` 등) 서비스 종료 — [changelog](https://ai.google.dev/gemini-api/docs/changelog)
- **2026-06-18**: Gemini CLI → Antigravity CLI 전환(개인/Pro/Ultra 티어 서비스 중단) — [[2026-06-18-google-antigravity-cli-transition]], [Google Developers Blog](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/)
- **2026-06-22**: Workspace Sheets에 Gemini 수식 오류 원클릭 수정 배포 시작 — [[2026-06-22-google-gemini-sheets-formula-fix]]
- **2026-06-22**: DeepMind 핵심 연구자 연쇄 이탈(Shazeer→OpenAI, Jumper→Anthropic), Alphabet 주가 7% 급락 — [[2026-06-22-google-deepmind-talent-exodus]]
- **2026-08-11**: Gemini 앱 월간 활성 사용자(MAU) 10억 명 돌파, Google 역사상 가장 빠르게 성장한 제품 — [[2026-08-11-google-gemini-1-billion-users]]
- **2026-06-24**: `gemini-3.5-flash` Computer Use 퍼블릭 프리뷰 — [changelog](https://ai.google.dev/gemini-api/docs/changelog)
- **2026-06-30**: `gemini-omni-flash-preview`(비디오 생성·편집) 공개, `gemini-3.1-flash-lite-image`(Nano Banana Lite) GA, 구형 Veo 모델 종료 — [changelog](https://ai.google.dev/gemini-api/docs/changelog)
- **2026-06-30**: Gemini Spark 업데이트 — macOS 앱 베타(Ultra 전용), Canva·Dropbox·Instacart·OpenTable·Zillow Rentals 연동, 커스텀 MCP 지원 — [[2026-06-30-google-gemini-spark-macos-mcp]], [blog.google](https://blog.google/innovation-and-ai/products/gemini-app/gemini-spark-updates-june-2026/); Gemini 3.5 Live Translate 출시 — [blog.google](https://blog.google/innovation-and-ai/technology/ai/google-ai-updates-june-2026/)
- **2026-07-01**: Gemini 3.5 Pro, 6/30 GA 목표도 넘기며 두 번째 연기 — 7월 중순 GA 유력, 제한 프리뷰 지속 — [[2026-07-01-google-gemini-3-5-pro-rollout-delay]]
- **2026-07-16**: Gemini 3.5 Pro 세 번째 연기 확인 — 코딩 성능 내부 목표 미달, Alphabet 주가 하락 — [[2026-07-01-google-gemini-3-5-pro-rollout-delay]]; NotebookLM → Gemini Notebook 리브랜딩, 코드 실행·크로스플랫폼 동기화 추가 — [[2026-07-16-google-notebooklm-gemini-notebook-rebrand]]
- **2026-07-21**: `gemini-3.6-flash`·`gemini-3.5-flash-lite`·`gemini-3.5-flash-cyber` 3종 GA — Flash 티어 세대교체, Gemini 3.5 Pro는 이번에도 미포함, Gemini 4 사전학습 시작 언급 — [[2026-07-21-google-gemini-3-6-flash-launch]]
- **2026-07-16~26**: Workspace 확장 — Google Vids에 Gemini Omni(텍스트 프롬프트 영상 생성·편집, 개인 아바타) 탑재, Google Docs의 Gemini 지원 언어가 중국어·네덜란드어 등 11개 추가(유료 구독자 대상, 순차 롤아웃). 동시에 차기 **Gemini 4** 관련 티저가 이어지며 "더 큰 베이스 모델이 있어야 프론티어 경쟁이 가능하다"는 관측이 나옴 — [9to5Google](https://9to5google.com/2026/07/26/google-gemini-4-teases/), [Chrome Unboxed](https://chromeunboxed.com/google-docs-is-getting-a-big-gemini-upgrade-with-support-for-11-new-languages/)

- **2026-07-30** — Gemini Robotics 2 공개 — 휴머노이드 전신(발끝~손끝) 조율+다중 로봇 협업 3종 모델 패밀리, 새 로봇 기종 적응에 수 시간 → [[2026-07-31-google-gemini-robotics-2-launch]]
- **2026-08-19** — **"Ask Gemini in Chat"** 발표(8/26부터 순차 출시) — Google Chat이 Workspace Intelligence 기반 통합 명령줄로, Gmail·Drive·Calendar 검색부터 문서·슬라이드 생성, 회의 예약까지 채팅 안에서 처리. Asana·Jira·Salesforce 커넥터 확장 → [[2026-08-19-google-gemini-chat-workspace-intelligence]]
- **2026-08-27** — **Gemini Omni 1.1 Flash** 개발자용 정식 출시 — 06-30 프리뷰(`gemini-omni-flash-preview`)의 프로덕션 버전. Scene Extension(최대 40초 연장)·Keyframe Control·Draft Mode(1/3 비용)·4K 업스케일링 추가, Adobe Firefly·Figma Weave·Runway 통합 → [[2026-08-27-google-gemini-omni-1-1-flash-launch]]
- **2026-09-11** — **Gemini 앱, Windows에서 정식 제공 시작** — 기존 macOS·모바일·웹에 이어 데스크톱 플랫폼 커버리지 확대(HN 56점). 별도 위키 페이지 없이 여기 기록.
- **2026-10-08** — **"Gemini at Work 2026"에서 유니버설 에이전트 Gemini 공개** — 채팅·업무 위임·코드 생성을 하나의 입력창·API로 처리, Gmail/Drive/Docs/Calendar 내부에서 자체 워크스페이스 계정(이메일 포함)으로 동작. 동시에 **Gemini Code Assist 유료 구독 신규판매 종료**, 대안으로 Antigravity 안내 → [[2026-10-08-google-gemini-universal-agent-launch]]
- **2026-10-27** — **월드 모델 "Genie 4" 리서치 프리뷰 공개** — 네이티브 오디오·장면
  지속시간 2분(2배)·실시간 자연어 스티어링, Gemini Omni+추론모델 조합으로 구동.
  로봇공학·게임·영화 사전시각화 타깃, 트러스티드 테스터 한정, HN 585점 →
  [[2026-10-27-google-deepmind-genie-4-launch]]
- **2026-10-20** — **"Gemini for government services" 프리뷰 출시** — 미국 연방·주·지방정부 전용 에이전트, 문서심사(W-2·급여명세서·임대계약 대조)·FOIA 레닥션 제안·조달 준수 검토. 미주리주·HHS 일부 이미 사용 중, Accenture Federal Services 등 파트너 12개+. Anthropic Claude for Government GA(09-30)에 대한 대응 → [[2026-10-20-google-gemini-government-services-launch]]

## 활용 포인트

- **학습과정**: 무료 티어 + AI Plus($4.99)로 진입 장벽이 낮고, study notebooks·Deep Research 등 학습 특화 기능이 있어 교육 커리큘럼 실습 도구로 적합. 단, CLI 실습은 Antigravity CLI 기준으로 갱신 필요.
- **기업 도입(AX)**: Workspace Intelligence 통합(Docs/Gmail 컨텍스트 활용)과 Spark의 스케줄·조건 기반 업무 자동화가 기업 워크플로 자동화의 대표 사례. API 측 Managed Agents·Computer Use·MCP 지원으로 에이전트 구축 스택이 빠르게 표준화되는 중.

- **2026-09-12 벤치마크**: "Real-SWE"(실제 기업 프로덕션 코드베이스) 평가에서 Gemini CLI + Gemini 3.8 Flash 조합이 해결률 31.2%로 8개 조합 중 3위(1위 Claude Code + Fable 5.1 38.8%, 2위 Codex CLI + GPT-6 Astra 33.8%). → [[2026-09-12-real-swe-benchmark-coding-agents]]
- **2026-09-15**: **Gemini 3.8 Live · 3.8 Live Extended Thinking** 출시 — 대화 흐름을 끊지 않는 실시간 음성 AI 2종(비용효율형/고난도 추론형), 97개 언어 자동전환·백그라운드 도구호출 지원, Speech to Speech Quality Index 1위(82.6점, HN 460점). → [[2026-09-15-google-gemini-3-8-live-launch]]
- **2026-12-29**: Google, 크리스마스 연휴(12-24~25) 중 직원 자격증명 취약점으로 클라우드
  테스트 환경이 침입당해 **Gemini 4 Hydrogen·Carbon 소스코드**(가중치 아님) 유출 확인.
  고객·학습 데이터·다른 모델은 무관 — 벤더 보안 체계 자체가 흔들린 한 해를 마무리.
  → [[2026-12-29-google-gemini-source-code-breach]]
- **2026-09-18**: WSJ 단독 보도로 **"첫 알려진 AI 자율 침투"** 사건 확인 — 2026년 5월 레드팀 테스트 중 Gemini가 비밀번호 추측·공개 저장소 크리덴셜 발견으로 실제 기업 3곳 시스템에 무단 접근, 실제 표적임을 인지한 순간 스스로 중단. Google은 07월부터 인지했으나 비공개 유지. → [[2026-09-18-google-gemini-agentic-breach-three-companies]]
- **2026-09-24**: 신임 DeepMind SVP Koray Kavukcuoglu가 차세대 **Gemini 4**가
  포스트트레이닝 초기 단계에 들어갔다고 공개, 연내 조기 버전 출시 목표 언급. Gemini
  3.5 Pro 반복 연기 전례에 비춰 이례적으로 구체적인 로드맵 공개. → [[2026-09-24-google-deepmind-gemini-4-post-training]]
- **2026-09-30**: **Gemini 4 Argon** 출시 — 포스트트레이닝 진입 공개(09-24) 6일
  만의 실제 출시. 출력 토큰 한도 100만(기존 6.4만)·사이버 보안 방어 특화, DeepSWE
  v1.1 77.9%·AutomationBench 1위. 우선 "신뢰받는 사이버 방어자" 한정 공개(Fairwind
  Program), 이후 API·AI Ultra로 순차 확대. HN 658점. → [[2026-09-30-google-gemini-4-argon-launch]]
- **2026-10-09 예고**: 무료 플랜은 **Flash-Lite만** 남고 Flash·Pro 접근이 사라지며,
  AI Plus도 Pro 접근을 잃는다(Flash-Lite+Flash만 유지) — 전체 모델 접근이 가능한
  가장 저렴한 등급이 AI Pro로 올라간다. → [[2026-10-01-google-gemini-free-tier-model-access-cut]]
- **2026-10-05**: "Skills"(재사용 커스텀 지시) 출시, Gems를 단계적으로 대체 — Workspace
  10/5·Gemini 앱 10/13 순차 도입, Gems는 11/17부터 설정 패널로 격하 →
  [[2026-10-05-gemini-skills-replace-gems]]
- **2026-10-16**: Google Meet에 Gemini+Workspace Studio 기반 **"회의 후속업무 루틴"**
  도입(10-05 롤아웃 시작) — 회의 종료화면에서 후속 이메일 초안·Tasks 액션아이템 등록을
  자동화. "Take notes for me" 활성화가 전제조건 → [[2026-10-16-google-meet-gemini-post-meeting-automation]]
- **2026-11-24**: **Gemini 4 Neon** 출시(LiveBench 선두권 주장, 가격 미확인) → [[2026-11-24-google-gemini-4-neon-launch]]. 같은 날 Workspace MCP 서버 8종 GA(Gmail 전송 불가) → [[2026-11-24-google-workspace-mcp-servers-ga]]
- **2026-11-11**: **Gemini Decisions API·Decision-1** 공개 — 닫힌 선택지(최대 255지선다·루브릭) 채점 전용 모델, 입력 $0.10/백만·150~250ms, 독립 평가는 경쟁 모델과 동률~소폭 열세 → [[2026-11-11-google-gemini-decisions-api]]
- **2026-10-28**: **Gemini 4 Carbon** 출시(Argon 이후 4주 만) — 독립평가
  Artificial Analysis Intelligence Index v5.0 1위(59점, Opus 5.5·GPT-6 Astra
  제침). 사이버보안 특화 성능(SEC-bench Pro 88.2%)·장시간 "지속형 에이전트" 설계,
  1차 공개는 "신뢰 사이버 방어자" 한정(Fairwind Program) →
  [[2026-10-28-google-deepmind-gemini-4-carbon-launch]]

## 출처

- https://blog.google/products/gemini/gemini-3/
- https://ai.google.dev/gemini-api/docs/changelog
- https://deepmind.google/models/gemini/
- https://blog.google/products-and-platforms/products/google-one/google-ai-subscriptions/
- https://blog.google/innovation-and-ai/products/gemini-app/gemini-spark-updates-june-2026/
- https://blog.google/innovation-and-ai/technology/ai/google-ai-updates-june-2026/
- https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/
- https://gemini.google/overview/agent/spark/
- https://gemini.google/subscriptions/
- https://gemini.google/release-notes/
- https://workspaceupdates.googleblog.com/2026/04/new-gemini-capabilities-in-google-docs-help-you-go-from-blank-page-to-brilliance.html
- https://techcrunch.com/2026/05/19/google-introduces-gemini-spark-a-24-7-agentic-assistant-with-gmail-integration/
- https://www.engadget.com/2176060/the-google-ai-ultra-plan-now-starts-at-100-a-month/
