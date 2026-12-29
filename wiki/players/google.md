---
type: player
date: 2026-07-07
tools: [gemini]
importance: high
uses: [ax]
source: https://blog.google/innovation-and-ai/technology/ai/google-ai-updates-june-2026/
---

# Google (Alphabet) — Gemini / DeepMind

## 개요

Alphabet 산하 Google은 자체 연구조직 **Google DeepMind**(CEO Demis Hassabis)가 개발하는 **Gemini** 모델 패밀리를 축으로, AI 사업을 소비자·기업·개발자 세 층위로 전개한다.

- **소비자**: Gemini 앱(채팅·Live·Deep Research·이미지/비디오 생성), 24/7 에이전트 [[2026-06-30-google-gemini-spark-macos-mcp|Gemini Spark]], 검색 AI Overviews. 구독은 AI Plus $4.99 / AI Pro $19.99 / AI Ultra $99.99~199.99(월).
- **기업**: Workspace 통합(Docs·Sheets·Gmail의 Gemini 기능), Google Cloud Vertex AI, Gemini Enterprise.
- **개발자**: Gemini API(Managed Agents, Computer Use, MCP 지원), 에이전트 개발 플랫폼 Antigravity. 상세 제품 현황은 [[gemini]] 허브 참조.

강점은 검색·Android·Workspace라는 초대형 배포 채널과 자체 TPU 인프라, 약점은 잦은 제품 통폐합으로 인한 신뢰 비용이다.

## 최근 2주 동향 (2026-06-23 ~ 07-07)

수확과 악재가 교차한 2주였다. 제품 면에서는 **Spark의 macOS 진출과 커스텀 MCP 지원**(6/30)으로 에이전트 경쟁의 선두권을 지켰고, Workspace에서는 **Sheets 수식 오류 원클릭 수정**(6/22~) 같은 체감형 통합을 확대했다. 반면 플래그십 **Gemini 3.5 Pro는 6/30 GA 목표까지 두 차례 연기**되어 7월 중순 출시로 밀렸고, **Shazeer(→OpenAI)·Jumper(→Anthropic) 등 핵심 연구자 연쇄 이탈**로 6/22 주가가 7% 급락하며 시총 약 $270B이 증발했다. 이탈은 이후에도 이어져, 7/13 기준 DeepMind 핵심 연구자 **Jonas Adler**(AI 코딩팀 리드)·**Alexander Pritzel**(사전학습 담당)도 추가로 Anthropic에 합류한 것으로 확인됐다. → [[2026-07-13-anthropic-hires-top-researchers]] 6/18 발효된 **Gemini CLI → Antigravity CLI 강제 전환**의 오픈소스 커뮤니티 반발도 이 기간 내내 이어졌다. 요약하면: 에이전트·Workspace 제품력은 확장 중이나, 플래그십 모델 일정과 연구 인재 유지에서 경쟁 압박이 뚜렷하다.

## 최근 동향 추가 (07-16)

플래그십 **Gemini 3.5 Pro가 세 번째로 연기**됐다 — Bloomberg·Reuters 보도로는 "코딩 성능이 내부 목표 미달"이 원인이며, 새 출시일은 미정. Alphabet 주가도 하락 반응을 보였다. 같은 날 Google은 리서치 도구 **NotebookLM을 "Gemini Notebook"으로 리브랜딩**하며 노트북 내 코드 실행·크로스플랫폼 동기화를 추가해, 플래그십 모델 지연 속에서도 응용 제품으로 존재감을 유지하려는 모습을 보였다. 같은 주 중국 Moonshot AI가 프론트엔드 코딩 벤치마크에서 Claude Fable 5를 앞서는 오픈웨이트 모델 Kimi K3를 공개해, Gemini 3.5 Pro의 지연이 상대적으로 더 부각되는 구도가 됐다.

## 최근 동향 추가 (07-20)

Bloomberg 보도로 Gemini 전용 추론칩 **"Frozen v2"** 개발이 알려졌다 — 모델 아키텍처 일부를
하드웨어에 직접 새겨 전력당 처리량을 최대 10배까지 높이는 것이 목표(2028년 출시 목표).
Google Cloud의 내부 컴퓨트 부족을 완화하려는 전략이며, 보도 직후 Alphabet 주가가 상승했다.
플래그십 모델(Gemini 3.5 Pro) 지연이 이어지는 가운데서도 인프라 경쟁력은 여전하다는 신호. → [[2026-07-20-google-frozen-v2-chip]]

## 최근 동향 추가 (07-29)

FT 보도로 **Google DeepMind가 AlphaFold(2024 노벨화학상) 전담 연구팀을 해체**한 사실이
확인됐다 — 지난 1년에 걸쳐 원 논문 저자 대부분이 재배치됐고, 핵심 연구자 John Jumper는
이미 6월 Anthropic으로 이동한 상태였다. 남은 인력은 Gemini 프로젝트나 자회사 Isomorphic
Labs로 흩어졌다. DeepMind 리서치 VP는 "9년간의 단일 난제 집중 전략이 진화했다"고 설명 —
Gemini를 여러 에이전트·특화 모델의 사령탑으로 삼는 조직 철학으로의 전환을 시사한다.
→ [[2026-07-29-google-deepmind-alphafold-team-dismantled]]

**7/30 — Gemini Robotics 2 공개**: 휴머노이드 로봇 전신(발끝~손끝)을 조율하고 여러 로봇이
동시 협업하도록 하는 3종 모델 패밀리(VLA·임베디드 추론 VLM·온디바이스 VLA) 발표. 새 로봇
기종에 몇 시간 만에 적응 가능하다고 주장, 카세트 삽입·전구 교체 등 정교한 조작 시연.
→ [[2026-07-31-google-gemini-robotics-2-launch]]

## 최근 동향 추가 (08-05)

**Demis Hassabis, CEO에서 물러나 회장으로 — Jeff Dean 등도 퇴사·"Discovery Loop" 창업**:
DeepMind 설립자 겸 2024 노벨화학상 수상자 Hassabis가 CEO직을 내려놓고 Google DeepMind
회장 겸 Alphabet 최고과학자로 이동, 일상 경영과 Gemini 로드맵은 최고 AI 아키텍트 Koray
Kavukcuoglu(SVP)가 승계했다. 소식통에 따르면 Hassabis는 1년 전부터 서서히 CEO 직무에서
손을 떼왔으며, 자회사 Isomorphic Labs(신약·신소재 발굴)에 더 집중하고 싶어했다는 설명.
27년 재직한 최고과학자 Jeff Dean도 함께 퇴사했는데, Sanjay Ghemawat·Oriol Vinyals·Quoc Le와
함께 머신러닝·과학연구 자동화를 목표로 한 별도 공익법인 "Discovery Loop"를 창업했다
(Alphabet이 창업 투자자로 참여, 클라우드 컴퓨트 제공). 발표 당일 Alphabet 주가 약 4~5%
하락 — [[2026-06-22-google-deepmind-talent-exodus]]·[[2026-07-29-google-deepmind-alphafold-team-dismantled]]로
이어져 온 DeepMind 인재 유출 흐름의 정점. → [[2026-08-05-google-deepmind-hassabis-steps-down]]

## 최근 동향 추가 (08-11)

**Gemini 앱, 월간 활성 사용자 10억 명 돌파**: Sundar Pichai가 X로 직접 발표 — Google
역사상 가장 빠르게 성장한 제품(28년 역사 중 14번째 10억 규모 서비스)이라고 자평했다.
2025-05 4억 → 2026-05 9억 → 2026-08 10억으로, 플래그십 모델(3.5 Pro) 지연에도 배포
채널(Android·검색·Workspace) 힘으로 사용자 기반을 빠르게 키웠다. ChatGPT는 이미
2026년 상반기 10억 MAU를 넘겼던 터라, 소비자 AI 앱 "빅2" 구도가 뚜렷해졌다. →
[[2026-08-11-google-gemini-1-billion-users]]

## 최근 동향 추가 (08-06, 08-18 반영)

**Gemini, 2026-09-04부터 Android·Wear OS 기본 음성비서를 전면 대체**: Google Assistant를
Gemini로 완전 교체하는 전환 시작일이 9/4로 공식 확정됐다(전환 후 되돌리기 불가). Android
폰·태블릿·Wear OS·지원 헤드폰·Android Auto가 대상이며, 차량 내장 Google Built-in만
예외. [[2026-08-11-google-gemini-1-billion-users|MAU 10억 돌파]]에 이어, 검색·Android
양대 배포 채널에서 Gemini를 기본값으로 만드는 전략이 완성 단계에 들어섰다. →
[[2026-08-06-google-gemini-replaces-assistant-android]]

## 최근 동향 추가 (09-24)

**Gemini 4, 포스트트레이닝 진입 공표**: 신임 SVP Koray Kavukcuoglu가 취임 후 첫
공개 석상(The Information AI Agenda Live Summit)에서 차세대 모델 Gemini 4가 이미
포스트트레이닝 초기 단계에 들어갔으며 연내 조기 버전 출시를 목표로 한다고 밝혔다.
Gemini 3.5 Pro가 세 차례 연기됐던 전례에 비춰 이례적으로 구체적인 단계 공개다. →
[[2026-09-24-google-deepmind-gemini-4-post-training]]

## 관련 업데이트

- [[2026-12-29-google-gemini-source-code-breach]] — 크리스마스 연휴 중 테스트 환경 침입으로 Gemini 4 Hydrogen·Carbon 소스코드 유출, 고객·학습 데이터는 무관 (high)
- [[2026-12-18-google-gemini-helium-launch]] — 효율형 모델 Gemini Helium 출시, 신설 Gemini Agent의 기본 모델 (medium)
- [[2026-10-08-google-gemini-universal-agent-launch]] — "Gemini at Work 2026"에서 채팅·업무위임·코딩을 통합한 유니버설 에이전트 공개, Gemini Code Assist 유료판은 단종(Antigravity로 이관) (high)
- [[2026-10-08-trump-genesis-mission-compute-pledges]] — Genesis Mission 확장에 Google $150M 공약(Nvidia·AMD·OpenAI·Anthropic 등과 공동) (medium)
- [[2026-09-24-google-deepmind-gemini-4-post-training]] — Gemini 4 포스트트레이닝 진입, Kavukcuoglu 취임 후 첫 로드맵 공개 (medium)
- [[2026-08-06-google-gemini-replaces-assistant-android]] — 2026-09-04부터 Android·Wear OS 기본 음성비서 Gemini로 전면 교체 확정 (high)
- [[2026-08-11-google-gemini-1-billion-users]] — Gemini 앱 월간 활성 사용자 10억 명 돌파, 소비자 AI 앱 빅2 구도 (high)
- [[2026-08-05-google-deepmind-hassabis-steps-down]] — Demis Hassabis CEO→회장 이동, Jeff Dean 등 퇴사·Discovery Loop 창업, Koray Kavukcuoglu 승계 (high)
- [[2026-07-31-google-gemini-robotics-2-launch]] — 로봇 전신 제어 모델 Gemini Robotics 2 공개, 3종 모델·다중 로봇 협업 (medium)
- [[2026-07-29-google-deepmind-alphafold-team-dismantled]] — 노벨상 수상 AlphaFold 전담팀 해체, Jumper Anthropic 이적 재확인 (high)
- [[2026-07-20-google-frozen-v2-chip]] — Gemini 전용 추론칩 "Frozen v2", 전력당 최대 10배 효율 (medium)
- [[2026-07-01-google-gemini-3-5-pro-rollout-delay]] — Gemini 3.5 Pro 재연기, 07-16 세 번째 연기 확인(코딩 성능 미달) (high)
- [[2026-07-16-google-notebooklm-gemini-notebook-rebrand]] — NotebookLM → Gemini Notebook 리브랜딩, 코드 실행 추가 (medium)
- [[2026-06-30-google-gemini-spark-macos-mcp]] — Spark macOS 베타 + 커스텀 MCP·연동 앱 확대 (high)
- [[2026-06-22-google-deepmind-talent-exodus]] — DeepMind 인재 이탈, Alphabet 시총 $270B 증발 (high)
- [[2026-06-22-google-gemini-sheets-formula-fix]] — Sheets 수식 오류 원클릭 수정 (medium)
- [[2026-06-18-google-antigravity-cli-transition]] — Gemini CLI 종료·Antigravity 전환과 반발 (medium)

## 출처

- https://blog.google/innovation-and-ai/technology/ai/google-ai-updates-june-2026/
- https://deepmind.google/blog/
- https://gemini.google/subscriptions/
- https://www.cnbc.com/2026/06/22/alphabet-goog-stock-ai-departures.html
