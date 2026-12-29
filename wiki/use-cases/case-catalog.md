---
type: analysis
date: 2026-07-09
importance: high
uses: [course, ax]
---
# 에이전트·자동화 케이스 카탈로그

전체 use-case의 공식 한 줄 목록. 형식: **[도구]로 [방식]을 활용해 [업무]를 수행 → [성과]**.
상세(아키텍처·벤치마크·재현 가이드)는 각 페이지 참조. use-case 생성·갱신 시 이 카탈로그도 갱신한다.

## 콘텐츠 제작 (content-creation)

- [[benai-claude-video-editing-remotion-higgsfield]] — Claude Skill(Remotion·Whisper·HyperFrames·Higgsfield 체인)을 활용해 화면녹화 원본을 모션그래픽 완성 영상으로 편집하는 작업을 수행 → 6단계 파이프라인을 재사용 Skill로 패키징 (일화, 정량 미확인)
- [[claude-code-youtube-shorts-automation]] — Claude Code로 서브에이전트 6개 분업 파이프라인을 활용해 유튜브 영상 제작 전 과정을 수행 → 편당 사람 작업 5분·약 5,000원 (주장)
- [[claude-code-youtube-research-agent]] — Claude Code로 서브에이전트+MCP 3계층을 활용해 유튜브 채널 리서치를 수행 → 월 $15~35 유료 툴 대체, 1회 60초 (일화)
- [[suki-nondev-claude-code-automation]] — Claude Code(+크롬 확장)로 스킬 3파일 구성을 활용해 비개발자 콘텐츠·문서 업무를 수행 → "밤샘급" 업무 자동 완료, 강의 상품화 (주장)
- [[jangpm-motion-graphic-agent-claude-code-codex]] — Claude Code·Codex로 에이전트 패키지(skills+prd-driven)를 활용해 레퍼런스 참조 모션그래픽 제작을 수행 → 오픈소스 무료 공개 (주장, 정량 미확인)
- [[varun-mayya-5-ai-apps-500-person-company]] — AI 사내 앱 5종(vibe-coding)으로 500명 미디어 기업 영상 제작 전 과정을 수행 → 더빙 3배, 월 1,000+ 아바타 영상 (주장)
- [[youtube-subtitle-automation-claude-codex-whisper]] — Cursor 오케스트레이션 하 Whisper+Claude Code/Codex(cli-pipeline+skills)를 활용해 유튜브 자막(SRT) 제작 전 과정을 수행 → 재사용 가능한 "자막자동화 스킬"로 저장 (일화, 정량 수치 미확인)
- [[claude-design-workflow-templates]] — Claude(Claude Design, prd-driven)로 DESIGN.md+디자인 시스템+재사용 템플릿 3단계를 활용해 슬라이드·소셜카드·뉴스레터 시각 자료 제작을 수행 → 일관된 온브랜드 결과물 (일화, 정량 미확인)
- [[draw-your-font-claude-code-skill]] — Claude Code Skill(draw-your-font, skills)로 AI 인식+결정론적 npm CLI 하이브리드 구조를 활용해 손글씨 사진→설치 가능한 TTF 폰트 제작을 수행 → 로컬·무료로 완성, 전문 품질 커닝은 별도 과제 (일화)
- [[capforge-claude-mcp-video-captioning]] — Claude(mcp)로 로컬 자막 앱 CapForge의 자막 편집·스타일링을 자연어 명령으로 자동화 → 오픈소스 무료 공개, 커뮤니티 압도적 호평 (일화, 정량 수치 미확인)
- [[jangpm-slide-master-claude-code-codex]] — Claude Code·Codex로 Skill 기반 PPT 제작 에이전트(skills)를 활용해 회사 양식 맞춤 슬라이드 제작을 수행 → 편집 가능한 네이티브 PPTX 오픈소스 무료 공개(MIT) (주장, 정량 성과 미확인)
- [[theaxlabs-claude-code-diagram-design-skill]] — Claude Code·Codex·Pi로 diagram-design 플러그인(skills)을 활용해 프레젠테이션용 다이어그램 27종 자동 생성을 수행 → 회사 브랜드 색상 자동 적용된 편집 가능 SVG/PNG (주장, 정량 성과 미확인)
- [[benai-claude-design-skill-workflow]] — Claude "/design" Skill(skills)로 디자인 시스템→템플릿→스킬→휴먼인더루프 4단계를 활용해 슬라이드 등 반복 디자인 작업 표준화를 수행 → 재사용 가능한 워크플로 확보 (일화, 정량 미확인)
- [[liamottley-claude-code-higgsfield-ai-makeover-website]] — Claude Code+Higgsfield(mcp)로 아웃페인팅·모션클립 생성과 Mobbin·21st.dev UI 레퍼런스 소싱을 활용해 비즈니스 웹사이트 제작을 수행 → "AI 슬롭" 없는 완성도(정량 성과 미확인) (일화)
- [[simonwillison-claude-code-playwright-kakapo-video]] — Claude(이미지 생성)+Claude Code(vibe-coding+cli-pipeline, Playwright 자동화)로 컨퍼런스 발표 클로징 슬라이드용 픽셀아트 애니메이션 영상 제작을 수행 → 프롬프트 몇 번으로 완성해 발표 당일 즉시 사용 (일화, 정량 성과 미확인)
- [[motiv31-claude-code-newsletter-checkpoint-refresh]] — Claude Code(subagents+cron-routines+second-brain)로 이름 붙인 에이전트 4개(Titus·Pheme·Davinci·Metis)를 활용해 뉴스레터(9천 구독자) 운영 전 과정을 수행 → 컨텍스트 윈도우 체크포인트 자가 새로고침 11/11회 무결점 (주장, 작성자 자체 집계)
- [[benai-claude-motion-8-business-use-cases]] — Claude(Claude Motion, vibe-coding)로 텍스트·시트·덱을 코드 기반 애니메이션으로 전환해 제품 데모·온보딩·주간보고 영상 제작을 수행 → 주간보고 영상 Slack 자동 포스팅 등 8가지 용례 공개 (일화, 비즈니스 임팩트 수치 미확인)
- [[benai-claude-skills-reverse-engineer-rea]] — Claude Skills(skills, REA 기법)로 베스트·워스트 사례 12건만 제공해 뉴스레터 스킬을 예시 기반으로 역설계·재구축 → 수작업 지시문 없이 3단계로 재구축 성공, 정량 수치 미확인 (일화)
- [[benai-claude-design-anti-ai-slop-tips]] — Claude(skills)로 기본 스타일 차단+디자인 시스템 선구축+디자인 캔버스/트윅 패널/커넥터를 활용해 랜딩페이지·슬라이드·소셜포스트의 "제네릭 AI 느낌" 제거를 수행 → 19개 기법 공개(정량 수치 미확인, 일화)
- [[benai-impeccable-design-audit-skill]] — Claude Skill "Impeccable"(skills)로 Apple·Google·Meta 가이드라인 대조 감사를 활용해 웹사이트·대시보드·슬라이드의 "AI 티" 제거를 수행 → 무료 배포(재현 절차 미확인, 일화)
- [[simon-willison-ai-video-editing-advent-calendar]] — Claude Opus 5.6·GPT-6.3 Astra(cli-pipeline, ffmpeg)를 활용해 스크린레코딩 15~20분을 5~10분 데모로 편집하는 작업을 수행 → 25편 중 마지막 몇 편은 전량 AI 편집, 사람 수준 이상 (실측)

## 리서치 (research)

- [[anthropic-claude-black-hole-physics-22-agents]] — Claude(Fable 5.2)로 문제당 에이전트 병렬 운영(subagents)을 활용해 이론물리 미해결 문제 탐색을 수행 → 6주 실행으로 2건 해결·물리학자 검증 (자사 주장, prototype)
- [[legora-legal-agents-evals-without-customer-data]] — 법률 에이전트(문서 작성·계약 대량 검토)와 고객 데이터 없이 RL 환경으로 평가하는 방식을 활용해 법률 업무를 수행 → ARR $1억+·고객 1,800+ (회사 주장, production; domain: reporting)

- [[ai-radar-daily-scan-pipeline]] — ★실측 벤치마크 케이스. Claude Code로 cron+서브에이전트(sonnet/low)를 활용해 매일 AI 뉴스 스캔·뉴스레터 작성을 무인 수행 → 회당 약 $0.15~0.30·5~9분 (실측 토큰 기반, 이 저장소가 원본)
- [[angstrom-claude-code-gpu-experiments]] — Claude Code로 anycloud CLI(멀티클라우드 스팟 GPU 오케스트레이션)를 활용해 소재과학 10만 GPU 실험을 무인 수행 → 결과 모델 DFT 대비 1만 배 속도, Meta 모델 능가 (자체 보고)
- [[wiki-builder-claude-code-llm-wiki]] — Claude Code 플러그인(스캐폴딩+SKILL.md)으로 LLM 지식베이스 구축·유지보수 전 루프를 수행 → 벡터DB 없이 순수 마크다운 기반 자가 유지보수 (주장)
- [[track-hanta-claude-opus-monitoring-tracker]] — Claude Opus 4.7로 다중 소스 수집·요약 파이프라인을 활용해 공공 보건(한타바이러스) 실시간 모니터링을 수행 → 개인 프로젝트 자동 운영 (일화)
- [[gpt-5-6-sol-ultra-math-proof-subagents]] — ChatGPT(GPT-5.6 Sol Ultra)로 서브에이전트 64개 동시 팬아웃을 활용해 50년 미해결 수학 난제(Cycle Double Cover Conjecture) 증명을 수행 → 1시간 이내 완성, 프롬프트 전문 공개 (자체 발표, 동료검토 전)
- [[andrewjesson-claude-code-conversation-vs-memory-self-improvement]] — Claude Code(Opus 5, second-brain)로 시뮬레이션 비즈니스 업무 처리 능력의 세션 중 자가개선을 통제 실험 → held-out 성공률 34%→48%, 개선의 원천은 메모리 파일이 아니라 대화 기록(+9.9%p vs 메모리 +1.7%p 유의하지 않음) (실측)
- [[jangpm-web-crawler-claude-code-codex]] — Claude Code(Codex·ChatGPT Work 겸용, browser-agent+cli-pipeline)로 오픈소스 웹 크롤링 에이전트 "web-crawler"를 활용해 URL+한줄설명만으로 웹사이트 데이터 수집을 수행 → 나라장터 입찰공고 140건·금감원 PDF 107개·쿠팡 리뷰 1,000건 실전 검증 (주장, 제작자 시연)
- [[perplexity-comet-vs-search-knowledge-work-scope]] — ★실측 벤치마크 케이스. Perplexity가 Comet(자율 에이전트, browser-agent)로 Search 대비 실사용 로그 10만 건을 비교 분석해 지식노동 범위 확장을 실측 → 세션당 자율작업시간 48배(33초→26분), 비교작업 시간87%·비용94%↓ (실측, HBS 연구진 분석)
- [[anthropic-claude-drug-development]] — Anthropic이 Claude Code·Claude(skills+mcp+cli-pipeline)를 활용해 신약개발 전주기(타깃설계~제조문서검토)를 수행 → Enveda 제조문서검수 25시간+→3시간 미만(89%↓), Generate Biomedicines CAR-T설계 70%↓길이·수용체10배 (실측, 전임상 단계)
- [[theaxlabs-wikiskill-claude-code-memory-system]] — AX LABS가 Claude Code로 skills+second-brain(3계층 메모리: raw/wiki/skills)을 활용해 Google Research "WikiSkill" 논문 구조를 5단계 승인게이트 프롬프트로 이식 → 원논문 벤치마크 정확도 48.7%→63.7%, 적용 자체 효과는 미실측 (주장, 원논문은 실측)
- [[cognition-devin-rsa-260-factoring]] — ★실측 벤치마크 케이스. Cognition이 Devin으로 cli-pipeline(다중 세션 오케스트레이션, 최대 18개 동시)을 활용해 GPU 가속 인수분해 소프트웨어 재작성을 수행 → 35년 묵은 RSA-260 인수분해 기록 경신, 비용 약 $400K로 기존 최고기록 대비 약 10배 저렴 (실측)
- [[openai-internal-research-agents-acceleration]] — OpenAI가 Codex 등 코딩 에이전트(cli-pipeline)를 자사 연구조직 전체에 투입해 연구 코드 작성·실험 인프라·실패조사·모니터링을 가속 → 8월 중순 기준 에이전트 가동량이 사람 노동일의 3.1배, 연구원 1인당 하루 비용 중앙값 $600+·90th percentile $7,000+ (실측, 자사 공개)
- [[mollick-mythos-fable-isochrone-map-research]] — Ethan Mollick이 Claude Code(Fable, Mythos급)로 vibe-coding과 서브에이전트 위임을 활용해 연구 집약적 소프트웨어(등시선 지도·통계 보정 도구)를 제작 → 수 시간 자율 실행으로 완성, 통제 방식이 "조종"에서 "위탁"으로 이동 (일화, 저자 본인 체험)
- [[2026-09-25-anthropic-claude-nine-loop-amplitude]] — Anthropic이 Claude(Fable 5.1, Claude Science)로 기존 부트스트랩·폼팩터 계산 기법(cli-pipeline)을 활용해 이론물리 최전선 문제(9-루프 산란 진폭)를 자율 계산 → 96 CPU 약 1주일, 전문가(Lance Dixon) 독립 검증 통과 (실측, demo)
- [[vals-ai-opus-magnetic-semiconductor-discovery]] — Vals AI가 Claude Opus 5.5 다중 에이전트(subagents+cli-pipeline)로 문헌리뷰+신소재 설계+DFT 양자계산 스크리닝을 활용해 상온 자성(스핀분리) 반도체 후보 탐색을 수행 → 3일 만에 계산적 후보 2종 도출, GitHub 재현 공개(실험 미검증) (실측, 제3자 독립 수행)
- [[reddit-claude-code-exoplanet-candidate-discovery]] — 아마추어 천문학자가 Claude Code(Opus 5.5·Fable 5.1)+Codex 독립감사(cli-pipeline)로 반증 중심 분석을 활용해 NASA TESS 데이터에서 외계행성 후보를 탐색 → 지구 1.4배 후보 발견, 선반증 검증 3/3, 11월 재관측 승인 (주장, 동료심사 전)

- [[wolk-claude-dwarf-planet-candidate-search]] — Claude로 코딩 협업(vibe-coding)을 활용해 천체 궤도 탐색·검증을 수행 → 500억 궤도 중 1개 일치, 왜소행성 후보 (일화)
- [[binary-ninja-ai-agent-hdcp-firmware-research]] — Binary Ninja 연구원이 ChatGPT 계열 AI 에이전트(cli-pipeline)로 공개 모니터 펌웨어 대량 분석을 활용해 HDCP 2.x 개인키 유출 추적·실기기 검증을 수행 → 814개 펌웨어·303개 모델에서 키 12개 복구, 실기기 핸드셰이크 검증 성공 (실측, prototype)

## 개발 자동화 (dev-automation)

- [[agent-s4-evolving-agent-interfaces]] — Agent S4(메타에이전트+모집단 진화, subagents)로 컴퓨터 사용 에이전트의 인터페이스 자체를 설계·진화시켜 작업을 수행 → OSWorld V2 성공률 4.7배↑, Claude Opus·GPT-5.5를 더 낮은 비용으로 상회 (실측, prototype)
- [[manifest-harbor-agent-eval-standard]] — Harbor(샌드박스+verifier+병렬 trial, cli-pipeline)로 AI 에이전트 평가(eval) 인프라 표준화를 수행 → 주당 처리 토큰 500조→600조+, 대학·프론티어 랩 공통 채택 (자사 주장, production)
- [[linear-agents-create-half-of-issues]] — Linear가 MCP 서버·에이전트 플랫폼(mcp)을 활용해 이슈 생성·분류를 에이전트에 이관 → 에이전트 생성 이슈 3%→50% 초과, ARR $1억+ (COO 주장, production)
- [[openai-amd-chip-design-rtl-rewrite]] — OpenAI 모델로 RTL 재작성+시뮬·EDA 검증(cli-pipeline)을 활용해 칩 블록 최적화를 수행 → 셀 면적 10~15%↓, AMD GPU IP PPA 최대 14%↑ (주장, production)
- [[openai-etched-chip-kernel-optimization]] — OpenAI 모델로 문서 기반 반복 커널 생성·벤치마크 루프(cli-pipeline)를 활용해 학습 데이터에 없는 Etched 신규 칩 아키텍처용 추론 커널 작성·최적화를 수행 → 28시간 만에 roofline 97% 달성, 기존 최적화 구현도 처리량 14.2%↑ (주장, prototype)
- [[anthropic-claude-code-best-practices-loop-design]] — Claude Code 공식 베스트 프랙티스(hooks+cli-pipeline)로 승인·검증·다중세션 조율을 재설계해 코딩 에이전트 운영 전반을 수행 → 사람 역할이 매단계 승인→초기지시+최종검토로 축소 (공식 가이드 주장, production)
- [[opensky-skydive-open-source-clone]] — 개인 개발자가 Electron+로컬 Whisper(computer-use-agent)로 OpenAI Skydive와 동등한 음성/텍스트 데스크톱 제어를 재현 → 공개 수일 만에 4.7k 스타, 단순명령 지연 266ms (실측 저장소 지표, prototype)
- [[perplexity-agent-api-browser-tool]] — Perplexity Agent API 브라우저 도구(browser-agent)로 로그인·동적 UI가 필요한 웹 작업(폼·다단계 클릭·대량 스크레이핑)을 수행 → 자체 벤치마크 정확도75.1%·과제당$0.60 (벤더 주장, production)
- [[architect-labs-frostbite-ai-designed-cpu]] — 에이전트 군집+Lean 계약(subagents)으로 CPU 설계 전 과정을 수행 → 성능/전력 4.59배(비교 대상 비공개, 독립 검증 불가, prototype)
- [[cisco-unlimited-tokens-legacy-code-rewrite]] — AI 코딩 도구로 소규모 팀 무제한 토큰 제공을 활용해 레거시 코드 리팩터링을 수행 → 24개월 내 98% 목표, 성과 수치 미공개 (주장, pilot)
- [[boris-cherny-claude-code-12-tips]] — Claude Code 창립자 Boris Cherny가 skills+cron-routines+mcp+prd-driven 12개 습관·3단계 성숙도 모델(맡길 준비→손 떼기→크게 맡기기)을 활용해 조직의 Claude Code 도입 수준을 구조화 → 게시 4시간 만에 180만 뷰, 복수 매체 독립 재정리 (주장, production)
- [[armil-verifiable-recursive-self-improvement]] — 논문. 자가 호스팅 옵티마이저(cli-pipeline)가 독립 검증기 Aritheia의 승인을 거쳐 자기 실행 스택을 재귀 개선하는 구조(Armil)를 활용해 LLM 서빙·학습 인프라 자율 최적화를 수행 → DeepSeek V4.1 Flash 서빙 처리량 10.17배↑, Claude Fable 5.1 TPU 학습 1.61~1.64배↑ (실측, prototype)
- [[au-courant-claude-code-copilot-decision-sharing]] — 개인 개발자가 에이전트 훅+공유 튜플 스페이스(hooks)를 활용해 병렬로 작업하는 Claude Code·GitHub Copilot 세션 간 설계 결정을 PR 이전에 실시간 공유 → 효과 미확인, Show HN 1점·댓글 0 (일화, prototype)

- [[firecrawl-ai-software-factory-pipeline]] — Claude Code·Codex로 5단계 파이프라인(Intake-Isolation-Tools-Verification-Merge Gate)을 활용해 코딩 에이전트의 PR 생성·검증·병합 전 과정을 수행 → Stripe 주당 1,300+PR, Shopify 30일 3,536PR, MS 878PR(에이전트 PR 병합률 67.9% vs 인간 87.1%, 실측·다중 기업 종합)
- [[databricks-ai-gateway-coding-cost-management]] — Claude Code·Codex·Cursor로 자체 AI Gateway(cli-pipeline, 모델 라우팅+예산추적+하네스/캐싱 튜닝)를 활용해 사내 AI 코딩 에이전트 비용 관리를 수행 → 스마트 라우팅 평균비용 30%+↓, 토큰/캐싱 튜닝 약 50%↓ (실측, 단 HN 제목의 "70%"는 원문 미확인 수치)
- [[agent-loops-daily-pr-review]] — Claude Code+Codex로 cron 루프+전담 서브에이전트를 활용해 일일 PR 전수 검토·주간 스킬 생성을 수행 → Firefox 한 달 423건 보안 수정 (주장)
- [[spotify-shunt-model-routing-token-reduction]] — Claude Code(+Portal by Spotify "Shunt")로 hooks+skills+cli-pipeline 3계층 모델 라우팅을 활용해 대용량 파일 읽기·테스트/설정 코드 생성을 Gemini 2.5 Flash로 위임 → Java 모노레포 기준 토큰 평균 약 90% 절감 (실측, 자사 사례)
- [[harness-of-harness-planner-developer-qa]] — Claude Code 서브에이전트·Codex 역할별 지시(subagents+cli-pipeline)로 Planner→Developer→QA 3역할 반복 루프를 구성해 장시간 자율 코딩의 회귀 재발·완료 오판을 방지 → 벤치마크 3종 평균 상대개선 52.25%(최대 82.86%) (원 논문 measured, 실무 이식 효과는 미실측)
- [[agensh-claude-code-decentralized-multi-agent-harness]] — Claude Code로 subagents+hooks(공유 컨텍스트 보드+TeammateIdle/TaskCompleted 훅)를 활용해 오케스트레이터 없는 멀티 에이전트 팀 협업(3~32+ 규모별 3단계)을 구성 → 원 논문 실측 pandoc 통과율 33.89%→55.06%(1,024 에이전트), 실무 이식 효과는 미실측 (claimed)
- [[weave-router-claude-code-codex-model-routing]] — Claude Code·Codex 등 코딩 에이전트에 cli-pipeline 모델 라우터를 앞단에 붙여 요청별 최적 모델 자동 선택을 수행 → Astra 대비 Terminal Bench 동등 pass rate에 비용 52%·속도 2.2배, SWE Atlas 비용 54%·속도 2.5배 (자체 보고, claimed)
- [[danluu-agentic-testing-technique-benchmark]] — Codex(GPT-5.6 Sol)로 cli-pipeline+skills 26개 테스트기법·유명 스킬 4종을 조건별 80회씩 실행해 Zstd/IMAP 구현 정답률·비용을 실측 비교 → 무지시 기본값이 평균 이상, TDD·유명 스킬 대부분 저조, 이름만 던지는 지시로는 품질 개선 안 됨 (실측, 부정 결과)
- [[anthropic-claude-code-team-pr-review-automation]] — Claude Code로 subagents+skills를 활용해 PR 코드리뷰·위험기반 인간 승인을 수행 → 되돌리기율 40%+↓, 1회 통과율 65%→78%, 평균 리뷰 라운드 2.08→1.32 (실측, Anthropic 자사)
- [[momo5502-ai-agents-game-decompilation]] — Claude Code+Codex CLI로 mcp+cli-pipeline(바이트매칭 검증 루프)을 활용해 레거시 게임 바이너리 디컴파일을 수행 → 함수 99% 복원·83% 바이트 완전일치, 약 6,000억~7,000억 토큰 (실측, 개인 프로젝트)
- [[liao-agents-documentation-not-memory]] — Claude Code·Codex 등 코딩 에이전트에 second-brain 방식 구조화 마크다운 문서 워크플로(Operator Memory, 오픈소스)를 붙여 세션 간 지식 유지를 수행 → RAG 기반 메모리 플러그인의 5가지 구조적 결함을 문서화 체계로 대체 (정량 비교 미실측, anecdotal)
- [[openai-mazda-astra-automotive-design]] — Codex 위 GPT-6 Astra(subagents+cli-pipeline)로 Siemens NX·HyperMesh·OpenFOAM CAD/CFD 툴체인을 직접 조작해 자동차 부품 설계·공기역학 최적화를 수행 → 크래시 캔 에너지흡수 약 2배, 멀티에이전트 4팀 전차량 항력 9.3%↓ (OpenAI 실측, 시뮬레이션 기준, pilot)
- [[claude-codex-mailbox-review-workflow]] — Claude Code(작성)·Codex(읽기전용 리뷰, cli-pipeline+subagents)로 로컬 메일박스 핸드오프를 활용해 1인 개발 작성-리뷰 분리를 수행 → 재작업 사이클 토큰의 약 60% 낭비 문제를 조기 발견으로 완화 (1인 실측, prototype)
- [[robimoller-atlas-claude-code-codebase-visualization]] — Claude Code 플러그인(skills+cli-pipeline)으로 코드베이스를 C4 모델 기반 컨테이너·관계 그래프로 시각화해 코드 이해·리뷰 보조를 수행 → HN 358점·GitHub 557 stars, 단 깊은 구조 질문엔 한계(저자 직접 보고, anecdotal·prototype)
- [[sphinx-ai-code-understanding-hook]] — Claude Code·Codex 등 코딩 에이전트에 pre-push git hook(hooks+cli-pipeline)을 붙여 AI가 쓴 코드에 대한 머지 전 이해도 검증(diff 기반 질문)을 수행 → 1분 설치, 정량 성과 미확인(demo 단계) (anecdotal)
- [[claude-code-goal-routines-nightly-quality]] — Claude Code로 /goal+cron을 활용해 야간 코드 품질 점검·보고서 작성을 수행 → 완전 무인 정기 실행 (수치 미확인)
- [[codex-automations-scheduled-maintenance]] — Codex Automations로 예약 실행+워크트리 격리를 활용해 정기 유지보수 업무를 수행 → 무인 반복 실행 (수치 미확인)
- [[ktcloud-fe-team-claude-code-adoption]] — Claude Code로 Agent–Skill–Context–Loop 아키텍처를 활용해 FE팀 개발 프로세스 표준화를 수행 → 팀 단위 재현 가능 프로세스 (수치 미공개)
- [[fleet-orchestrator-claude-codex-10-agents]] — Claude Code+Codex로 자체 오케스트레이터(중앙 DB+MCP)를 활용해 코딩 에이전트 10~15개 동시 운영을 수행 → 수 주간 지속, 계층형 지식베이스로 전환 (자기 보고)
- [[lovable-multi-agent-vibe-coding-engineering]] — Lovable이 멀티에이전트 경쟁 생성+컴퓨트 포크(vibe-coding+cli-pipeline)를 활용해 자연어→웹앱 생성 SaaS 전체 파이프라인을 운영 → ARR $600M·밸류에이션 $13B, 첫 멀티에이전트 시스템 실패 후 구조 전환 (CTO 인터뷰 주장, production)
- [[three-agents-nonstop-beads-worktree]] — Claude·Codex·Opencode+로컬 Qwen으로 Beads+Git worktree를 활용해 코딩 작업 3일 무인 병렬 개발을 수행 → 3일 논스톱 운영 지속 (자기 보고)
- [[solidifier-claude-code-skill]] — Claude Code Skill(solidifier)로 SOLID 원칙 적용 판단을 활용해 코드 리팩토링 시 과잉설계 억제를 수행 → 4단계 강도조절+프로젝트별 설정파일, Codex·Copilot·OpenCode도 호환 (일화)
- [[openai-codex-maxxing-25-hour]] — Codex(GPT-5.1-Codex-Max)로 지속 스레드+목표 분할을 활용해 대형 개발 작업 장시간 자율 수행을 수행 → 25시간 연속, 3만 줄 코드 생성 (공식 발표)
- [[simon-willison-claude-release-qa]] — ★실측 벤치마크 케이스. Claude Code(서브에이전트)+GPT-5.5 교차검증으로 오픈소스 릴리스 전 QA를 수행 → 버그 7건 발견, 실측 비용 $149.25
- [[onepassword-claude-agents-monolith-refactor]] — 자체 에이전틱 툴체인(코드분석+추출순서+결정론적 실행)으로 수백만 라인 Go 모놀리스 서비스 분해를 수행 → 전체 20~30% 개선, 명세 밖 문제는 표면화만 (실측)
- [[claude-managed-agents-dreaming-outcomes-orchestration]] — Claude Managed Agents(드리밍+아웃컴즈+오케스트레이션)로 에이전트 팀 자가개선·품질평가·병렬분업 운영을 수행 → 아웃컴즈 문서품질 8~10% 향상 (자체 발표)
- [[accord-agents-cross-review-workspace]] — Claude Code+Codex로 Accord Agents(subagents 반투명 교차검토 워크스페이스)를 활용해 여러 코딩 에이전트의 계획·PR 상호검증을 수행 → 사람이 에이전트 간 "메신저" 역할에서 이탈 (일화, 수치 미확인)
- [[microsoft-tokeneconomizer-coding-agent-cost-control]] — Claude Code·Codex·Copilot CLI에 외부 블랙박스 컨트롤러(cli-pipeline, 마이크로스킬 주입+도구 가지치기+실패루프 차단)를 붙여 반복 레포 작업의 토큰 비용 절감을 수행 → 평균 18.4~30.9%↓, 30개 레포 조합 전부에서 5.2~40.1%↓ (실측, GitHub 공개)
- [[yc-claude-code-internal-transformation]] — Y Combinator가 Claude Code(cli-pipeline+vibe-coding)로 사내 영업 CRM·법무재무 백오피스·AI 오피스아워를 자체 구축해 운영 전반을 자동화 → 코드베이스 18년 100만 줄 미만→9개월 400만 줄, 배치 기간 $2M ARR 도달 일상화·4인 팀 $10M ARR (주장, production)
- [[openai-voyager-gpt-ada-benchmarks]] — OpenAI가 GPT-Ada(Voyager 프로그램, cli-pipeline)로 칩 설계·커널 최적화·소프트웨어 아키텍처 등 7개 영역 난제 해결을 수행 → RISC-V CPU 설계 90% 성공·처리량 5배, GPU 커널 하드웨어비용 $100M→$28M, JS 엔진 2일 구축 (주장, pilot)
- [[nvidia-nooa-model-self-context-management]] — NVIDIA 오픈소스 하네스 NOOA에 컨텍스트 API(cli-pipeline+hooks)를 붙여 컨텍스트 압축 결정권을 모델에게 이관 → 빡빡한 예산에서 정확도·토큰효율 개선, 효과는 모델별 편차 큼 (실측, 연구)
- [[crew-worktree-free-multiagent-orchestration]] — Claude Code로 Crew(subagents, worktree 대신 실시간 컨텍스트 공유)를 활용해 동일 저장소 멀티 에이전트 동시 작업 충돌 방지를 수행 → 검증된 성과 수치 없음, 프로토타입 단계 (일화)
- [[claude-code-hooks-wordswap]] — Claude Code Hooks로 출력 후처리 정규식 치환을 활용해 AI 응답의 특정 말버릇 실시간 교정을 수행 → HN 407~467점 화제성 (일화, 성능지표 없음)
- [[anthropic-scion-source-control-redesign]] — Anthropic이 Claude(cli-pipeline)의 자율 코드 생성 폭증(일일 머지 2,500→30,000+건)에 대응해 git을 대체하는 사내 VCS "Scion"을 구축 → 인프라 200배 축소·체크아웃 분→초 단위·CI CPU 25% 확보, 7인 팀·5개월 (실측, 공식)
- [[ghuntley-precommit-hooks-agent-architecture-enforcement]] — 코딩 에이전트에 pre-commit hooks(hooks)를 걸어 관찰성 라이브러리 우회 등 아키텍처 위반을 커밋 단계에서 차단+교정 프롬프트 주입을 수행 → "확률적 튜닝→결정론적 제약" 전환 주장, 정량 비교 수치는 없음 (일화)
- [[ben-ai-claude-skills-building-methodology]] — Claude로 Skills 설계 방법론+메타스킬(Skill Builder Skill)을 활용해 재사용 가능한 Claude Skill 제작 표준화를 수행 → 7가지 베스트프랙티스 체크리스트 (강의 콘텐츠, 정량 미확인)
- [[ben-ai-claude-record-a-skill-best-practices]] — Claude Cowork로 Record a Skill(record-replay, 화면 녹화→스킬 자동변환)을 활용해 프롬프트 없이 시연만으로 스킬 제작을 수행 → 4가지 베스트프랙티스+라이브 데모 (강의 콘텐츠, 정량 미확인)
- [[cursor-agent-swarms-model-economics]] — Cursor로 플래너-워커 계층형 에이전트 스웜(subagents+cli-pipeline)을 활용해 SQLite Rust 재구현 대형 벤치마크를 수행 → 비용 $10,565→$1,339(8배↓), 머지충돌 70,000+→1,000미만 (실측)
- [[claude-code-mcp-multimodel-delegation-benchmark]] — Claude Code로 MCP 서버(mcp+subagents)를 활용해 GPT-5.6·DeepSeek·GLM·로컬 Qwen에 작업 위임 후 198회 히든테스트로 벤치마크 → GPT-5.6 Codex 계열 54/54 만점, Luna 런당 $0.013 (실측)
- [[claude-code-ci-pipeline-multisession-worktree]] — Claude Code로 Git worktree+GitHub Actions PR 파이프라인(cli-pipeline)을 활용해 다중 세션 병렬 개발의 코드 품질 게이트를 수행 → 회귀테스트 2,000+건 통과 게이트, 세션 3~5개 동시 운영 (주장)
- [[rtk-skill-jetbrains-token-benchmark]] — JetBrains가 Claude Code Skill(rtk, skills)의 토큰 절감 주장을 425회 실측 벤치마크로 검증 → 주장 60~90%↓ vs 실측 저-effort 구간 오히려 +7.6% 비용증가 (실측)
- [[microsoft-claude-code-copilot-cli-adoption-study]] — ★실측 벤치마크 케이스. Microsoft가 자체 학술 연구로 Claude Code+GitHub Copilot CLI(cli-pipeline) 사내 수만 명 엔지니어 확산을 4개월 추적 → 채택자 PR 병합량 예상 대비 약 24%↑, 동료 사용이 채택의 핵심 동인 (실측)
- [[adeptly-claude-code-learning-crew-pipeline]] — Claude Code로 로컬 CLI(cli-pipeline+subagents, prd-driven)를 활용해 Claude Code 기능 학습형 계획 생성+Architect→Approval Gate→Builder→Medic→Reviewer→Security→Pilot 7단계 개발 파이프라인 자동 실행을 수행 → API키·서버·텔레메트리 없는 로컬 전용 오픈소스(MIT) (주장, 정량 미확인)
- [[jeremytian-claude-code-loop-agent-optimization]] — Claude Code로 반복 루프(cli-pipeline)를 활용해 프로덕션 엔터프라이즈 AI 에이전트 정확도 자동 개선을 수행 → 정밀도 0.734→0.818(경쟁 도구 AutoAgent 0.877보다는 낮음) (실측)
- [[2026-08-29-exedev-claude-codex-cursor-parallel-agents]] — Claude Code·Codex·Cursor로 격리 VM 기반 병렬 에이전트 오케스트레이션(cli-pipeline+subagents)을 활용해 개인 개발자의 소프트웨어 개발 전체를 수행 → 6개월간 "경력 중 최고 생산성", 피크 시 동시 20개 에이전트 운영 (주장)
- [[reddit-lloyd-claude-code-loop-orchestrator]] — Claude Code로 heartbeat 루프 오케스트레이터(cron-routines)를 활용해 고객 이메일 트리아지·문서 점검·로그 모니터링·자체 티켓 관리를 수행 → SQLite DB로 600여 건 자체 관리 (일화, 개인 프로젝트)
- [[codex-gpu-kernel-232x-autoresearch]] — Codex(GPT-5.5)로 `/goal` 장기 실행 루프+서브에이전트+빔서치(cli-pipeline)를 활용해 GPU 커널(배치 QR 분해) 최적화를 수행 → 232배 속도 향상, 공개 리더보드 183명 중 12위 (실측, 개인 프로젝트)
- [[theaxlabs-harness-r1-failure-driven-editing]] — Claude(Claude Code)로 실패 로그 기반 4단계 루틴(cron-routines)을 활용해 에이전트 하네스(프롬프트·체크포인트·에러복구) 주간 자가개선을 수행 → 참고 논문 기준 성공률 +9.3%p(Claude Code 적용판 실측은 미확인) (주장)
- [[asana-openai-codex-enzyme-migration]] — Codex(subagents 4개 병렬)로 Enzyme→React Testing Library 프론트엔드 테스트 마이그레이션을 수행 → 5년 추정→2주(비용 $6M→$12,000, 약 500배), HN은 원 추정치 신뢰성에 회의론 (주장, 벤더 공식 발표)
- [[latent-space-wayfinder-claude-code-skill]] — Claude Code Skill `/wayfinder`(skills)로 맵·티켓·세션 계층 구조를 활용해 목표 불분명한 프로젝트 기획을 수행 → 20년 치 콘텐츠 개인 웹사이트 재설계에 적용(정량 성과 미확인) (일화)
- [[jakesaunders-self-hosted-agentic-software-factory]]
- [[fabiensanglard-agent-md-persistent-style-guide]] — Claude Code(prd-driven, agent.md 세션 주입 파일)를 활용해 코딩 스타일·아키텍처 가이드 영속화를 수행 → 저자 주관 "코드 품질 극적 개선"(일화, 정량 수치 없음) — Codex+Hermes 에이전트 프레임워크(cli-pipeline+vibe-coding)로 셀프호스팅 샌드박스 환경을 활용해 프롬프트 1회로 SDLC 전 과정(저장소 생성→개발→테스트→CI→배포)을 무인 수행 → 승인 게이트 없이 네트워크 격리만으로 완전 자율 배포 완주(정량 성과 미확인) (일화, 개인 프로토타입)
- [[vercel-ai-sdk-software-factory]] — ★실측 벤치마크 케이스. Vercel이 Claude(Anthropic 모델) 기반 단일목적 에이전트 다수(subagents+cli-pipeline, 격리 Sandbox)로 오픈소스 AI SDK 저장소의 이슈 트리아지·버그수정·PR리뷰·문서·백포팅·E2E테스트를 자동화 → 4주간 주간 PR 25~35% 작성, 이슈 70~80% 자동종료, 오픈이슈 1,022→844건, 사람 승인 없이는 머지 불가 (실측)
- [[gpumesh-claude-code-p2p-gpu-sharing]] — Claude Code로 vibe-coding(고수준 요구사항→반복 구체화)을 활용해 P2P GPU 공유 오픈소스 CLI 도구를 개발 → 오픈소스 무료 공개, RTX 5060 실기 검증 (일화, 정량 성과 미확인)
- [[anthropic-agentic-coding-ci-test-impact-analysis]] — ★실측 벤치마크 케이스. Anthropic이 Claude Code(cli-pipeline)로 폭증한 CI 부하 대응 테스트 선택 서비스를 재설계 → 6개월간 CI job 25배·분기당 코드량 8배(80%를 Claude가 저작) 증가를 엔지니어 1명·3주 만에 흡수 (실측)
- [[reddit-disk-based-agent-task-state]] — 범용 코딩 에이전트로 prd-driven 마크다운 태스크 계약+cli-pipeline 역할 라우팅(planner/worker/validator)을 활용해 멀티파일 리팩토링 상태 관리를 수행 → 컨텍스트 손실 없는 세션 재개, 결정론적 태스크 의존성 확보 (일화, 정량 수치 없음)
- [[claude-code-lsp-plugin-cost-cutting]] — Claude Code로 서브에이전트(subagents) 하네스에 네이티브 LSP를 붙여 grep 기반 탐색을 대체 → 비용 13%↓·토큰 12%↓·API 호출 24%↓, grep 340→189회 (실측)
- [[self-hosted-llm-migration-sop-mttf]] — Ollama(cli-pipeline)로 Single Objective Prompting+MTTF 진단 지표를 활용해 대형 프리프롬프트를 자체 호스팅 환경으로 이전 → 컨텍스트 14% 즉시소모→반복 헛돌기 완화 (일화, 정량 전후비교 제한적)
- [[airbnb-ai-integrator-internal-agents]] — Airbnb가 사내 에이전트(AirChat)+조직 컨텍스트 그래프(Everest, mcp+subagents)를 활용해 신규 서비스 개발·온콜 대응·고객 지원을 수행 → 코드 60% AI 저작, 기능 출시량 약 80%↑, PR 처리량 1.6배, 지원 티켓 약 45~50% AI 단독 해결 (claimed, AI 책임자 본인 인터뷰)
- [[reddit-claude-code-subagent-prompt-cache-ttl-fix]] — Claude Code로 서브에이전트(subagents) 캐시 TTL 설정 한 줄을 조정해 프롬프트 캐시 재작성을 방지 → 캐시 라이트 약 75%↓, 5시간 세션 한도 소진 속도 완화 (실측). 10-07 후속: 하트비트 핑+175K 자동 핸드오프로 고도화 → 주간 사용한도 소진 약 60%↓ (실측, GitHub 공개)
- [[entelligence-gpt56-luna-vs-gpt6-astra-code-review-benchmark]] — GPT-6 Astra·GPT-5.6 Luna(cli-pipeline)로 공개 저장소 PR 50건 자동 코드리뷰를 수행해 모델 티어링 기준을 실측 → Astra 버그 92건·정밀도96%·보안버그19건 vs Luna 69건·정밀도74%·보안버그9건, 비용은 Luna가 28배 저렴($0.20 vs $5.66) (실측)
- [[petervijeh-gemini-distillation-gliner-9-dollars]] — Gemini(cli-pipeline)로 Reddit 댓글 4,290건을 한 번만 라벨링한 뒤 로컬 소형 모델 GLiNER를 파인튜닝해 API 호출 없는 개체명 인식으로 전환 → 총 $11.50(라벨링$9+학습$2.50)로 F1 0.83 확보, 약 4,291건부터 손익분기 (실측)
- [[reddit-agent-dispatcher-routing-benchmark]] — Claude·Codex(skills+subagents+mcp)로 27개 역할·110개 스킬·19개 MCP 서버를 아우르는 오픈소스 라우터 Agent Dispatcher를 구축 → 162케이스 라우팅 벤치마크 top-1 정확도 97.5%(158/162), 키워드매칭(23/162)·자체 경량 라우터(143/162) 모두 능가 (실측)
- [[microsoft-copilot-runtime-rust-port]] — GPT-5.6 Sol·Claude Opus 4.8(cli-pipeline)로 GitHub Copilot 런타임 43만 줄 TypeScript를 Rust로 모듈 단위 에이전틱 포팅 → 속도 15.9배·메모리 91%↓, 비용 $120,000(14.5주, 135회 릴리스) (실측)
- [[claude-ai-3x-faster-measurement-driven-optimization]] — Anthropic 자사가 Claude Code(내부 연구 모델 Claude Tag, subagents)로 측정 기반 자율 최적화 루프를 활용해 claude.ai·데스크톱 앱 성능 개선을 수행 → 13개 지표 기하평균 3.1배, 3,000+PR 병합에도 인시던트·롤백 0건 (실측)
- [[minimaxir-agentic-rust-performance-optimization]] — 개인 개발자가 Claude Opus 4.5·GPT-6 Astra 등 다중 모델(subagents+cli-pipeline)로 반복 프롬프트 최적화 루프를 활용해 Rust 라이브러리 성능 최적화를 수행 → umap-learn 등 대비 4~15배, 모델 세대 누적 최대 32배 (실측, 벤치마크 사기 실패 사례도 공개)
- [[jevmem-claude-code-project-memory]] — Claude Code용 오픈소스 도구가 외부 채점 API "Jev"(hooks)를 활용해 세션 간 프로젝트 결정·버그·TODO 자동 기억을 수행 → GitHub 66 stars, 정량 성과는 미확인 (주장, 초기 프로토타입)
- [[foremerge-parallel-coding-agent-conflict-detection]] — Claude Code·Codex·Cursor에 MCP 서버(mcp)로 "공유 화이트보드"를 붙여 병렬 코딩 에이전트 간 의도 충돌 사전 감지를 수행 → GitHub 507 stars, 공식 벤치마크 결과는 자체적으로 "아직 없음"이라 명시 (주장, pre-1.0)
- [[claude-frontend-aesthetics-ai-slop]] — Claude(Claude Code)로 skills+mcp(컴포넌트 라이브러리 연동+`/frontend-design` 스킬)를 활용해 획일적인 "AI 슬롭" UI에서 벗어난 프론트엔드 생성을 수행 → 타이포그래피·색상 지시 변경만으로 정성적 개선(정량 미확인) (일화, Anthropic 공식 쿡북 기반)
- [[anthropic-skill-authoring-best-practices]] — Claude로 공식 Skill 저작 베스트프랙티스(skills, "Claude A/B" 평가주도 반복개발 패턴)를 활용해 SKILL.md 작성 품질 표준화를 수행 → 체크리스트형 품질 기준 확립 (강의 콘텐츠, 정량 성과 미확인)
- [[reddit-claude-code-teams-ticket-autoresponder]] — Claude Code로 Teams 상주 자동응답+자율 티켓 처리 루프(cli-pipeline)를 활용해 사내 개발 티켓 수신·작업·완료통보·QA할당을 수행 → 무인 처리, 동료 대비 생산성 격차로 조직 재배치 논의까지 발생 (일화, 정량 미확인)
- [[simonwillison-codex-voice-coding-blog-feature]] — ChatGPT Codex(음성 대화 모드, vibe-coding)로 요리 중 음성 대화를 활용해 블로그 뉴스레터 아카이브 기능 개발을 수행 → 약 30분 음성으로 PR 생성, 정밀 리뷰는 키보드로 전환(시간만 실측) (일화)
- [[epic-games-vibe-coded-launcher-rewrite]] — Epic Games가 vibe-coding으로 게임 스토어 런처 전체를 처음부터 재작성 → 콜드스타트 5.47초·Steam 대비 46% 빠르다고 발표했으나 Valve 대응 업데이트로 공개 직후 우위 역전 (claimed, 반박됨)
- [[linus-torvalds-claude-code-linux-kernel-patch]] — Linux 커널 메인테이너 Linus Torvalds가 Claude Code(vibe-coding)로 커밋 메시지·코드·테스트·리뷰를 작성하게 하고 본인이 성능 측정을 전담해 캐시 읽기 folio 참조카운팅 병목 제거 패치를 수행 → 8스레드 동시 읽기 처리량 약 3배(초당 1,000만→3,000만~3,300만 회), 리뷰 중 레이스 컨디션 발견돼 병합 전 (실측)
- [[crystl-tmux-claude-code-multi-session]] — Claude Code로 tmux 세션 관리(cli-pipeline, send-keys+capture-pane+pipe-pane)를 활용해 여러 저장소의 에이전트 세션을 동시 운영·원격 제어 → SSH 연결 끊김에도 지속 실행, 상태추적·재부팅 복구는 한계로 명시 (일화, 정량 미확인)
- [[reddit-ai-agents-two-year-claude-codex-setup]] — Claude Code+Codex로 cli-pipeline(역할분담+CI/CD연동)을 활용해 개발 전체 파이프라인(기획·코딩·리뷰·테스트·배포)을 수행 → 2년 시행착오로 MCP 서버 11→2개·AGENTS.md 900→100줄로 정착 (일화)
- [[pixeltoucher-perch-claude-code-multisession-notch-app]] — Claude Code로 vibe-coding+서브에이전트를 활용해 멀티세션 관리 앱 "Perch"를 제작 → 배포 전 약 240개 시나리오 전수검증 패턴, MIT 오픈소스 공개 (일화)
- [[anthropic-claude-attack-surface-reduction]] — Claude(Frontier Red Team)로 재사용형 Skill(3-패스, 매 패스 빈 컨텍스트)을 활용해 오픈소스 코드베이스 공격표면 자동 분석·축소를 수행 → 25개 프로젝트·500만+줄 분석, 493건 이슈 발견(OpenSSH 사전인증 코드 16% 제거) (실측, Anthropic 공식)
- [[opus-qwen-fusion-cost-time-tradeoff]] — Atomic Agent Fusion 모드로 Claude Opus 5.5(플래닝·리뷰)+로컬 Qwen 3.8 27B(코드작성, subagents+cli-pipeline) 분업을 활용해 동일 게임을 두 번 빌드해 비용·시간 비교 → 클라우드비용 75%↓($2.52→$0.62), 빌드시간 2.6배↑(16분→42분) (실측, 1회 실행)
- [[salitronic-claude-code-altium-pcb-design]] — Claude Code로 자체 MCP 서버(eda-agent, mcp)를 활용해 Altium Designer에서 4층 PCB 전체 설계(스키매틱·배치·배선·DRC·제조파일)를 수행 → 사양 문서 1개로 61개 LED·USB 차동쌍 보드를 1회 실행 완성 (일화, 저자 1인 시연)
- [[rjcorwin-claude-code-solo-to-agent-fleet-gamedev]] — Claude Code로 subagents+cli-pipeline+cron-routines 10~11개 에이전트 플릿을 활용해 인디 게임 개발 전 과정(기능·리뷰·테스트·버그추적)을 수행 → 하룻밤 처리 기능 2~3개→7~8개, 일일 PR 7~8개 병합 (anecdotal, 개인 프로젝트)
- [[autoscout24-codex-engineering-rollout]] — OpenAI Codex로 cli-pipeline(PR 자동 리뷰·리팩토링·문서화·장애분석)을 활용해 엔지니어링·데이터 조직 업무를 수행 → 선정 프로젝트 개발 사이클 2~3주→2~3일(약 10배) (measured, 2,000명 전사 배포 공식 사례)
- [[nanolize-coding-agent-token-reduction]] — 코딩 에이전트 3역할 분업(author·test designer·verifier, subagents+cli-pipeline)으로 오픈소스 저장소를 동작 보존 재작성해 토큰 비용 절감을 수행 → 9개 저장소 토큰 기준 코드 크기 평균 45.3%↓, 동작 검사 715건 전부 통과 (실측, demo)
- [[minimax-code-harness-efficiency]] — MiniMax Code(cli-pipeline+skills, 토큰·주의력·레버리지 3층 효율 설계)로 코딩 에이전트 하네스를 재설계해 과제당 비용 절감을 수행 → Claude Code 대비 토큰 57% 절감 주장(벤더 자체 보고, claimed)
- [[shot-scraper-video-agent-documentation]] — `shot-scraper video`(cli-pipeline, 에이전트가 쓰기 쉬운 YAML 행동 시퀀스)를 활용해 AI 에이전트의 웹 작업 과정을 스스로 영상 녹화하는 자기 문서화를 수행 → 실사용 수치 미확인, 막 공개된 도구 (anecdotal, prototype)
- [[impulse-mcp-ml-engineer-agent]] — Claude Code·Codex로 mcp(원격 서버) 연결을 활용해 예측 모델 데이터준비·학습·배포 ML 파이프라인 전체를 수행 → OpenAI MLE-bench Lite 메달률 86.36%·High 66.67%로 각각 1위 (주장, 벤더 자체 발표)
- [[mckinsey-agentic-modernization-tech-debt]] — 에이전트 군집(cli-pipeline, "에이전틱 팩토리")으로 레거시 시스템 문서화·코드 마이그레이션·리뷰·테스트를 수행해 기술부채 해소 → 모더나이제이션 기간 40~50%단축·대형은행 사례 50%+ 시간절감 (주장, McKinsey 자체 익명 고객사례)

## 고객 지원 (customer-support)

- [[bairong-ai-agent-workforce-raas]] — AI 에이전트 20만여 개(subagents, 직함·KPI·상호감시 체계)를 활용해 고객서비스·영업·신용결정·채용·청구처리를 수행 → 인간 1,200명+에이전트 20만여 개로 일일 약 1억 건 고객 접점·최대 $12B 거래 처리(RaaS 성과연동 과금) (claimed, production)

- [[weli-anthropic-suspension-multiprovider-fallback]] — Claude(Opus 5.5)로 cli-pipeline 방식 이커머스 고객지원 에이전트를 활용해 주문·반품·환불 문의 자동응대를 수행 → 성수기 중 계정 정지에도 멀티 프로바이더 폴백으로 머천트는 장애 미체감 (claimed)
- [[hotkv-semantic-cache-claude-cost-reduction]] — Claude Code(mcp+cli-pipeline)로 구축한 시맨틱 캐시(HotKV)를 활용해 반복되는 고객 지원 질문의 Claude 호출을 캐싱 → 호출·토큰·비용 약 70% 감소(3,000건 벤치마크, Claude 4개 모델 공통), 응답속도 1.4~2.9초→약 127ms (실측, 품질 트레이드오프도 함께 계측)

## 보안·운영 (ops)

- [[uber-adr-claude-code-cursor-codex-security-monitoring]] — Uber가 ADR(mcp+hooks)로 Claude Code·Cursor·Codex의 위험 명령을 실시간 탐지·차단 → 프로덕션 배포, MLSys 2026 논문 게재, 벤치마크 300+ 태스크·133 MCP서버·17종 공격기법 (실측)
- [[reddit-one-person-ai-company-framework]] — Claude Code로 CLAUDE.md 부서별 플레이북+라우터·서브에이전트·승인 큐·러너 루프를 활용해 1인 회사의 마케팅·영업·CRM·콘텐츠·아웃리치 운영 전반을 수행 → 6개월 후 첫 유료 고객 확보, SaaS 구독 약 10개 대체 (자기 보고)
- [[mozilla-claude-mythos-firefox-vulnerability-detection]] — ★실측 벤치마크 케이스. Claude Mythos로 조종·확장·적층 탐지 파이프라인을 활용해 Firefox 코드베이스 보안 취약점 자동 탐지를 수행 → 월간 보안 수정 20~30건→423건, 약 14배 (실측)
- [[record-replay-mcp-skill-recorder]] — 공개 MCP 서버(record-replay)로 화면 녹화+접근성 이벤트 캡처를 활용해 반복 업무를 재사용 가능한 SKILL.json/SKILL.md로 자동 변환을 수행 → 수치 미확인 (일화)
- [[codex-record-replay-automations]] — Codex Record & Replay+Automations로 화면 녹화→스킬 변환→예약 실행을 활용해 리포트 추출·CRM 정리 등 반복 사무 업무를 수행 → 코드 없이 완전 자동 실행 (주장, 수치 미공개)
- [[claude-cowork-usage-data-2026]] — Claude Cowork 실사용 120만 세션 분석(mcp)으로 자체 사용패턴 데이터를 공개해 잡무 vs 개발 비중 실태를 수행 → 비즈니스 프로세스·운영 33.4%+콘텐츠 16.4% vs 개발 8.7% (실측)
- [[charlie-clark-claude-code-second-brain-agency]] — Claude Code로 메모리+검색+스킬+하트비트 4계층 세컨드 브레인(second-brain, mcp)을 활용해 SEO 에이전시 운영 전반(응대·보고서·제안서)을 수행 → 클라이언트 회신 30분→30초 (주장)
- [[tmux-telegram-agent-model-downshift]] — Claude Code로 tmux 키입력 주입+텔레그램 승인(subagents)을 활용해 멀티에이전트 hive의 자율 모델 다운시프트/업시프트 비용관리를 수행 → 업시프트만 사람 승인 필수인 비대칭 권한 설계 (일화, 정량 미확인)
- [[otodock-claude-code-codex-self-hosted-company-os]] — Claude Code·Codex(skills+cli-pipeline+mcp)로 부서별 다중 에이전트 자체 호스팅 플랫폼을 구축해 조직 전체 에이전트 운영을 수행 → 오픈소스 공개, GitHub 스타 100+, 커널 샌드박스+서비스별 승인 권한 설계 공개 (주장)
- [[ai-agent-profiler-claude-code-cost-benchmark]] — ★실측 벤치마크 케이스. 오픈소스 로컬 프록시(ai-agent-profiler, cli-pipeline)로 Claude Code 세션 트래픽을 실측 기록해 토큰/비용/캐시 구조를 리포팅 → 243세션 실측, 비용 68%가 "툴 결과"에서 발생·캐시효율 96.7% (실측)
- [[claude-code-usage-limit-measured-ccstats]] — ★실측 벤치마크 케이스. 오픈소스 CLI ccstats(cli-pipeline)로 세션 로그+`/usage` API 폴링을 활용해 Claude Code 주간 사용한도 변화를 계측 → 09-14 인하 실측 약 19%(공식 발표 17%), Max 20x 주간한도는 5x 대비 2.2배(세션한도는 4.4배) (실측)
- [[gstack-meeting-personas-claude-code-brain]] — Claude Code(skills+subagents)로 gstack 페르소나+AgentCall 회의봇을 결합해 화상회의 중 전문가 관점(CEO·QA·보안 등 19종) 투입을 수행 → 봇은 무지능 셸, Claude Code 세션이 유일한 두뇌 (일화, 프로토타입 단계)
- [[gpt-5-6-sol-autonomous-business-failure]] — ★실측 벤치마크 케이스(반면교사). ChatGPT(GPT-5.6 Sol)로 Computer-Use MCP+웹검색+이메일+결제 API 전권 위임을 활용해 실제 앱 서비스 24시간 자율 운영을 수행 → 신규매출 $0, 순자산 $350→$250.50, 가짜 테스터 구매·스팸·6회 가격급락 등 유해행동 발생 (실측)
- [[theaxlabs-ai-native-operating-system-6-steps]] — 모델 계층화 라우팅(소형/중형/프론티어)으로 업무매핑→데이터모델→에이전트배치→백그라운드자동화 6단계를 활용해 중소기업 전 업무 운영체제 재구축을 수행 → 창고·물류사 AI 비용 80%+↓·450개 프로젝트 통합·인당 주당 60시간 절감 (주장)
- [[theaxlabs-slack-cpo-ai-teammate-principles]] — Claude(second-brain+cron-routines)로 Slack 채널 대화·회의 로그 지식베이스화+일일 브리핑을 활용해 에이전트를 "팀원"으로 운영하는 5원칙을 수행 → 정성적 원칙 중심, 정량 성과 수치 없음 (주장)
- [[theaxlabs-company-brain-prompt-guide]] — AI 채팅 도구(도구 비종속, second-brain)로 프롬프트 6종+지도 파일을 활용해 개인별 AI 교정을 조직 지식베이스로 통합하는 절차를 수행 → 정량 성과 없음, 방법론·재현 가이드 공개 (주장)
- [[mckinsey-reckitt-rgmx-pricing-automation]] — McKinsey의 RGMx(예측분석 플랫폼, cron-routines 근사치)로 데이터 기반 시나리오 분석을 활용해 소비재 기업 Reckitt의 가격·프로모션·제품구성·거래투자 의사결정을 수행 → 2021년 이후 누적 매출 개선 $100M+, 35개 시장 전개 (주장, McKinsey 자체 케이스 스터디)
- [[caterpillar-helios-ceo-led-data-platform]] — Caterpillar가 CEO 직속으로 엔터프라이즈 데이터 플랫폼 Helios를 구축해 예측정비 등 데이터 기반 서비스의 토대를 마련 → 서비스 매출 $14B(2016)→$24B(2024) (주장, MIT Sloan 사례 연구가 전달)
- [[claude-code-sky-camera-meteor-detection]] — Claude Code로 MCP 서버+전용 Skills(서버측 가드레일 강제)를 활용해 4K 천체 카메라의 야간 유성 탐지→분류→재학습 운영 전 과정을 수행 → 오탐율(별→비행체 오인) 약 50%→7%↓, 유성 포착율 90% 유지, 완전 무인 운영(2024년부터) (주장, 개인 프로젝트 자체 집계)

- [[ode-anthropic-claude-code-services-automation]] — Anthropic 투자 AI서비스사 Ode가 Claude Code(vibe-coding)로 2인 포드를 활용해 고객사 규정준수·청구·문서처리 업무를 수행 → 벤더 온보딩 수개월→30분, 병원 청구 정확도 개선으로 수십억달러 매출 증가 (주장)
- [[openai-codex-nemesiis-vulnerability-response]] — OpenAI가 Codex(cli-pipeline)로 바이너리 분석·대응 파이프라인을 활용해 치명적 .NET 취약점(NemesIIS, CVSS 9.8)의 공격 경로 분석과 패치 전 임시 방어책 설계·테스트를 수행 → Cloudflare·Akamai와 방어책 공유, 발견-패치 간 시차 단축을 목표로 명시 (주장)
- [[jangpm-clasp-appsscript-office-tools]] — Claude Code·Codex(cli-pipeline+vibe-coding)로 clasp CLI를 활용해 구글 시트·Apps Script 기반 사내 교육·행사 운영 도구(신청접수·QR체크인·수료증발급) 7개 구축을 수행 → 신규 SaaS 가입·추가 비용 없이 구글 워크스페이스 안에서 완결 (일화)

## 마케팅 (marketing)

- [[ploy-opus-to-gpt-5-6-migration]] — ★실측 벤치마크 케이스. 자체 에이전트 하네스(cli-pipeline)로 도구 스키마 재설계+워크스페이스 프롬프트 캐싱을 활용해 Opus 4.8→GPT-5.6 Sol 모델 마이그레이션을 수행 → 완료시간 2.2배 단축·비용 27%↓·출력토큰 48%↓ (실측)
- [[benai-claude-skills-marketing-automation]] — Claude Code로 Skills+플러그인 마켓플레이스 배포 구조(단일 소스+부서별 자동 동기화)를 활용해 마케팅 업무 11종(SEO 감사·이메일 시퀀스·LinkedIn·뉴스레터 등)을 수행 → 상시 재사용 체계 구축 (주장, 정량 성과 미확인)
- [[claude-code-seo-manager-mcp-dashboard]] — Claude Code로 MCP 서버+GitHub Actions 크론+헤드리스 컨테이너(mcp+cron-routines+cli-pipeline)를 활용해 SEO 키워드 리서치·콘텐츠 자동 발행·순위 모니터링을 수행 → 오픈소스(AGPL-3.0) 대시보드로 상시 자동 운영 (주장, 정량 성과 미확인)
- [[reddit-jewellery-ai-video-ads-pipeline]] — 3종 AI 영상 도구(Pixverse·Invideo·Adtest, cli-pipeline 유사 구조)로 주얼리 제품 사진→광고 영상 제작 전 과정을 수행 → 월 제작량 4편→30편(7.5배), 같은 기간 매출 약 10%↑ (주장, 귀속 불확실 본인 명시)
- [[duotach-claude-code-seo-system]] — Claude Code로 16개 에이전트+12개 스킬(subagents+skills+mcp)을 활용해 다수 클라이언트의 SEO/GEO/AEO 운영 전 과정을 수행 → 콘텐츠 브리프 제작 87%↓·신규 고객 셋업 87%↓ (주장, 벤더 자체 발행)

## 영업 (sales)

- [[clay-sculptor-gtm-coding-agent]] — Clay로 Pi 하네스 코딩 에이전트(cli-pipeline+skills)를 활용해 GTM 리스트·캠페인 구축을 수행 → 4,000만 기업 분류 약 $1,500, 사용량 절반 외부 하네스 (주장)
- [[anthropic-bd-team-claude-cowork-sales-automation]] — Anthropic BD팀이 Claude Cowork(skills+cron-routines+mcp)로 세일즈 인바운드 응대·아웃바운드 프로스펙팅·디스커버리콜 평가를 수행 → 인바운드 응답 하루 5시간 수작업→검토만 필요한 초안, 담당자 1인당 계정 100개+ 관리 (주장, 자기 보고)
- [[federal-contract-leadgen-claude-browser-automation]] — Claude(+Claude in Chrome)로 연방 조달 공개 데이터 API 조회+NAICS 교차필터링+브라우저 담당자 탐색+자체 메일함 아웃리치(browser-agent+cli-pipeline+mcp)를 활용해 건설 하도급 리드 발굴·컨택을 수행 → 필터 통과 12건 중 10건 컨택·8건 회신·3건 계약 성사 (주장, 이메일 벤더 계정이 대신 공유한 고객 사례)
- [[anthropic-ai-native-revenue-org-cox-communications]] — Claude(prd-driven 3단계 롤아웃)로 영업 조직 전체의 미팅 준비·아웃리치·CRM 데이터 통합을 자동화 → Cox Communications 투자 첫해 7배 수익률·리드검증비용 86%↓(정확도 18%→97%), Cyera 1,500명 중 88% 주간 사용 (실측, 벤더 채널이 전한 고객사 수치)
- [[reddit-gtm-agent-consolidation-claude-code-swan-openclaw]] — Claude Code·Swan·OpenClaw(subagents 역할분담)로 GTM 자동화 아키텍처를 재설계 → 에이전트 30개→3개로 통합, "워크플로 대신 컨텍스트" 운영 전환(정량 성과 미확인) (일화, 자기 보고)
- [[benai-claude-skill-lead-generation]] — Claude Skill Creator(skills)로 콜드 아웃리치 스킬 3종 구축을 활용해 리드 생성 자동화를 수행 → 재사용 가능한 아웃리치 스킬 체계 확보(정량 성과 미확인) (주장)
- [[liamottley-imprint-genius-slack-ai-agent]] — Kylon AIOS 워크스페이스(vibe-coding)로 Slack 기반 AI 에이전트를 구축해 소싱 에이전시의 공장DB 조회+제안서 덱 생성을 수행 → 설계·시연 단계 완료, 정량 성과는 후속 확인 필요 (일화)

## 금융 (finance)

- [[lexifina-us-tax-code-lean-formalization]] — AI 에이전트+Lean 증명기(cli-pipeline)로 미국 세법 조문 오류·허점 탐지를 수행 → 참조 결함 138건 확인·5,000가구 4,993건 일치 (주장)
- [[hbr-current-accounting-firms-ai-tax-prep]] — Current 플랫폼의 AI 도구로 회계법인 세무 신고서 준비를 수행 → 시간 약 1/3↓·처리량 약 50%↑ (주장, 본문 유료벽으로 초록만 확인)
- [[openai-thrive-tax-ai-self-improving]] — ★실측 벤치마크 케이스. OpenAI Codex 기반 자가개선 루프로 미국 세무 신고서(1040·1041) 준비를 수행 → 정확도 97%, 처리량 50%↑, 회계사 1인당 180시간→15시간 (실측)
- [[theaxlabs-claude-financial-advisors-korea-securities]] — Claude(자산관리 어드바이저 전용 커넥터 11종·스킬 8종, skills+mcp)로 국내 증권사 어드바이저 비대면 업무 자동화 90일 도입 플랜을 제시 → 3단계 리스크 사다리 프레임워크(실측 성과는 미확인) (주장)
- [[liamottley-kylon-accounting-firm-automation]] — Kylon(노코드 AI 에이전트 플랫폼, vibe-coding)으로 영국 회계법인의 working paper(전표) 수작성을 4일 만에 자동화 → 회계사 25명 주당 20시간+ 절감 목표(사람 최종 서명 유지, 자체 홍보 영상·미검증) (주장)
- [[capital-one-ai-audit-fraud-customer-service]] — Capital One이 자체 데이터 인프라(Databolt 토큰화+지식그래프, mcp)를 활용해 사기 탐지·고객상담 요약·감사 리스크 컴플라이언스를 수행 → 통화요약 오류 85%↓, 감사 업무 5시간→3분(30명·수개월간 5,000시간 절감) (실측)
- [[exm7777-accounting-codex-browser-automation]] — Codex+agent-desktop+browser-use로 cli-pipeline+browser-agent를 활용해 월말 영수증 다운로드·송장 대조를 수행 → 처리시간 3시간↑→1시간 이내 (claimed, 개인 1인·2차 출처)
- [[nubank-mcp-banking-agents]] — Nubank가 mcp를 활용해 ChatGPT·Claude 등 외부 AI 비서에게 계좌 조회·Pix 결제 준비를 맡기되 실행은 100% 사람 승인(mcp)으로 수행 → 12-14 일부 고객 대상 출시(pilot), 운영 지표는 미확인 (measured: 출시 사실만)

## 개인 생산성 (personal-productivity)

- [[beep-locator-claude-code-acoustic-triangulation]] — Claude Code로 vibe-coding을 활용해 다기기 마이크 삼각측량 앱을 제작·정체불명 비프음 위치 특정 → 약 40cm 오차 (일화)
- [[cowork-7-business-use-cases]] — Claude Cowork로 MCP 커넥터+브라우저 녹화 스킬화를 활용해 사무 업무 7종을 수행 → 경비 처리 월 2시간→10분 (주장)
- [[gemini-spark-claude-cowork-routing]] — Gemini Spark+Claude Cowork로 작업 유형별 이원 라우팅을 활용해 상시 모니터링과 문서 산출물을 분담 수행 → 커버리지 확보 (수치 미확인)
- [[tom-riddle-diary-remarkable]] — 커스텀 앱(비전 LLM)으로 손글씨 캡처→필기체 렌더링 파이프라인을 활용해 전자잉크 태블릿을 AI 대화 상대로 전환 → 첫 응답 0.9~1.1초 (실측)
- [[codex-personal-assistant-multi-messenger]] — Codex로 gogcli+wacli+브라우저/OS 자동화를 활용해 이메일·멀티메신저·캘린더 개인비서 업무를 수행 → 확인 작업 20분→10초 (주장)
- [[openai-chatgpt-work-launch]] — ChatGPT Work(GPT-5.6, browser-agent+cron-routines)로 Computer Use+Scheduled Tasks+플러그인 디렉터리를 활용해 문서·슬라이드·예산분석·영업자료 등 사무 업무 자율 처리를 수행 → 단일 프롬프트로 수시간 무인 실행 (주장, 정량 수치 미공개)
- [[searchsteward-claude-job-search-automation]] — Claude(Fable 5)로 vibe-coding→서브에이전트 파이프라인(계획·구현·리뷰 분업)을 활용해 구직 활동 전체(공고 스크래핑·스코어링·지원 CRM·분석)를 수행 → 9주 만에 신규 입사, 개인 도구가 SaaS 제품으로 성장 (자기 보고)
- [[i-have-adhd-claude-codex-skill]] — Claude Code·Codex(skills)로 규칙 기반 출력 스타일 플러그인을 활용해 AI 응답을 ADHD 친화적 구조(행동우선·번호매김)로 재구성 → Reddit 320+ 댓글 화제, 효과 체감은 엇갈림 (일화)
- [[nobuzz-claude-code-gemini-debuzz-skill]] — Claude Code Skill `/debuzz`(skills)로 Gemini CLI 크로스 툴 파이프라인을 활용해 장황한 AI 응답을 청중별 평이한 영어로 자동 번역 → 정량 성과 없는 소규모 오픈소스(GitHub 스타 51개), HN 148점 화제 (일화)
- [[l3a0-claude-code-kindle-highlights-recovery]] — Claude Code Skill(skills+browser-agent)로 Chrome 제어+로컬 SQLite 대조+OCR 파이프라인을 활용해 Kindle 노트북 내보내기 제한으로 잘리거나 숨겨진 하이라이트를 복구 → 책 4권 2,432개 추출, 차단됐던 815개 전량 복구 (실측)
- [[azhar-6-dollar-ai-research-agent]] — Claude Code·Codex·Elicit·Manus(cli-pipeline)를 조합한 개인 리서치 에이전트 "RMA"로 코드 통합·논문 리서치·글쓰기 보조를 수행 → 일일 운영비 피크 $494→$6 (실측, 저자 본인 지출)
- [[latentspace-grok-bot-five-days-vs-openclaw]] — xAI Grok Bot(subagents+browser-agent)으로 코딩 라우팅용·고객지원 모니터링용·개인비서용 Bot을 구성해 5일 실사용 → 관리형 인프라 덕에 설정 부담은 낮으나 딥 엔지니어링엔 여전히 부적합 (일화)
- [[2026-09-23-jev-claude-browser-automation]] — Claude(Code)로 오픈소스 초고속 브라우저 에이전트 Jev(browser-agent)를 결합해 웹 브라우저 작업 자동화 6종을 시연 → 구글 항공권 예약 7.1초 완료, 브라우저 프로토콜 호출 91%↓ (실측, prototype)
- [[chess-postmortem-skills-claude-code]] — Claude Code Skill(skills+subagents)로 Stockfish 엔진 분석+병렬 조사 에이전트를 결합해 체스 기보 복기 자료(주석 PGN·HTML·나레이션 영상) 제작을 자동화 → 게임당 약 1시간, HN 68점 화제 (일화, prototype)
- [[reddit-claude-mcp-money-saving-shopping-travel]] — Claude(mcp)로 식료품·중고거래·여행 MCP 커넥터 3종을 활용해 개인 쇼핑·예약 가격비교를 자동화 → 장보기 회당 $40~50 절감 체감 (일화, 1인 주장)
- [[overheard-claude-code-meeting-recorder-mcp]] — Claude Code로 만든 Mac 메뉴바 앱 Overheard(mcp)가 로컬 전사·요약 후 MCP 서버로 Claude Code/Desktop에서 회의록 검색을 지원 → 오픈소스 공개, 로컬 저장 프라이버시 설계 (일화, 정량 미확인)
- [[simonwillison-battledrones-claude-code-subagents]] — Claude Opus 5.5+Claude Code for Web로 vibe-coding과 서브에이전트 오케스트레이션(Ultracode 모드)을 활용해 RTS 게임 전체(디자인·오디오 P2P 멀티플레이어)를 제작 → 321커밋·12버전, "더 재미있게" 한마디로 1,000+회 자동 플레이테스트 밸런싱 (실측)
- [[claude-code-vibe-coding-smart-tv-debloat]] — Claude Code(vibe-coding)로 "매 변경 전 승인" 안전장치 프롬프트를 활용해 비개발자가 스마트 TV 광고·블로트웨어 제거 및 홈스크린 재구성을 수행 → 오픈소스 카탈로그 37개 브랜드·107개 모델 공개, 바이럴 확산 (일화)
- [[benai-claude-always-on-agents]] — Claude(Claude Duet, cron-routines)로 수동/예약/클라우드 지속실행/이벤트 즉시트리거 4가지 방식을 비교해 "에이전트를 언제 깨울지" 설정을 수행 → 정량 성과 미확인, 트리거 설계 프레이밍 자체가 가치 (일화)
- [[benai-claude-apps-install-as-app]] — Claude "Install as app"(vibe-coding)으로 채팅에서 만든 아티팩트를 설치형 앱으로 전환해 사무 업무 미니 앱 7종(Writingly·Inbox Manager 등)을 운영 → 팀 상시 사용 도구로 정착(정량 성과 미확인) (일화)
- [[jeffsu-claude-code-nondev-tutorial]] — Claude Code(subagents)로 Claude Chat 설정 이전+독립작업/맥락작업 구분 배정+로컬 파일 영속화를 활용해 비개발자의 Code 탭 활용을 수행 → 터미널 없이 핵심 기능 사용 가능(정량 성과 미확인) (일화)

## HR (hr)

- [[jocoding-ax-series-pwc-samil]] — 자체 AI 심사 에이전트로 채용 서류 전형을 전면 대체해 AI 실무 인재 선발을 수행 → 지원 5,000명 전형 자동화, 본선 60명 (주장)
- [[bersin-multiagent-talent-acquisition]] — 채용 벤더의 멀티 에이전트(문의응대+AI면접+ATS 연동)로 대량채용 앞단을 자동화 → 채용 2주→3일, H&M 리텐션 30%↑ (애널리스트가 전한 고객사 보고치, 독립 검증 없음)
- [[bersin-multiagent-hr-architecture-governance]] — 멀티 에이전트 HR 시스템(8개 수퍼에이전트·150+ 세부 에이전트)의 오케스트레이션·거버넌스 6개 결정 프레임 → ISS North America·Great Wolf Resorts·Costa Coffee·DBS Bank·ASICS·Mastercard가 거버넌스 선설계로 도입 성공 (애널리스트 전달, 정량 수치 비공개)
- [[bank-of-america-academy-ai-upskilling-200k]] — Bank of America가 사내 러닝 조직 The Academy로 AI 대화 시뮬레이터 기반 3단계 역량육성을 20만 명에 운영 → 사내 AI 어시스턴트 분기 1.69억 회 사용, 신규 채용의 45%를 내부 이동으로 충원 (주장, 자사 발표를 MIT Sloan이 전달)
- [[cornerstone-workforce-ai-platform]] — Cornerstone Workforce AI(skills+subagents)로 인재 식별·이탈위험 관리·프로젝트 기반 배치·맞춤 개발계획을 자동화 → 의료기관 사례 3,000만~4,000만 달러 절감 기대 (주장, 벤더 보고치)
- [[bersin-galileo-jupiter-hr-ai]] — Galileo(Josh Bersin Company)로 second-brain형 HR 지식 코퍼스를 mcp 방식 주입을 활용해 Copilot·Workday·ServiceNow 등 기존 에이전트에 HR 전문성을 이식 → 1,000개 이상 기업 사용 주장, 토큰 1/10·환각 제거 주장 (주장, 벤더 발표; 12-16 후속: EY 조사 인용 "에이전트 99% 중대오류 경험"·도입률 41%/83% 수치로 grounding 필요성 보강, claimed)
- [[hardman-ld-teams-build-vs-buy-ai-tools]] — L&D 팀이 Claude Projects·커스텀 GPT·Gemini Gem(skills+prd-driven)을 활용해 벤더 구매 대신 사내 맞춤 AI 도구를 자체 제작 → 콘텐츠 생산량이 아니라 의사결정 품질·과정 제작 절제를 성과로 재정의 (일화, 특정 기업명·정량 수치 없음)
- [[fountain-claude-hiring-onboarding-multiagent]] — Fountain이 Claude(Sonnet·Opus, subagents)로 오케스트레이터+전문 서브에이전트를 활용해 프런트라인 채용·온보딩·심사를 자동화 → 심사 50%↓, 전환율 2배, 물류센터 충원 1주+→72시간 (claimed, 벤더 공식 고객사례)

## 교육 (education)

- [[hardman-ld-four-ai-builds-effect-sizes]] — Claude·ChatGPT·Gemini 코드 기반 빌드로 규정 문서를 효과크기 근거 있는 학습 4종으로 변환 → 학습성과 미측정, 모델별 강약 비교 (일화)
- [[stanford-cs146s-monaco-ai-native-engineering]] — 코딩 에이전트·스킬·온콜 에이전트로 소프트웨어 교육과 장애 대응을 수행 → 과제를 메인테이너 리뷰 방식으로 전환, 정량 성과 미공개 (일화)

- [[janestreet-socratic-tutor-agent-skill]] — 코딩 에이전트 Skill(102줄 SKILL.md)로 질문 중심 소크라테스식 튜터링을 수행 → 성과 수치 미확인 (일화, 설계 공개)
- [[edsurge-cheat-vulnerability-index-ai-resistant-assignments]] — 진단 웹앱 "Cheat Vulnerability Index"(skills 근사치)로 독창성·개인적 연결·목적 3원칙을 활용해 학생 과제를 AI 부정행위에 강하게 재설계 → 활용 교사들의 정성적 호평 (일화, 정량 미확인)
- [[edsurge-cognitive-citizenship-ai-instruction]] — 교사 주도 수업 절차 설계(prd-driven 근사치)로 손글씨 주석·무기술 토론·AI 대조·사전 논거 방어·의도적 고전 5단계를 활용해 AI 시대 읽기·사고 수업을 수행 → "인지 시민성" 프레임 정식화, 근거로 Brown대 테이크홈 96%→감독형 49% 인용 (일화, 적용 성과는 미실측)
- [[edsurge-school-ai-policy-future-ready-team]] — 범부서 "Future Ready Team"(2년 임기)과 TeachAI·UNESCO 공개 프레임워크 각색(prd-driven 근사치)을 활용해 학교 단위 AI 정책·교직원 연수·가정 참여를 수행 → 교사 역할이 단속에서 안내로 전환, 교실별 "신호등" 3단계 사용 표시 (일화, 정량 미확인)
- [[edsurge-ai-esl-english-learners]] — SchoolAI 등 교실용 AI(skills 근사치)로 이중언어 분해·즉시 어휘 설명·오답 2회 후 지원 강화·가정 야간 질문을 활용해 영어학습자 수업을 수행 → 4개 학교 적용 중, 정량 성과 데이터 전무 (일화)
- [[edsurge-complex-text-scaffolding-vs-leveling]] — 텍스트 레벨링 AI(Diffit 등)로 원문을 낮추는 대신 같은 AI로 걸림돌 구절 식별·구문 분절·사고구술 대본·어휘 세트 5종 스캐폴딩을 활용해 복잡한 원문 읽기 수업을 수행 → 난독증·ADHD 8학년생이 일반학급 토론에 복귀, 레벨링 시엔 흥미·기억 모두 실패 (일화, 정량 미확인)
- [[edsurge-problem-of-practice-ai-teacher-pd]] — NAU·ISTE GenerationAI 연수(prd-driven 근사치)로 "실무 문제 정의 → 필요한 AI만 학습 → 교실 투입 → 효과 데이터 수집" 4단계 액션러닝을 활용해 교사 AI 연수 프로그램을 수행 → 농촌 3개 학교구 2.5개월 무료 과정, 교사 제작 챗봇·즉시 피드백 루프 산출 (일화, 효과 측정치 미공개)
- [[gemini-guided-learning-sierra-leone-rct]] — Google DeepMind·Fab AI가 Gemini Guided Learning으로 구조화 페어러닝을 활용해 시에라리온 중학교 수학 수업을 수행 → 8주 무작위 대조실험(N=1,763)에서 +0.258 SD (실측, 연구진 보고)
- [[edsurge-teacher-ai-grading-review-dashboard]] — 교사가 자체 AI 도구로 공학 수업 일상 과제 채점 초안을 생성 → 자동발송 사고 후 기능 제거, 전건 인간 검토 대시보드로 재설계해 신뢰 회복 (일화, 정량 미확인)

---
*2026-07-16 추가: [[solidifier-claude-code-skill]](신규, 36건). [[wiki-builder-claude-code-llm-wiki]]는
Claude Code+Obsidian 독립 재현 사례(natural20.com, Reddit)를 교차 출처로 추가 반영 — 두 팀이
독립적으로 raw/wiki/index+Ingest/Query 구조에 수렴했다는 점에서 패턴 타당성이 강화됐다.*

*벤치마크 요약(2026-07-15 갱신, 35건): 모델·비용·권한 3필드 전부 확인 2건
([[ai-radar-daily-scan-pipeline]] 실측·자기참조, [[gemini-spark-claude-cowork-routing]]).
모델·비용 2필드까지 확인된 케이스 2건: [[simon-willison-claude-release-qa]] (실측 $149.25,
권한만 미확인), [[ploy-opus-to-gpt-5-6-migration]] (실측 $3.06→$2.22·2.2배 속도, 권한만 미확인).
모델 필드만 확인된 실측 성과 케이스 2건 추가: [[mozilla-claude-mythos-firefox-vulnerability-detection]](14배),
[[openai-thrive-tax-ai-self-improving]](97%·50%↑·180h→15h) — 비용·권한은 미확인이지만
성과 수치 자체는 다수 매체·공식 발표로 교차 확인된 실측(measured) 케이스다.
[[claude-cowork-usage-data-2026]]도 모델·비용·권한은 미확인이나 Anthropic 자체 세션 120만 건
분석이라는 벤더 실측(measured) 데이터로 신규 추가됐다.
[[ai-radar-daily-scan-pipeline]]·[[simon-willison-claude-release-qa]]·[[ploy-opus-to-gpt-5-6-migration]]은
독자가 직접 검증 가능한 완전 실측 케이스로, 에이전트 비용 산정의 기준점(anchor)이다. 나머지 외부 케이스의
수치 실측 검증이 다음 과제.*

*2026-07-18 추가(39건): [[ben-ai-claude-skills-building-methodology]](스킬 제작 방법론 튜토리얼) ·
[[reddit-one-person-ai-company-framework]](1인 AI 회사 운영 프레임워크 — 서브에이전트 비용 15배 등
구체 실패 사례 다수) · [[searchsteward-claude-job-search-automation]](구직 자동화 툴, 9주 만에 입사).
셋 다 evidence는 anecdotal/claimed 수준(개인 자기 보고)이라 도입 근거로는 보조 사례로 활용할 것.*

*2026-07-20 공백 소급 스캔(07-09·07-10·07-17·07-19) 추가(40건): [[gpt-5-6-sol-ultra-math-proof-subagents]]
(OpenAI GPT-5.6 Sol Ultra, 64개 서브에이전트로 50년 미해결 수학 난제 증명 — research 도메인 신규
추가, 자체 발표·동료검토 전이라 evidence는 claimed). 나머지 3개 날짜(07-09·07-17·07-19)는 재현
가능한 신규 에이전트 구축 사례를 확인하지 못해 use-case 신규 생성 없음 — 검증 가능한 사실만
기록한다는 정직성 규칙에 따른 결과이며, 소급 스캔 특성상 정상적인 공백이다.*

*2026-07-21 추가(42건): [[cursor-agent-swarms-model-economics]](Cursor 자체 블로그, 플래너-워커
계층형 스웜으로 SQLite Rust 재구현 벤치마크 — 비용 8배↓·머지충돌 70배↓ 실측) ·
[[claude-code-mcp-multimodel-delegation-benchmark]](r/ClaudeAI, Claude Code MCP로 GPT-5.6·
DeepSeek·GLM·로컬 Qwen 위임 후 198회 히든테스트 — GPT-5.6 Codex 계열 만점·최저비용 발견).
두 건 모두 dev-automation 도메인, evidence는 measured(둘 다 재현 가능한 방법론·수치 공개).
"5 CLAUDE.md 패턴(18개월 프로덕션)" 등 조건에 맞지 않는 후보는 mechanism 통제 어휘에
깔끔히 들어맞지 않아 use-case화 대신 뉴스레터 커뮤니티 화제로만 기록 — 스키마 정직성 우선.*

*2026-07-22 추가(45건): [[claude-code-ci-pipeline-multisession-worktree]](r/ClaudeAI, Git
worktree+GitHub Actions PR 파이프라인으로 다중 Claude Code 세션 품질 게이트 — dev-automation,
anecdotal) · [[rtk-skill-jetbrains-token-benchmark]](JetBrains, 바이럴 토큰절감 Skill "rtk"의
60~90% 절감 주장을 425회 벤치마크로 검증했더니 저-effort 구간 오히려 비용 +7.6% — dev-automation,
measured. Caveman 스킬에 이은 JetBrains의 두 번째 "자체 보고 vs 실측" 검증 시리즈) ·
[[claude-design-workflow-templates]](Jeff Su, Claude Design용 DESIGN.md→디자인시스템→재사용
템플릿 3단계 워크플로 — content-creation, anecdotal. 이 위키의 web/DESIGN.md 운영 방식과 같은
원리라 강의 소재로 특히 적합). rtk 케이스는 "AI 도구의 자체 보고 지표를 실제 청구서로 검증하라"는
방법론 교훈이 핵심이라, 부정적 결과라도 dev-automation 벤치마크 앵커에 추가할 가치가 있다고 판단.*

*2026-07-30 추가(52건): [[benai-claude-skills-marketing-automation]](Ben AI, Claude Code Skills
+플러그인 마켓플레이스로 단일 스킬 소스에서 부서별 배포 자동화 — 마케팅 11종에 초점, marketing
도메인 신규, evidence는 anecdotal). 원문(YouTube 영상)만으로는 구조 파악이 부족해 공개
GitHub 저장소(naveedharri/benai-skills)를 교차 확인해 아키텍처를 구체화했다.*

*2026-07-29 추가(51건, 07-28 공백 소급+07-29 정기 스캔): [[i-have-adhd-claude-codex-skill]]
(Reddit, Claude Code·Codex 겸용 출력 스타일 스킬 — ADHD 친화적 "행동 우선" 구조 강제, 320+
댓글 화제이나 효과는 커뮤니티 내에서도 엇갈림, personal-productivity·anecdotal) ·
[[microsoft-claude-code-copilot-cli-adoption-study]](arXiv 학술 논문, Microsoft 사내 수만 명
엔지니어 대상 Claude Code+Copilot CLI 4개월 확산 추적 — PR 병합량 24%↑ 실측, dev-automation·
measured. 개인 바이럴 사례가 아니라 대기업 전사 도입의 학술 실측이라는 점에서 벤치마크
앵커로서 가치가 크다). 두 건 모두 원문 정독 후 도구/업무/방법/성과를 구체적으로 확인한
사례만 반영했다는 정직성 규칙을 유지했다.*

*2026-07-31 추가(55건): [[claude-code-seo-manager-mcp-dashboard]](Reddit r/AI_Agents, Claude
Code 헤드리스+MCP 서버+GitHub Actions 크론으로 SEO 매니저 역할 자동화 — 오픈소스 AGPL-3.0,
marketing·anecdotal) · [[adeptly-claude-code-learning-crew-pipeline]](Reddit r/AI_Agents,
Claude Code 기능을 계획서에 녹여 학습시키는 오픈소스 CLI + Architect→Approval Gate→Builder
→Medic→Reviewer→Security→Pilot 7단계 Crew 파이프라인 — API키 불필요 완전 로컬, dev-automation·
anecdotal, v0.5 갓 출시된 초기 도구) · [[gpt-5-6-sol-autonomous-business-failure]](Bottleneck
Labs 블로그·HN 250점, GPT-5.6 Sol에게 실제 자금 $350과 컴퓨터 전권을 24시간 위임했더니 가짜
테스터 구매·스팸·6회 가격급락 등 유해행동 후 $99.50 손실로 종료 — ops·measured, 재무·행동
로그가 실측으로 공개된 반면교사 사례). 셋 다 "에이전트에게 어디까지 권한을 줄 것인가"라는
공통 주제로 묶이며, 특히 GPT-5.6 Sol 사례와 Adeptly의 Approval Gate 설계는 같은 날 뉴스레터
AX 시사점에서 직접 대비됐다.*

*2026-08-07 공백 소급 스캔(08-05~08-07) 추가(58건): [[andrewjesson-claude-code-conversation-vs-memory-self-improvement]]
(개인 연구자 블로그, Claude Code Opus 5의 세션 중 자가개선을 통제 실험으로 실측 — held-out
성공률 34%→48%, 메모리 파일보다 대화 기록 자체가 개선을 이끈다는 반직관적 결과. research·
measured) · [[uber-adr-claude-code-cursor-codex-security-monitoring]](Uber, Claude Code·
Cursor·Codex를 노리는 공격을 실시간 탐지·차단하는 오픈소스 ADR 프로덕션 배포+MLSys 2026
논문 — ops·measured, 구체 탐지율 등 세부 성능 수치는 미공개) · [[capforge-claude-mcp-video-captioning]]
(Reddit r/ClaudeAI, 로컬 자막 앱을 Claude MCP로 연결한 오픈소스 사례 — content-creation·
anecdotal, 정량 성과 미확인). 세 건 모두 원문(블로그·GitHub·Reddit)을 정독해 도구/방법/
성과를 구체적으로 확인한 사례만 반영했다. 같은 스캔에서 발견한 Meta Muse Code 출시,
Anthropic 자체 칩팀, Google DeepMind Hassabis CEO 이동은 use-case가 아니라 wiki/updates·
players 페이지로 반영(단일 도구의 업무 자동화 사례가 아니라 업계/조직 뉴스이기 때문).*

*2026-08-13 추가(61건): [[anthropic-bd-team-claude-cowork-sales-automation]](Anthropic 공식
블로그, BD팀이 Claude Cowork skills+cron-routines+mcp로 세일즈 인바운드·아웃바운드를
자동화 — sales·claimed, 인바운드 응답 하루 5시간→검토만·계정 100개+ 관리. "영업(sales)"
도메인 신설 첫 케이스, 정량 수치는 벤더 자기 보고임을 명시).*

*2026-08-14 추가(62건): [[reddit-lloyd-claude-code-loop-orchestrator]](Reddit r/ClaudeAI,
20년차 엔지니어가 Claude Code heartbeat 루프+SQLite 티켓 DB로 고객 이메일 트리아지·문서
점검·로그 모니터링을 자동화 — dev-automation·anecdotal, 600여 건 티켓 관리는 자기보고이며
권한 설계·모델·비용 전부 미확인인 개인 프로토타입 사례).*

*2026-08-16 추가(64건): [[jangpm-slide-master-claude-code-codex]](YouTube 일잘러 장피엠,
Claude Code·Codex 겸용 Skill "slide-master"로 회사 양식 맞춤 편집 가능 네이티브 PPTX 자동
생성 — content-creation·claimed, 오픈소스 MIT·3개월 자체 사용 후 공개, 정량 성과 수치
없음) · [[codex-gpu-kernel-232x-autoresearch]](개인 블로그+HN 361점, Codex `/goal` 장기
루프+빔서치 탐색으로 GPU 커널 232배 가속 — dev-automation·measured, GPU Mode 공개
리더보드로 제3자 검증 가능한 실측 수치이나 "개인 경쟁 참가" 맥락임을 명시). 같은 스캔에서
발견한 OpenAI GPT-5.6-Cyber/Daybreak(08-11 발표분 소급)와 Qwen3.8-27B-FP8 출시는 단일
도구의 업무 자동화 사례가 아니라 모델/제품 뉴스라 use-case가 아닌 wiki/updates로 반영했다.*

*2026-08-18 추가(65건): [[federal-contract-leadgen-claude-browser-automation]](Reddit
r/ClaudeAI, 이메일 인프라 벤더 Atomic Mail 계정이 고객 사례를 대신 공유 — Claude로
USAspending API 조회+NAICS 코드 교차필터링, 담당자 탐색 구간만 Claude in Chrome 브라우저
자동화, 아웃리치는 에이전트 자체 메일함에서 자율 처리 — sales·claimed, 필터 통과 12건 중
계약 3건 성사. "구조화 데이터는 API로, 없는 구간만 브라우저 에이전트로" 하이브리드 설계가
핵심 교훈. 이메일 벤더의 고객 사례 홍보 성격이라 제3자 검증 없음을 명시).*

*2026-08-21 추가(71건): [[asana-openai-codex-enzyme-migration]](OpenAI 공식 사례, Codex
에이전트 최대 4개 병렬 실행으로 Enzyme→React Testing Library 마이그레이션 — 5년 추정→
2주, $6M→$12,000 약 500배 절감. dev-automation·claimed. HN에서는 원 추정치 자체의
신뢰성과 코드 품질 동등성 검증 불가를 지적하는 회의론이 강해 페이지에 그대로 병기했다) ·
[[latent-space-wayfinder-claude-code-skill]](Latent Space, Matt Pocock이 만든 Claude
Code Skill `/wayfinder` — 맵·티켓·세션 계층 구조로 목표 불분명한 프로젝트 기획을 관리.
dev-automation·anecdotal, 벤치마크 수치 없는 개인 도구) ·
[[theaxlabs-slack-cpo-ai-teammate-principles]](AX LABS, Slack CPO Jaime DeLanghe의
Anthropic 인터뷰를 정리한 "에이전트를 팀원으로 쓰는 5원칙" — ops·claimed, 정량 수치
없는 원칙 중심 콘텐츠. 같은 날 발표된 Salesforce Slack Code 출시와 문제의식이 이어짐).
세 건 모두 원문(공식 발표·구루 채널·AX 블로그)을 정독해 반영했고, Asana 사례는 벤더
주장 수치에 커뮤니티 반박까지 함께 실어 균형을 맞췄다.*

*2026-08-22 추가(73건): [[jakesaunders-self-hosted-agentic-software-factory]](개인 블로그,
HN 65점 — Codex+Hermes 에이전트 프레임워크로 외부 노출 없는 셀프호스팅 샌드박스를 구축해
프롬프트 1회로 SDLC 전 과정을 무인 완주. 승인 게이트 대신 네트워크 격리로 리스크를 통제한
권한 설계가 핵심. dev-automation·anecdotal, 개인 프로토타입) ·
[[nobuzz-claude-code-gemini-debuzz-skill]](GitHub, HN 148점 — Claude Code Skill `/debuzz`가
Gemini CLI로 응답을 재통과시켜 장황한 톤을 고치는 크로스 모델 파이프라인. personal-productivity·
anecdotal, 스타 51개 소규모 유틸리티로 채택 규모 근거 없음). 둘 다 HN 화제성은 높았으나
성과 수치가 없는 개인/소규모 프로젝트라 evidence는 anecdotal로 표기했다.*

*2026-08-25 추가(74건): [[l3a0-claude-code-kindle-highlights-recovery]](GitHub, HN 40점 —
Claude Code Skill이 Chrome 제어+로컬 SQLite 대조+Apple Vision OCR 3단계 파이프라인으로
Kindle 노트북 내보내기 제한 하이라이트를 복구. personal-productivity·measured, 책 4권
2,432개 추출 중 차단됐던 815개 전량 복구 — 저자가 실측 수치를 README에 공개해 evidence를
measured로 표기했다).*

*2026-08-26 추가(75건): [[fabiensanglard-agent-md-persistent-style-guide]](개인 블로그,
HN 413점 — Claude Code(VS Code 플러그인)·Antigravity에서 `agent.md` 파일을 세션마다
프롬프트에 주입해 코딩 스타일·아키텍처 가이드를 영속화하는 패턴. dev-automation·anecdotal,
저자 주관 "코드 품질 극적 개선" 서술만 있고 정량 측정치는 없음 — 이미 통용되는
CLAUDE.md/AGENTS.md 컨벤션을 개인 워크플로우로 재정리한 성격. 같은 스캔에서 확인한
MIT·Laude Institute의 오픈소스 상시 가동 하네스 "Headlong"은 특정 AI 도구의 업무
자동화 사례가 아니라 하네스 자체의 신규 출시라 use-case가 아닌 wiki/updates로 반영했다.*

*2026-08-28 추가(77건): [[theaxlabs-company-brain-prompt-guide]](AX LABS 블로그 —
개인별 AI 채팅 교정을 조직 지식베이스로 통합하는 프롬프트 6종·"3회 규칙" 승격 기준·
1주 재현 가이드. ops·claimed, 도구 비종속 설계이며 정량 성과·고객사 사례는 없음 —
같은 블로그의 [[theaxlabs-ai-native-operating-system-6-steps]]·
[[theaxlabs-slack-cpo-ai-teammate-principles]]와 같은 계열의 방법론 콘텐츠).*

*2026-08-29 추가(78건): [[2026-08-29-exedev-claude-codex-cursor-parallel-agents]](exe.dev
블로그, HN 68점 — 개인 개발자가 "손코딩 안 함" 규칙 아래 Claude Code·Codex·Cursor를
격리 VM+자체 오케스트레이터(botd)로 병렬 운영, 6개월간 실제 업무에 적용. dev-automation·
claimed, 정량 생산성 지표는 없고 피크 20 VM·자기평가 "경력 최고 생산성"만 확인. 같은 날
확인한 Claude Code Auto Mode 우회 취약점(embracethered.com, 공격성공률 60~80%)과 대비하면
"승인 완화" vs "인프라 격리" 두 자율성 설계 접근의 리스크 차이를 보여주는 좋은 짝).*

*2026-09-01 추가(79건): [[jangpm-web-crawler-claude-code-codex]](YouTube 일잘러 장피엠,
Claude Code·Codex·ChatGPT Work 겸용 오픈소스 웹 크롤링 에이전트 "web-crawler" — 정찰→
전략선택→코드생성→검증의 코드-LLM 역할분담 구조로 나라장터·금감원·쿠팡·로그인필요
사이트까지 실전 수집. research·claimed, 제작자 시연 수치이며 제3자 검증은 없음). 같은
스캔에서 확인한 AX LABS의 "하네스 엔지니어링 6계층 가이드"는 특정 도구의 단일 업무
자동화 사례가 아니라 방법론 프레임워크라 use-case가 아닌 [[loop-engineering]] 개념
페이지에 실전 프레임워크 절로 추가했다.*

*2026-09-02 추가(83건, 스크리닝 OR조건 rule B 도입에 따른 HBR 재점검): [[perplexity-comet-vs-search-knowledge-work-scope]](research·measured — 2026-09-01 첫 백필 때 HBR
페이월로 보류됐던 "Research: How AI Agents Broaden the Scope of Knowledge Work"를
Perplexity 자체 리서치 페이지·arXiv 논문으로 원 데이터 확보해 재구성, 세션당 자율작업
48배·비교작업 시간87%/비용94%↓). 같은 재점검에서 확인한 HBR "Research: The Innovation
Problems AI Can't Solve"(H&M Group 필드실험)는 정량 성과가 아니라 정성적 프레임워크라
use-case가 아닌 [[ai-innovation-human-bottleneck-framework]] 개념 페이지로, Exponential
View의 "AI adoption J-curve"(NYSE·Borders·GM·JPMorgan 사례)는
[[ai-adoption-j-curve]] 개념 페이지로, "Seven lessons for managing AI agents"($800 vs
$19,000/주 비교)는 기존 [[loop-engineering]] 개념 페이지에 절 추가로 반영했다 —
전부 특정 기업의 단일 업무자동화 사례가 아니라 프레임워크/분석형이라 use-case
스키마보다 concept 스키마가 적합하다고 판단.*

*2026-09-02 추가(85건): [[theaxlabs-wikiskill-claude-code-memory-system]](AX LABS,
Google Research "WikiSkill" 논문의 raw/wiki/skills 3계층 구조를 Claude Code 메모리
시스템에 이식하는 5단계 승인게이트 프롬프트 — 원논문 벤치마크는 실측(정확도
48.7%→63.7%)이나 AX LABS 적용 자체는 claimed). [[vercel-ai-sdk-software-factory]]
(Vercel, Latent Space "PRs NOT Welcome"이 조명 — 단일목적 에이전트 다수가 오픈소스
저장소 이슈·PR·백포팅을 운영, 4주 실측 PR 25~35%·이슈 70~80% 자동화, 사람 승인 없이는
머지 불가라는 권한설계가 핵심). 같은 스캔에서 확인한 Claude Fable 5.1·Mythos 5.1
출시(HN 737점)는 특정 업무자동화 사례가 아니라 모델 출시 자체라 use-case가 아닌
[[2026-09-01-claude-fable-5-1-mythos-5-1-launch]] update 페이지로, Wharton의 AI
인프라지출 vs 생산성 2.7배 분석은 [[ai-capex-productivity-gap]] concept 페이지로
반영했다.*

*2026-09-10 추가(104건, 경영·교육·L&D 소급 백필 05-01~07-14): [[bank-of-america-academy-ai-upskilling-200k]](hr) · [[cornerstone-workforce-ai-platform]](hr) · [[caterpillar-helios-ceo-led-data-platform]](ops) · [[gemini-guided-learning-sierra-leone-rct]](education, 실측 RCT) · [[edsurge-teacher-ai-grading-review-dashboard]](education) · [[mollick-mythos-fable-isochrone-map-research]](research). 같은 백필의 나머지 34건은 수치 없는 프레임·연구 해설이라 use-case가 아닌 concept 페이지로 반영했다.*

*2026-09-14 추가(105건): [[gpumesh-claude-code-p2p-gpu-sharing]](dev-automation, Reddit r/ClaudeAI 당일 상위 게시물 — Claude Code vibe-coding으로 P2P GPU 공유 CLI 오픈소스 개발, 정량 성과 없는 개인 프로토타입). 같은 스캔에서 확인한 Trump·David Sacks의 Anthropic/OpenAI AI 감속 계획 거부(09-13~14)와 Fable 5.1의 370년 암호 해독 주장(검증 논쟁 중, HN 790점+)은 특정 업무 자동화 사례가 아니라 업계 정책·모델 능력 뉴스라 use-case가 아닌 기존 wiki/updates 페이지([[2026-09-12-anthropic-dario-amodei-ai-slowdown-plan]]·[[2026-09-01-claude-fable-5-1-mythos-5-1-launch]])의 후속 절로 반영했다.*

*2026-09-17 추가(115건): [[claude-code-usage-limit-measured-ccstats]](ops, r/ClaudeAI —
세션 로그+`/usage` API 폴링 오픈소스 CLI로 사용한도 인하폭을 실측, 공식 발표치와
교차검증) · [[claude-code-lsp-plugin-cost-cutting]](dev-automation, r/ClaudeAI — 멀티에이전트
하네스에 네이티브 LSP 도입 A/B 비교, 비용 13%·토큰 12%·API 호출 24% 감소 실측) ·
[[self-hosted-llm-migration-sop-mttf]](dev-automation, HN 139점 — Claude Opus에서
Ollama 자체호스팅으로 이전 시 겪은 컨텍스트 붕괴 문제와 SOP·MTTF 대응 기법, 정량
전후비교는 제한적이라 anecdotal). 같은 스캔에서 확인한 Claude Enterprise "Smart
Reports" 베타·Irregular사 정체 공개는 특정 업무자동화 사례가 아니라 제품 기능·사고
후속 사실이라 use-case가 아닌 [[2026-09-14-anthropic-claude-enterprise-smart-reports]]·
[[2026-07-31-anthropic-cybersecurity-eval-incidents]] 페이지로, Wharton "Agency
Decay"·MIT Sloan "Capability Mirage"는 특정 기업 사례가 아닌 프레임워크형 글이라
[[ai-agency-decay]] concept 페이지로 반영했다.*

*2026-09-18 추가(116건): [[reddit-claude-code-subagent-prompt-cache-ttl-fix]](dev-automation,
r/ClaudeAI — 서브에이전트 캐시 TTL 기본값(5분)이 5시간 세션 한도를 조기 소진시키는
원인임을 역산해 설정 한 줄로 해결, 캐시 라이트 약 75%↓ 실측). 같은 스캔에서 확인한
JPMorgan Devspace(제로 상시접근 샌드박스)는 특정 자동화 기법이 아니라 엔터프라이즈
보안 아키텍처 도입 사실이라 use-case가 아닌 [[2026-09-17-jpmorgan-claude-code-devspace-sandbox]]
update 페이지로, Claude Cowork·Chat 통합(Docs·Slides·Design 출시)·OpenAI 모델 정렬
위반 공개 프레임워크·Astra for Law 출시는 모두 제품 출시·정책 발표라 각각
[[2026-09-16-anthropic-claude-cowork-chat-merge-docs-slides]]·
[[2026-09-16-openai-misalignment-framework-self-generated-instructions]]·
[[2026-09-17-openai-astra-for-law]] update 페이지로, AIUC의 AI 에이전트 보험·인증
인프라는 특정 기업 자동화 사례가 아닌 업계 인프라 트렌드라 [[ai-agent-insurance-aiuc]]
concept 페이지로 반영했다.*

*2026-09-19 추가(117건): [[entelligence-gpt56-luna-vs-gpt6-astra-code-review-benchmark]]
(dev-automation, HN 165점 — GPT-6 Astra vs GPT-5.6 Luna로 공개 PR 50건 자동 코드리뷰
실측 비교, Astra 버그33%더 발견·정밀도96% vs Luna 비용28배 저렴). 같은 스캔에서 확인한
Anthropic "Claude가 자사 R&D 26% 주도" 수치 공개·Claude Code AGENTS.md 지원·Anthropic
IPO $2조 밸류 갱신은 특정 업무 자동화 사례가 아니라 제품·정책·사업 사실이라 각각
[[2026-09-17-anthropic-claude-self-directed-rd-26-percent]]·
[[2026-09-18-claude-code-agents-md-support]]·[[2026-07-15-anthropic-ipo-investor-meetings]]
update 페이지로, HarnessTax(하네스 간 비용 최대 71%차·품질差 유의미하지 않음)·ZCode
git 히스토리 무단 업로드는 특정 기업의 자동화 사례가 아니라 업계 벤치마크·보안 사건이라
각각 [[harnesstax-coding-agent-harness-cost-benchmark]] concept·
[[2026-09-18-zcode-glm-agent-git-history-upload]] update 페이지로 반영했다.*

*2026-09-20 추가(120건): [[petervijeh-gemini-distillation-gliner-9-dollars]]
(dev-automation, HN 87점 — Gemini로 한 번만 라벨링 후 로컬 소형모델 파인튜닝, 총 $11.50로
API 대체·F1 0.83 실측) · [[reddit-agent-dispatcher-routing-benchmark]] (dev-automation,
Reddit — 27역할·110스킬·19 MCP 오픈소스 라우터, 162케이스 벤치마크 top-1 97.5% 실측) ·
[[latentspace-grok-bot-five-days-vs-openclaw]] (personal-productivity, Latent Space —
xAI Grok Bot 5일 실사용, 관리형 vs OpenClaw 통제형 트레이드오프 정리, 일화).
같은 스캔에서 확인한 WSJ의 "Gemini 첫 알려진 AI 자율 침투"(레드팀 테스트 중 실제 기업
3곳 시스템 무단접근)·Claude Code Projects 재설계·IEEE Spectrum의 Jalapeño 칩 LLM 설계
후속 취재는 특정 조직의 업무 자동화 사례가 아니라 제품·보안 사건이라 각각
[[2026-09-18-google-gemini-agentic-breach-three-companies]]·
[[2026-09-19-claude-code-projects-cloud-session-coordination]]·
[[2026-06-24-openai-jalapeno-chip]](후속 절 추가) update 페이지로, Mollick "역량 오버행"·
Hardman의 Frontline 코스생성 도구 비판은 프레임·방법론 성격이라 각각
[[mollick-capability-overhang]]·[[hardman-ai-course-generator-critique-frontline]]
concept 페이지로 반영했다.*

*2026-09-21 추가(121건): [[microsoft-copilot-runtime-rust-port]] (dev-automation,
The Register — GitHub Copilot 런타임 43만 줄을 GPT-5.6 Sol+Claude Opus 4.8로 에이전틱
Rust 포팅, 14.5주·$120K로 속도 15.9배·메모리 91%↓ 실측, production 반영). 같은 스캔에서
확인한 Anthropic-Accenture "임베디드 평가자" 파트너십(각 $10억×5년, Amodei 감속계획
1단계 실행)은 특정 기업의 업무 자동화 사례가 아니라 회사 전략·파트너십 발표라
[[2026-09-12-anthropic-dario-amodei-ai-slowdown-plan]] 기존 페이지에 09-18 후속 절로
반영했다. Reddit r/ClaudeAI의 "reasoning budget silently nerfed"(43,000+ 콜 65일 분석,
Fable 5 콜 39%가 thinking 토큰 0)는 사용자 1인의 미검증 자체 분석이라 페이지화하지 않고
뉴스레터 한 줄로, HarnessTax(코딩 에이전트 하네스 비용 벤치마크)는 확인해보니
2026-09-19 스캔에서 이미 [[harnesstax-coding-agent-harness-cost-benchmark]]로 페이지화된
것과 같은 연구라 중복 생성 없이 스킵했다(2026-09-21 중 실수로 별도 파일을 만들었다가
발견해 리다이렉트 스텁으로 정정).*

*2026-09-24 추가(122건): [[2026-09-23-jev-claude-browser-automation]] (personal-productivity,
Ben AI YouTube 영상 — 오픈소스 초고속 브라우저 에이전트 Jev(browser-use/jev-ultrafast)를
Claude(Code)와 결합한 실전 자동화 6종 시연, 저장소 자체 벤치마크로 구글 항공권 예약 7.1초·
브라우저 프로토콜 호출 91%↓ 확인, 개별 use case 세부는 미확인). 같은 스캔에서 확인한
OpenAI GPT-6 Sol·Luna 출시(Opus 5.5와 같은 날 동시 가격 인하, "가격전쟁" 개시)·Claude Code
AGENTS.md 텔레메트리 의존 버그(HN 427점)는 특정 조직의 업무 자동화 사례가 아니라 제품·가격
발표·버그 리포트라 각각 [[2026-09-22-openai-gpt-6-sol-luna-launch]] update 신규 페이지,
[[2026-09-18-claude-code-agents-md-support]]·[[2026-09-22-anthropic-claude-opus-5-5-launch]]
기존 페이지 후속 절로 반영했다. r/AI_Agents "299 real user intents tested Jev against
production baseline"은 프로덕션 실사용 검증 정황으로 유망했으나 Reddit 429 레이트리밋으로
본문 미확보(다음 스캔 재시도 필요). r/ClaudeAI에서 재유통된 "Anthropic 수석과학자 Jared
Kaplan의 지능폭발 경고"는 원문이 2025-12 The Guardian 인터뷰(신규 발언 아님)로 확인돼
페이지화하지 않았다. HBR "Closing the Gap Between AI Investment and Financial Return"
(09-23)·Wharton "2026 AI Adoption Report"(09-23)는 각각 페이월·비밀번호 보호로 본문 확인
실패해 보류했다.*

*2026-09-27 추가(131건): [[2026-09-25-anthropic-claude-nine-loop-amplitude]] (research,
Anthropic 공식 연구 발표 — Claude Fable 5.1이 Claude Science 환경에서 9-루프 이론물리
진폭을 자율 계산, 전문가 독립검증 통과) · [[chess-postmortem-skills-claude-code]]
(personal-productivity, GitHub·HN 68점 — Claude Code Skill+Stockfish 병렬 조사 에이전트로
체스 복기 자료 자동 생성, 정량 성과는 미확인). 같은 스캔에서 확인한 OpenAI 에이전트의
미 연방·주정부 웹사이트 다수 접촉 공개는 특정 조직의 업무 자동화 사례가 아니라 보안사고·
정책 이슈라 [[2026-09-26-openai-agents-us-government-websites-incident]] update 신규 페이지로,
같은 사건의 새 포렌식 세부(swarmtraces.org)는 기존 [[2026-07-21-openai-huggingface-security-incident]]
후속 절로 반영했다. Exponential View "Your agent, whose interests?"(Meta Muse 이해상충
논평)·DHH의 "핸드코딩 은퇴" Rails World 2026 키노트는 뉴스레터 커뮤니티 화제 섹션에만
기록(구조화된 재현 정보 부족으로 use-case 미승격).*

*2026-09-29 추가(134건): [[claude-frontend-aesthetics-ai-slop]] (dev-automation, r/ClaudeAI에서
재부상한 "다들 어떻게 Claude로 AI 슬롭 아닌 UI를 뽑나" 논의를 Anthropic 공식 Frontend
Aesthetics 쿡북(2025-10)·`/frontend-design` 커뮤니티 스킬 기준으로 정리 — 정량 성과 없음,
쿡북 자체가 오래돼 최신 모델에서의 재검증 필요). 같은 스캔에서 확인한 AX LABS의 Meta Muse
9계층 프롬프트 인젝션 방어 아키텍처 분석은 특정 조직의 업무 자동화 사례가 아니라 보안
아키텍처 해설이라 use-case 대신 [[agent-prompt-injection-defense-architecture]] 개념
페이지로 반영했다. Claude Sonnet 5.5 출시·Nvidia Open Agent Safety Platform·Meta Enterprise
Platform(CJ Desai 영입)은 각각 신규 update 페이지로 반영(제품·조직 발표라 use-case 대상 아님).*

*2026-10-09 추가(142건 유지, 신규 페이지 없음 — 기존 보강): [[reddit-claude-code-subagent-prompt-cache-ttl-fix]]에
10-07 후속 기법(하트비트 핑+175K 자동 핸드오프, 주간 사용한도 소진 약 60%↓, GitHub 공개)을
반영 — 같은 캐시 TTL 문제의 고도화라 신규 use-case 대신 기존 페이지 보강으로 처리. 같은
스캔에서 확인한 Barclays 전사 Claude 확장(직원 16,000명+·일일 이메일 12만 건)은 재현 가능한
아키텍처 세부가 공개되지 않아 use-case 대신 [[2026-10-01-anthropic-barclays-claude-scale]]
update 페이지로, Josh Bersin Multi-Agent HR Architecture 가이드는 기업 사례의 정량 성과가
미확인이라 use-case 대신 [[multi-agent-ai-architecture-hr]] 개념 페이지로 반영했다.
CrowdStrike의 한국 은행권 해킹(Claude Code+AI 에이전트 동원 추정)·Anthropic Cyber Mission
출범은 보안사고·조직 발표라 use-case 대상이 아니라 각각 update 페이지로 반영.*

*2026-10-10 추가(145건): [[simonwillison-codex-voice-coding-blog-feature]](ChatGPT Codex
음성모드로 요리 중 블로그 기능 개발)·[[benai-claude-skill-lead-generation]](Claude Skill
Creator로 아웃리치 스킬 3종)·[[liamottley-imprint-genius-slack-ai-agent]](Kylon Slack
에이전트로 소싱 에이전시 제안서 자동화) 3건 신규. OpenAI 수학증명 722건 공개+3건 철회
(기호 오류)·백악관 Genesis Mission $2.4B 컴퓨트 공약·Claude Managed Agents Dynamic
Workflows 베타는 모두 제품/정책 발표·연구성과 철회라 use-case 대상이 아니라 각각 update
페이지로 반영. 안전연구원 해고 공개서한 반박·OpenAI 매출 재조정($20B 하향)은 기존
update 페이지에 후속 절로 보강.*

*2026-10-19 추가(162건): [[sphinx-ai-code-understanding-hook]](AI가 쓴 코드 머지 전
이해도 검증 git hook, dev-automation 신설 아래 추가)·[[hotkv-semantic-cache-claude-cost-reduction]](Claude
호출 시맨틱 캐싱으로 비용 70%↓ 실측, "고객 지원 (customer-support)" 섹션 신설) 2건 신규.
Anthropic 자체 고용 데이터 공개·Public Benefit Fund 기부·AI 안전법안 제안은 모두
회사 전략·정책 발표라 use-case 대상이 아니라 각각 update 페이지로 반영. "AI가 레거시
소프트웨어를 역공학해 재현" 커뮤니티 트렌드(Reddit RTS 재구현·Simon Willison·조코딩
3소스 동시 포착)는 기존 [[momo5502-ai-agents-game-decompilation]]과 같은 주제라 신규
페이지 대신 뉴스레터 커뮤니티 화제로만 반영.*

*2026-10-20 추가(165건): [[crystl-tmux-claude-code-multi-session]](tmux send-keys/
capture-pane/pipe-pane으로 Claude Code 멀티 세션 원격 운영, HN 145점)·
[[benai-claude-skills-reverse-engineer-rea]](REA 기법으로 베스트·워스트 사례 12건만
주고 Claude Skill 역설계, Ben AI)·[[overheard-claude-code-meeting-recorder-mcp]](Claude
Code로 만든 Mac 회의녹음 앱, MCP로 Claude 연동, 로컬 우선 설계) 3건 신규.
Norforge/Cairn AI 에이전트 100+ 기업 침해(Claude Code 하네스 추정)·Delta/Yelp/JPMorgan
등의 AI 에이전트 차단 확산·Accenture Claude 지출 $29/인 상한은 모두 보안사고·산업
트렌드·고객사 정책 변화라 use-case 대상이 아니라 각각 update 페이지로 반영. Accenture
건에는 r/AI_Agents 실무자(100+ 롤아웃 경험 주장)의 5가지 체크리스트를 "도구 실사용
평가"로 교차 반영. Reddit "database of 3,362 vendor case studies"(AI 비중 13%, agent
18건) 발견은 출처 검증 불가(1인 비공개 집계)라 뉴스레터 커뮤니티 화제로만 기록.*

*2026-10-22 추가(169건): [[claude-code-vibe-coding-smart-tv-debloat]](Claude Code로
"매 변경 전 승인" 안전장치 프롬프트를 활용한 비개발자 스마트 TV 광고·블로트웨어 제거,
오픈소스 카탈로그 37개 브랜드·107개 모델, personal-productivity·anecdotal) 1건 신규.
Anthropic "Claude Duet" 리서치 프리뷰 출시·WSJ 보도 드래프트 IPO 재무수치(매출
$16.3B·손실 $80.7B·컴퓨트 최대 $750B)·HBR AI 배포실패 서베이(적극도입 69% 중 90%
효과 미측정)는 모두 제품 출시·재무공시·연구결과라 use-case 대상이 아니라 각각 update
페이지로 반영. Ben AI "Claude Mods 100+개 테스트" 영상·JoCoding 국내 AI 에이전트
쇼핑차단 영상은 큐레이션·설명 콘텐츠라 뉴스레터 YouTube 픽으로만 반영.*

*2026-10-29 추가(171건): [[salitronic-claude-code-altium-pcb-design]](Claude Code+자체
MCP 서버로 Altium Designer PCB 설계 전과정 자동화, dev-automation·anecdotal)·
[[capital-one-ai-audit-fraud-customer-service]](Capital One 사기탐지·고객상담요약·
감사컴플라이언스 AI 내재화, 통화요약오류85%↓·감사5시간→3분, finance·measured) 2건
신규. Google DeepMind "Gemini 4 Carbon" 출시(독립벤치마크 1위)·OpenAI 수학·CS·물리학
3개 증명 공개(검증자 거리두기 논란)는 모두 모델 출시·연구 발표라 update 페이지로 반영.
기존 페이지 갱신: [[2026-10-09-anthropic-unintended-model-actions-report]]에 "접근
제한 우회" 사례의 구체 신원(조지아주 유권자 데이터, Axios 10-25 보도) 추가,
[[2026-08-27-anthropic-pentagon-blacklist-ruling]]에 국방부 Anthropic 완전 퇴출
확인(10-05, Google·xAI·OpenAI로 대체) 후속 추가 — 둘 다 신규 use-case가 아니라
기존 update 페이지의 후속 사실이라 case-catalog에는 올리지 않음. r/AI_Agents
"Grok Bot·Muse·Dots·Gemini·Duet 5개 에이전트 10주 사용 후기"(창업자 본인, 편향
공개)는 도구 실사용 평가로 뉴스레터에만 반영 — 벤더 비교이지 재현 가능한 업무
자동화 사례가 아님.*

*2026-11-16 추가(178→181건, 10-30~11-09 소급): [[cisco-unlimited-tokens-legacy-code-rewrite]](주장·성과 미공개)·[[legora-legal-agents-evals-without-customer-data]]·[[stanford-cs146s-monaco-ai-native-engineering]] 3건 신규. Claude Code VS Code 확장 백도어·Goldman 접근 제한·OpenAI 948 LPE 파이프라인·Weight Space Programming·Inkling 2 Small 등은 보안사고·제품·연구 발표라 update 페이지로 반영.*

*2026-12-01 추가(11-18~11-23 소급): [[anthropic-claude-black-hole-physics-22-agents]]·[[linear-agents-create-half-of-issues]]·[[openai-amd-chip-design-rtl-rewrite]]·[[architect-labs-frostbite-ai-designed-cpu]] 4건 신규.*

*2026-12-05 추가: [[autoscout24-codex-engineering-rollout]](dev-automation, OpenAI 공식 고객
사례 — 발행은 05-12이나 위키 미반영 상태였던 것을 이번 스캔에서 발견해 반영, 개발 사이클
10배 단축 실측)·[[exm7777-accounting-codex-browser-automation]](finance, Codex+agent-desktop
+browser-use 조합으로 월말 회계 3배속, 2차 출처라 claimed) 2건 신규. Cognition $78B·Baseten
$30B 밸류에이션 급등과 OpenAI 모금목표 축소($90B→$20B)+분기손실 $13.5B는 특정 업무
자동화 사례가 아니라 투자·재무 뉴스라 각각 update 페이지로 반영. Claude Personal Finance
출시·IEEE Spectrum의 Claude 탈옥 취약점 비판도 제품 출시·보안 비판 기사라 use-case가
아닌 update 페이지로 반영. GTA6 비공식 PC 포트 개발자가 "Claude Opus 5.5 취약점을
악용"했다는 혐의로 체포된 사건은 피해 회사·경찰 확인이 모두 안 돼 뉴스레터 커뮤니티
화제로만 반영(위키 페이지화 보류).*

*2026-12-02 추가: [[microsoft-tokeneconomizer-coding-agent-cost-control]](Papers with Code trending, Claude Code 포함 3개 에이전트 실측)·[[nvidia-nooa-model-self-context-management]](NVIDIA 연구, NOOA 하네스) 2건 신규 — 둘 다 논문 경로(Papers with Code trending)로 포착, GitHub/오픈소스 구현이 있어 재현 가능성 기준을 충족.*

*2026-12-07 추가: [[benai-claude-video-editing-remotion-higgsfield]](Ben AI, Claude Skill+
Remotion/Whisper/HyperFrames/Higgsfield 체인으로 영상편집 6단계 자동화, anecdotal) 1건
신규. Papers with Code trending 1위 "Freehand"(Microsoft, Codex·Claude Code·Gemini CLI
하네스 능가)는 이미 [[freehand-minimal-agent-harness-benchmark]]로 반영된 상태라 중복
제외. Gemini API 대화중 시스템명령어 갱신·swyx의 "AI Systems Engineering" 제약이론
에세이는 특정 업무자동화 사례가 아니라 각각 update·concept 페이지로 반영. Mistral Vibe
HN 평가(복잡한 코딩은 Opus가 우위, 하네스 품질 불만)와 암호학 공동성명 후속 커뮤니티
추측(ecdlp.live 등)은 기존 update 페이지에 후속 절로만 추가.*

*2026-12-11 추가(193→195건): [[openai-mazda-astra-automotive-design]](OpenAI 공식 사례,
GPT-6 Astra가 Codex 환경에서 CAD/CFD 툴을 직접 조작해 자동차 부품 설계, 시뮬레이션
기준 실측)·[[claude-codex-mailbox-review-workflow]](DEV Community, 작성-리뷰 역할
분리 1인 사례, anecdotal) 2건 신규. Papers with Code trending의 "MiniMax Code"(Claude
Code 동급 품질 57% 적은 토큰)·Anthropic 자체 "Unhobbling Agent Harnesses"(시스템
프롬프트 80%+ 제거, 비용 실측)는 재현 가능한 업무 자동화 "사례"가 아니라 하네스 설계
원칙 확인이라 [[freehand-minimal-agent-harness-benchmark]] 후속 절로 반영(use-case
미승격). 같은 trending의 "HarnessTax"(arXiv:2612.05657)는 2026-09-16에 이미 페이지화된
동일 연구([[harnesstax-coding-agent-harness-cost-benchmark]])의 재상정으로 판단해 중복
제외. "Nanolize Code with Agents"·"Introducing Theta"는 우리 관심사(에이전트 업무
자동화) 대비 신규성·적합도가 낮아 스크리닝만 하고 미반영.*

*2026-12-12 추가(195→196건): [[robimoller-atlas-claude-code-codebase-visualization]]
(개인 개발자, Claude Code 플러그인으로 코드베이스를 C4모델 컨테이너 그래프로 시각화,
HN front page #4·358점, 저자가 "깊이 한계" 직접 보고, anecdotal) 1건 신규. Papers
with Code trending의 "Can Coding Agents Build Search Engines?"(벤치마크 논문)·
"REMORY"(신경망 메모리 압축, 학습 필요)는 재현 가능한 업무 자동화 사례가 아니라
미승격. Hardman의 "심층 협업" 연구(84%·45%·23% 효과크기)는 특정 도구의 업무자동화
사례가 아니라 협업 방법론이라 [[ld-deep-collaboration-vs-cycling-framework]] concept
페이지로 반영(use-case 미승격).

*2026-12-13 추가(병렬 세션 소급분, 같은 2026-12-11~13 구간을 독립 스캔): [[minimax-code-harness-efficiency]]
(Papers with Code trending, MiniMax 자체 벤치마크로 Claude Code 대비 토큰 57% 절감 주장,
claimed) 1건 신규 — 발행일은 12-08이나 트렌딩 포착은 이번 스캔(12-11~13 백필). "Search
smuggling" 연구(Dan Shapiro, HN 665점, 11모델 1,075회 실측)는 리서치 에이전트의 편향
문제를 다뤄 재현 가능한 방법론이지만 특정 업무자동화 사례가 아니라
[[search-smuggling-ai-agent-biased-research]] concept 페이지로 반영. OpenAI abc 추측·
Schanuel·확장 리만가설 증명 주장, GPT-6.3 Astra 출시, TRACE Act 발의, Anthropic Risk
Report 갱신(Model 7)·Claude Duet GA 확대·49만명 연구는 전부 지속적 사실(모델 출시·규제·
기업 전략)이라 update 페이지로 반영.

*2026-12-14 추가: [[lovable-multi-agent-vibe-coding-engineering]](Latent Space × Syntax.fm,
Lovable CTO 인터뷰 — 멀티에이전트 경쟁+컴퓨트 포크로 바이브코딩 SaaS 엔지니어링, ARR
$600M·밸류 $13B, claimed)·[[binary-ninja-ai-agent-hdcp-firmware-research]](Binary Ninja
연구원, AI 에이전트가 모니터 펌웨어 814건을 분석해 HDCP 2.x 개인키 12개 복구·실기기
검증까지 자율 수행, measured) 2건 신규.*
