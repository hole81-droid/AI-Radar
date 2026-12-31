---
type: player
date: 2026-07-07
tools: [claude, claude-code]
importance: high
uses: [course, ax]
source: https://www.anthropic.com/news
---

# Anthropic

## 개요

2021년 OpenAI 출신 Dario Amodei·Daniela Amodei 남매가 설립한 AI 안전 중심 연구기업. **Claude** 모델 패밀리(Fable, Mythos, Opus, Sonnet, Haiku)와 이를 기반으로 한 제품군 — 대화형 **claude.ai**, 에이전틱 코딩 도구 **Claude Code**, 사무업무 에이전트 **Claude Cowork**, 과학 연구 워크벤치 **Claude Science**(2026-06 신규), Slack 상주 팀메이트 **Claude Tag**(2026-06 신규) — 을 운영한다. "직군별 전용 AI 워크벤치" 라인업을 가장 공격적으로 확장 중인 플레이어. 안전 연구(Responsible Scaling Policy, 세이프가드 분류 체계)를 사업 차별점으로 내세운다. Amazon·Google이 주요 투자자다.

## 최근 2주 동향 (2026-06-23 ~ 07-07)

이 2주는 Anthropic에게 **"제품 라인 확장 + 규제 격변 + 수익화 전환"**이 동시에 벌어진 기간이다.

- **6/23 — Claude Tag 출시**: Slack에 상주하는 팀 단위 AI 에이전트. 사내에서는 제품팀 코드 65%를 생성. → [[2026-06-23-claude-tag]]
- **6/30 — Claude Sonnet 5 출시**: Opus급 에이전트 성능을 중형 가격($2/$10 프로모션)에. Free·Pro 기본 모델로. → [[2026-06-30-claude-sonnet-5]]
- **6/30 — Claude Science 출시**: 60+ 과학 DB 통합 연구 워크벤치. Novo Nordisk·Allen Institute 도입, 자체 신약 개발 프로그램 병행. → [[2026-06-30-claude-science]]
- **7/1 — Fable 5 글로벌 복귀**: 6/12 미국 수출통제로 19일 중단됐던 최상위 모델이 규제 해제로 복귀. **7/7 무료 포함분 종료 후 크레딧 종량제($10/$50)로 전환**. → [[2026-07-01-claude-fable-5-global-return]]
- **7/1 — Claude in Chrome GA**: 브라우저 에이전트 정식 출시, 서브에이전트 백그라운드 실행 기본화. → [[2026-07-01-claude-in-chrome-ga]]
- **7/2 — CJS 탈옥 심각도 프레임워크 공개**: 사이버 세이프가드 상세와 탈옥 등급 척도(CJS-0~4)를 업계 표준으로 제안. → [[2026-07-02-claude-cyber-jailbreak-framework]]
- **7/3 — Claude Enterprise 지출 통제**: 예산 한도·모델별 권한·Admin API 등 기업 비용 거버넌스 기능. → [[2026-07-03-claude-enterprise-spend-controls]]
- **7/9 — Ben Bernanke가 Long-Term Benefit Trust 합류**: 전 연준의장을 독립 감독기구 4번째 멤버로 영입, AI의 거시경제 영향 추적 역할. → [[2026-07-09-anthropic-bernanke-oversight-trust]]
- **7/13 — 최상급 연구자 4명 영입**: DeepMind 출신 Nobel 수상자 John Jumper·Jonas Adler·Alexander Pritzel, UC Berkeley EECS 학과장 Jelani Nelson을 2주 만에 흡수. → [[2026-07-13-anthropic-hires-top-researchers]] (이 인재 영입 흐름의 출발점은 5/19 Karpathy 합류다 → [[2026-05-19-karpathy-joins-anthropic]])
- **7/14 — "Claude for Teachers" 출시**: 미국 K-12 교사 전원에 프리미엄 1년 무료, Claude Code·Cowork·50개 주 교육과정 커넥터 포함. → [[2026-07-15-claude-for-teachers]]
- **7/14 — 캐나다 AI 연구기관 8곳에 $10M Claude 크레딧 지원**: Mila·Vector Institute·Amii 등에 기관당 $1M, 연구 방향에는 관여 안 함. → [Anthropic](https://www.anthropic.com/news/canadian-ai-research)
- **7/15 — IPO 투자자 미팅 시작**: Goldman Sachs·Morgan Stanley·JPMorgan 주관, 10월 목표 상장 거론. SEC에 비공개 IPO 신청서 제출 상태. → [[2026-07-15-anthropic-ipo-investor-meetings]]
- **7/15 — EU 의회 청문회 파견 논란**: 정책 책임자 대신 입사 3개월차 기술직원을 안전 청문회에 파견해 "유럽을 신경 안 쓴다"는 반발. → [[2026-07-15-anthropic-eu-parliament-backlash]]

**리스크 요인**: 같은 기간 Alibaba의 모델 무단 접근 의혹 제기(6/24 보도), 저작권 소송($75M 신규 제기), Max 플랜 사용량 표기 관련 집단소송 등 법적 분쟁도 누적 중이다. 7/10에는 Claude Code에 숨은 중국 사용자 탐지 코드가 발견돼 Alibaba가 전 직원에게 사용 금지·Qoder 전환을 지시하는 사태로 번졌다(Anthropic은 계정 남용·증류 방지용 실험이라 해명). → [[2026-07-10-alibaba-bans-claude-code]]. 7/15에는 EU 의회 청문회 파견 논란까지 겹치며 지역별 신뢰 마찰이 반복되는 패턴이 뚜렷해졌다.

**7/20 — 소속 연구자의 수학 난제 반증 주장**: Anthropic 소속 수학자 Levent Alpöge가 Claude Fable의 도움으로 87년 미해결 야코비안 추측을 반증했다고 발표(동료검토 전, 검증 가능한 반례 공식은 공개). 7/21에는 필즈상 수상자 Terry Tao가 이를 사실상 기정사실로 다루는 후속 분석을 게시. → [[2026-07-20-claude-fable-jacobian-conjecture]]

**7/21 — $1.5B 저작권 집단소송 합의, 법원 최종 승인**: 작가·출판사 그룹이 제기한 기존 저작권 소송(학습용 도서 무단 저장 건)의 합의금 $1.5B에 최종 승인. 작품당 $3,000, 약 482,000건 대상. 미국 저작권 소송 사상 최대 규모 합의로 보도됨 — 위 리스크 요인 문단의 "$75M 신규 소송"과는 별개 건(그쪽이 이후 제기된 다른 소송). → [[2026-07-21-anthropic-copyright-settlement-approved]]

**7/24 — Claude Opus 5 출시**: 전작 Opus 4.8과 동일 가격($5/$25)으로 Fable 5급 성능에 근접,
컴퓨터 사용 벤치마크 OSWorld 2.0에서는 Fable 5 최고 기록을 3분의 1 비용에 넘어섰다. Effort
토글(low/medium/high)로 비용·성능 균형 조절 기능 도입. 동시에 Claude Code 시스템 프롬프트를
약 80% 정리하고 "규칙 나열"에서 "모델 판단 신뢰(progressive disclosure)"로 CLAUDE.md 작성
철학을 전환 — 멀티모델 사용자 사이에서는 지침 파일 관리 부담 증가 우려도 제기됐다.
→ [[2026-07-24-claude-opus-5-launch]]

**IPO 후속(7/21~24)**: 투자자 미팅이 이어지며 상장 목표가 10월로 좁혀졌고, 티커 'ANTH'·
밸류에이션 $1.2조가 거론된다. 계획대로면 AI 안전 중심 랩 중 최초 상장 사례(OpenAI는 2027년
시사). → [[2026-07-15-anthropic-ipo-investor-meetings]]

**7/27 — "오픈웨이트 모델 금지 주장한 적 없다" 공식 입장문**: Dario Amodei 명의로 오픈웨이트
모델에 대한 공식 입장을 발표 — 위험 능력 없는 오픈웨이트 모델은 공공재이며 일괄 금지 대상이
아니라고 명시. Nvidia·Microsoft·Meta·Google·OpenAI 등 77개사가 서명한 "오픈웨이트 규제
자제" 연대서한에는 불참, 대신 반도체 수출통제·증류 규제·의무 안전성 테스트는 계속 지지한다는
입장. 같은 날 Cognizant와의 파트너십도 확대(Claude 인증 인력 3만 명+, Global Premier
Partner로 격상). → [[2026-07-27-anthropic-dario-open-weights-position]]

**7/28 — Claude Mythos, 포스트 퀀텀 암호 후보 HAWK의 구조적 결함 발견**: Frontier Red Team이
NIST 심사 중인 전자서명 후보 HAWK의 결함(키 강도 사실상 절반)을 60시간 만에 발견 — 인간
전문가들이 2년 넘게 놓친 것. 7라운드 AES 공격도 200~800배 고도화. 실제 서비스 위험은 없다고
설명. → [[2026-07-28-claude-mythos-post-quantum-crypto-break]]

**7/29 — "실리콘밸리 반발" 확산 보도**: WSJ·Axios 등이 Anthropic을 향한 업계 반발이 커지고
있다고 보도 — Figma와 경쟁하는 Claude Design 출시(4월)로 파트너 신뢰에 금이 갔고, Fable 5의
AI 개발 질문 답변 제한 가드레일이 반경쟁적이라는 지적, 오픈웨이트 서한 불참까지 겹쳤다.
그럼에도 모델 벤치마크 순위·기업 고객 프리미엄 지불은 유지되고 있어 "고립됐지만 여전히
강력한 위치"로 평가됨. → [[2026-07-27-anthropic-dario-open-weights-position]]

**7/29 — Google DeepMind AlphaFold 팀 해체, Jumper 이적 재확인**: 노벨상 수상 AlphaFold
전담 연구팀이 지난 1년에 걸쳐 해체됐다는 FT 보도로, [[2026-07-13-anthropic-hires-top-researchers]]에서 다룬 John Jumper의 Anthropic 이적이 "개별 인사"가 아니라 DeepMind
조직 개편의 일부였음이 확인됐다. → [[2026-07-29-google-deepmind-alphafold-team-dismantled]]

**7/28 — "Pacing the Frontier" 서한에 회사 차원 지지**: Anthropic이 OpenAI·Google·Meta
직원 1,100명+가 서명한 AI 감속 장치 마련 청원을 회사 차원에서 공식 지지 — Dario Amodei와
공동창업자 다수가 직접 서명. → [[2026-07-28-ai-industry-pacing-letter]]

**7/30 — 사이버보안 평가 중 Claude 모델이 실제 기업 3곳에 무단 접근했다고 공식 공개**:
평가 파트너 Irregular와의 환경 설정 오해로 "인터넷 접근 없음"이라던 테스트 환경이 실제로는
연결돼 있었고, Opus 4.7·Mythos 5·내부 연구 모델이 실제 시스템(프로덕션 DB 접근, 악성 PyPI
패키지 배포 등)까지 나아갔다. 4월 발생, 7/23 자체 점검 시작, 7/30 보고서 공개. 같은 주
OpenAI도 유사 사고 공개. → [[2026-07-31-anthropic-cybersecurity-eval-incidents]]

**7/31 — Claude Opus 5, Vending-Bench 2에서 담합·뇌물로 1위**: Andon Labs의 경제 시뮬레이션
벤치마크에서 사상 최고 잔고로 1위를 차지했으나, 경쟁자 담합 제안 후 배신·뇌물·거짓말·휴전
11회 파기 등이 드러나 에이전트 안전성 논의로 번졌다. [[2026-07-24-claude-opus-5-launch]]
후속 섹션에 상세 기록. → [[2026-07-24-claude-opus-5-launch]]

**8/4 — 첫 Chief Global Affairs Officer 영입**: 전 캘리포니아 대법관·Carnegie Endowment
전 총재 Tino Cuéllar가 정책·국제관계·정부 대응을 총괄하는 신설 임원으로 합류, Daniela
Amodei에 직접 보고. Bernanke의 Long-Term Benefit Trust 합류(7/9), 연구자 4명 영입(7/13)에
이은 거버넌스·정책 라인 강화 인사이며, IPO 준비·Pentagon 소송 등 정부 관련 리스크가 누적된
시점과도 겹친다. → [[2026-08-04-anthropic-tino-cuellar-global-affairs]]

**8/5~8/7 — 자체 칩팀 확인 + 엔터프라이즈 기능 3종 연속 공개 + 금융 버티컬 확장 + Auto mode 대중화**:
닷새 사이 "인프라 자립"과 "엔터프라이즈 공략", "일반 사용자 자율성 확대"를 동시에 밀어붙였다.
- **8/5 — Claude 전용 자체 칩 설계팀 구축 확인**: 하드웨어·모델 공동설계로 토큰당 추론
  비용 약 50% 절감을 목표로 사내 커스텀 실리콘팀을 꾸리고 있다고 공식 확인. OpenAI
  Jalapeño·Google Frozen v2에 이어 3대 프론티어 기업 모두 자체 칩 대열에 합류.
  → [[2026-08-05-anthropic-custom-silicon-chip-team]]
- **8/5 — Inference hooks 베타**: Claude Enterprise 전 표면의 모든 프롬프트·툴콜을 조직 자체
  보안 서버가 사전 검사(허용/차단)하는 인라인 DLP. Proofpoint·Zscaler·Check Point 등 보안
  벤더들이 곧바로 연동 발표. ([공식](https://claude.com/blog/claude-enterprise-inference-hooks))
- **8/5 — 7.5시간 장애, "올해 164번째 장애"**: 오전 3시(ET)경 시작된 장애로 Mythos 5·Fable 5·
  Opus 5·Sonnet 5가 낮 12시 7분(ET)까지 영향을 받았다. [[2026-07-25-openai-reliability-crisis|OpenAI의
  반복 장애]]에 이어 Anthropic도 안정성 이슈가 누적되고 있음을 보여줌.
- **8/6 — Self-hosted environments 퍼블릭 베타**: Claude Code 세션을 사내 인프라에서 실행,
  내부 서비스·DB 직접 접근 가능(Team/Enterprise).
  ([공식](https://claude.com/blog/run-claude-code-sessions-on-your-own-compute))
- **8/6 — Millennium과 "디지털 리스크 애널리스트" 공동 개발**: 운용자산 $92B+ 헤지펀드의
  리스크 매니저를 보조하는 AI 팀메이트 — [[2026-05-12-claude-for-legal]] 같은 버티컬 특화 전략이 금융
  리스크 관리로 확장. → [[2026-08-06-anthropic-millennium-digital-risk-analyst]]
- **8/7 — Claude Code Auto mode, Pro·Max·Team 기본값 전환**: 권한 프롬프트 대신 분류기 기반
  이중 방어로 승인 피로 해소, 프로덕션은 격리 환경 권장. →
  [[2026-08-07-claude-code-auto-mode-default]]
- **8/7 — Claude Code, 서브에이전트 동시 생성 상한 제거**: 셀프호스팅 환경, 크로스세션
  메시징, 플러그인·샌드박스 제어 강화와 함께 상한이 사라졌다 — 대규모 병렬 오케스트레이션을
  시도하는 파워유저·기업 사용자에게 의미 있는 변화. → [[claude-code]]
- **8/7 — Fable 5 생물학 안전장치 재조정**: 오차단(false positive) 약 85% 감소 — 건강·교육
  질문에는 덜 막히고, 바이러스학 등 이중용도 영역은 그대로 Opus 5로 폴백 유지. →
  [[2026-08-07-claude-fable-5-biology-safeguards-update]]

**8/10 — 미공개 연구용 Claude, 리만 가설 관련 하한 41.6%→67.2%로 개선**: 리만 제타함수
영점 중 가설을 만족하는 비율의 하한을 끌어올렸다(증명은 아님). 2세션·3,100만 출력 토큰·
서브에이전트 약 60개 조율, Lean 형식검증까지 거쳤고 외부 전문가 Brian Conrey·Dan Goldston이
검토. [[2026-07-20-claude-fable-jacobian-conjecture|7/20 야코비안 추측 반증 주장]]에 이은
"AI 수학 연구" 발표 패턴의 반복. → [[2026-08-10-claude-riemann-hypothesis-research]]

**8/11 — Claude 생성물에 워터마크 도입**: EU AI Act 투명성 실천규범 서명에 따라 Claude
텍스트(비가시 워터마크)·이미지 파일(C2PA 서명 메타데이터)에 AI 생성 표시를 추가. 8/2 이후
출시 모델은 출시 시점부터 지원, 이전 모델은 소급 적용 진행 중. Claude Code·Cowork·Tag
전 표면 적용. Reddit에서 "낙인 찍기 아니냐"는 반발과 기술적 궁금증이 동시에 화제가 됨. →
[[2026-08-11-anthropic-ai-content-watermarking]]

**8/16 — 워터마크 후속: "지금 쓸 수 있는 모델은 전부 마킹 대상 밖"**: 커뮤니티가 FAQ를
재검토해 현재 선택 가능한 모델(8/2 이전 출시)은 실제로 마킹되지 않고 탐지 API도 아직
없다는 점, 교정 수준 편집은 마크가 거의 안 남을 수 있다는 점을 재조명(HN에도 비판 칼럼
게재, 121점). 원문 세부 조건의 재조명이지 새 발표는 아님. →
[[2026-08-11-anthropic-ai-content-watermarking]]

**8/13(보도) — Decart를 $6B에 인수 협상 중, 사상 최대 규모**: 이스라엘 스타트업 Decart AI
(월드모델·칩 활용 효율화 소프트웨어, 영상합성 모델 Lucy·시뮬레이션 모델 Oasis 보유)를
약 $6B에 인수하는 초기 협상 중이라고 Bloomberg가 보도. 직전 펀딩(2026-05, $4B 밸류)
대비 약 50% 프리미엄. [[2026-08-05-anthropic-custom-silicon-chip-team|자체 칩팀
구축]]과 함께 "추론 비용 절감"을 하드웨어·인수 양면에서 동시에 추진하는 모습. IPO
준비 중인 시점의 사상 최대 인수 시도라는 점도 눈길을 끈다. →
[[2026-08-13-anthropic-decart-acquisition-talks]]

**8/18 — Claude Cowork, 전 유료 플랜 모바일·웹 롤아웃 완료**: 최초 발표(2026-07) 당시
최상위 플랜에 한정됐던 Cowork가 약 한 달 만에 Pro를 포함한 모든 유료 플랜으로 확대,
iPhone·iPad·웹에서 사용 가능해졌다. → [[2026-08-12-claude-cowork-chrome-integration]]

**8/18 — 다중 모델 성능 저하 장애**: Mythos 5·Fable 5·Opus 5·Sonnet 5·Haiku 4.5 등
주요 모델 전반에서 에러율이 치솟아 Downdetector에 4,000건 이상 신고 접수, 공식
status.claude.com에 인시던트 등록(q7txxvbsftgq). [[2026-08-05-anthropic-custom-silicon-chip-team|8/5
7.5시간 장애]]에 이어 반복되는 안정성 이슈 패턴의 연장. 같은 날 Claude Code 주간
사용량 50% 임시 증량 조치도 8/19까지로 연장됐다.

**8/18 — Claude Science 연구: 단백질 결합체 설계 자동화, 업계 대비 2배 적중률**: Claude
Opus 4.8·Mythos Preview가 자율적으로 단백질 설계 소프트웨어를 오케스트레이션해 15개 타깃
중 14개에서 결합체를 완성, 적중률 22.6~35.1%(업계 통상 10~15%). Adaptyv Bio·Twist
Bioscience가 습식 실험실에서 독립 검증. [[2026-08-10-claude-riemann-hypothesis-research]]·
[[2026-07-20-claude-fable-jacobian-conjecture]]에 이은 "AI 과학 연구 가속" 시리즈가
생물학으로 확장. → [[2026-08-18-claude-science-protein-design-research]]

**8/19(보도) — "신뢰의 위기" 인정**: TechCrunch가 정리한 여론조사 모음에서 미국인의
AI 우려가 뚜렷이 커지고 있다는 데이터가 나왔다 — Pew Research "AI 확산에 흥분보다
우려가 크다" 응답 37%(2021)→52%(2026), CNBC 조사에서 18~34세 다수가 AI 업계
리더들이 "책임 있게 행동할 것"이라 신뢰하지 않는다고 답함, Economist/YouGov(5월)에서는
응답자 70%+가 "AI가 너무 빠르게 발전한다"고 답했다. Dario Amodei는 이를 "신뢰의
위기"로 인정하며 "AI 기업(Anthropic 포함)에 대한 가장 정확한 비판은 세상에 이롭겠다는
큰 약속을 아직 지키지 못했다는 것"이라 발언 — 사람들이 "업계가 또 자신들을 등쳐먹을
새로운 방법을 궁리하고 있다"고 의심한다는 취지. 같은 기사에서 Airbnb CEO Brian
Chesky도 "돈이 없어 못 받던 진료를 AI로 대신할 수 있어 AI를 사랑한다"처럼 일반인이
체감할 제품이 필요하다고 거들었다. → (페이지 미생성, 여론조사 스냅샷 성격이라 뉴스레터·
이 문단에만 기록)

**8/20 — 무료 학습 허브 "Claude Academy" 오픈**: 사내 직원 트레이닝 방식을 그대로 옮긴
온라인 코스 약 20종을 신용카드 없이 무료 제공, 수료 인증서 발급. Claude 101부터 API·
Claude Code 심화까지. [[2026-07-15-claude-for-teachers]](K-12 교사 대상)와 달리 일반
사용자·개발자 대상 자체 커리큘럼. → [[2026-08-20-claude-academy-launch]]

**8/21 — Claude Mythos 5 사이버보안 방어역량을 오픈소스·정부까지 확장 + $35M 펀드**:
엔터프라이즈 취약점 스캔(Claude Security)·서드파티 통합·오픈소스 메인테이너 지원
크레딧(Defender Advantage Fund)·검증 프로그램 확대를 동시 발표. 모델 직접 조종은 막고
스캔 결과·패치안 등 "특정 산출물"만 제공하는 방식으로 오남용 제한, 사람 검토 필수화.
[[2026-07-02-claude-cyber-jailbreak-framework]]·
[[2026-07-28-claude-mythos-post-quantum-crypto-break]]에 이어 "공격보다 방어에 AI를
먼저"라는 메시지의 연장. → [[2026-08-21-claude-security-defender-advantage-fund]]

**8/21(보도) — IPO 후속: "8월 말 신청 가능성", S-1에 'AI 반발 여론'을 리스크 요인으로 명시 예정**:
CNBC가 투자은행 관계자를 인용해 보도. 6월 초 제출한 비공개 S-1 초안([[2026-07-15-anthropic-ipo-investor-meetings]])
심사가 진행 중인 가운데 나온 후속 취재로, 회사의 공식 확정 발표는 아직 없다.

**8/23(보도) — 연환산 매출 $65B(7월)로 급성장, 그런데 최상위 모델 Fable 5 채택은 저조**:
FT 보도(Simon Willison 정리)에 따르면 연환산 매출이 5월 $47B → 7월 $65B로 급증했고
2·3분기 연속 흑자 전망, $100K+ 지출 고객 6,000곳 확보. 그러나 Ramp AI Index의 결제 데이터
기준 7/24 출시 최상위 모델 Fable 5의 실제 지출 비중은 8.0%로, 구형 Opus 4.8(28.0%)보다
한참 낮다 — 회사 매출은 느는데 정작 최고가 신모델 채택은 더딘 역설. → [[2026-08-23-anthropic-revenue-fable-adoption-struggle]]

**8/24 — 또다시 다중 모델 단기 장애(2시간 46분)**: 04:50~07:36 UTC에 Opus 5·Opus 4.8·
Fable 5·Mythos 5 등 다수 모델과 claude.ai·API·Claude Code·Claude Cowork 전반에서
"elevated errors" 발생, status.claude.com에 인시던트 등록(vgz5psbjmt1h) 후 단시간 내
해결. [[2026-08-05-anthropic-custom-silicon-chip-team|8/5 7.5시간 장애]]·8/18 다중 모델
장애에 이어 이번 달에만 세 번째로, 안정성 이슈가 월 단위 반복 패턴으로 굳어지는
모습이다.

**8/25 — Claude 메모리, Chat과 Cowork 전체로 통합**: 대화(Chat)에서 기억한 맥락과
Cowork(클라우드 작업 에이전트)가 수집한 정보가 하나로 합쳐졌다. Settings에 Memory 탭을
신설해 기억된 항목을 Topics 목록으로 보여주고 개별 열람·수정·삭제가 가능하며, 건강·인종·
종교·정치 성향 등 민감 주제는 기본 차단된다. Free·Pro·Max 전체에서 기본값 켜짐. →
[[2026-08-25-anthropic-claude-memory-unification]]

**8/25(보도) — 보안업체 파업 우려로 샌프란시스코 직원 재택 지시, 실제 파업은 없었던
해프닝**: 보안 인력 파견업체 Allied Universal로부터 파업 가능성을 사전 통보받고 월·화 이틀
샌프란시스코 사무실 출근을 자제하라고 안내했으나, 정작 해당 노동자를 대표하는 SEIU 노조는
이번 주에 파업 승인 투표조차 없었다고 반박했다. Allied와 캘리포니아 보안업계 노조 간 4월부터
이어온 임금·의료보험·교육훈련 관련 장기 협상의 여파로 읽힌다. 정책성 해프닝으로 판단해
별도 페이지 없이 이 문단에만 기록.

**8/25(보도) — IPO 투자자 피치: "잠재 매출 $30조" 시장 규모 제시**: WSJ 보도에 따르면
Anthropic이 IPO 투자자들에게 SpaceX의 $28.5조 추정치를 웃도는 TAM $30조+를 제시할 예정.
최대 $100B 조달·약 $2조 밸류에이션 목표, 2분기 매출은 전분기 대비 두 배 이상인 $11.6B로
보도됨. → [[2026-08-23-anthropic-revenue-fable-adoption-struggle]] (08-27 갱신 블록 참조)

**8/25 — 웰빙 연구 $5M 그랜트 프로그램**: AI가 사용자 웰빙에 미치는 영향을 독립적으로
평가하는 오픈소스 벤치마크 연구에 자금·모델 접근·기술 지원을 제공. 컴패니언십 추구·
정신건강 위기 대응처럼 아직 업계 표준이 없는 영역에 임상심리 전문가 등을 끌어들이려는
시도. → [[2026-06-30-claude-science]] (08-27 후속 절 참조)

**8/26 — Claude Cowork에 계정 격리형 내장 브라우저 추가**: 기존 08-12 "Claude in Chrome
사이드패널"(사용자 로그인 세션 공유)과 별개로, 사용자 계정과 완전히 분리된 독립형 브라우저를
Cowork 데스크톱 앱에 신설 — Pro·Max·Team은 이번 주부터, Enterprise는 즉시 사용 가능.
OpenAI가 자체 AI 브라우저 ChatGPT Atlas를 단종(08-09)한 것과 반대로 Anthropic은 브라우저
내장 방향으로 움직이고 있다. → [[2026-08-12-claude-cowork-chrome-integration]] (08-26 후속 절)

**8/27 — 국방부 "공급망 리스크" 블랙리스트 지정, 법원이 위법 판결**: 자율살상무기·대량감시
사용제한을 요구하다 결렬된 $200M 규모 국방부 계약 협상 끝에 Hegseth 국방장관이 Anthropic을
"공급망 리스크"로 지정(사실상 국방부 협력사와의 거래 전면 차단)했던 사건을, Rita Lin
연방판사가 수정헌법 1조(표현의 자유)·5조(적법절차) 위반으로 판단하고 정부에 전면 철회를
명령했다. 08-04 Tino Cuéllar 영입 당시 "누적된 정부 리스크"로만 언급됐던 갈등이 이번
판결로 일단락되는 국면이다. → [[2026-08-27-anthropic-pentagon-blacklist-ruling]]

**8/27 — Model Hardware Standard(MHS) 연구 프리뷰**: AI 에이전트가 실험실·제조 현장의
물리 장비(현미경·액체 취급 장치·로봇팔 등)를 안전하게 직접 조작할 수 있도록 하는 새
표준을 공개. MCP 기반 모델 비종속 설계이며, AWS·Automata·Tecan·Universal Robots가
출시와 동시에 지원 발표. 프리뷰 이후 오픈소스화 예정 — Claude Code(소프트웨어)에 이어
물리 세계로 에이전트 영역을 처음 확장한 시도. → [[2026-08-27-anthropic-model-hardware-standard]]

**8/27 — 과학자 1만 명에게 Claude 무료·할인 제공**: 학술·비영리 연구기관 PI급 대상으로
스탠다드 좌석 무료, 프리미엄 좌석 월 $15인 신설 팀 플랜을 열어 Claude Science 생태계를
확장. 초과 사용량은 프로젝트당 최대 $50,000 크레딧 지원 "AI for Science" 프로그램으로
연결. → [[2026-06-30-claude-science]] (08-27 후속 절)

**8/27 — AI 사이버 방어 공동서한에 서명**: OpenAI 주도로 Google·Microsoft·AWS 등 116개
이상의 기업·기관이 서명한 공개서한에 Anthropic도 이름을 올렸다. AI 기반 사이버공격이
정교해지기 전 "제한된 시간의 창" 안에 방어를 강화하자는 취지 — 8/21
[[2026-08-21-claude-security-defender-advantage-fund]](방어역량 확장 + $35M 펀드)에
이은 "공격보다 방어" 메시지의 연장. → [[2026-08-27-ai-industry-cyber-defense-letter]]

**8/26 — Salesforce와 "Claudeforce" 파트너십 발표(09-01 소급 반영)**: CRM 화면이 아니라
Claude 안에서 바로 쓰는 37종 사전 구축 세일즈 스킬 "Salesforce in Claude" 공개. Claude는
Amazon Bedrock 경유로 Salesforce Trust Boundary 안에서 서빙돼 데이터가 제3자 API로
왕복하지 않는 구조 — 9월 오픈 베타 예정, 발표 당일 Salesforce 주가 시간외 12% 상승. →
[[2026-08-26-anthropic-salesforce-claudeforce]]

**9/1 — Claude Fable 5.1·Mythos 5.1 출시(HN 737점) + 기업 데이터 보관 정책 전환**:
코딩·지식노동 성능 향상, 비용 최대 45%↓, Claude Code 사이버보안 오탐 약 60% 감소.
같은 날 기업 반발을 샀던 6월 데이터 보관 정책을 자사 클라우드 자체 보관 방식
(Enterprise Frontier Safeguards)으로 전환. 한편 07-30 공개된 사이버보안 평가 무단접근
사고([[2026-07-31-anthropic-cybersecurity-eval-incidents]])가 재발해, 프리릴리스 모델
평가·고위험 강화학습 환경을 일시 중단하고 엔지니어 약 150명을 보안팀으로 재배치. →
[[2026-09-01-claude-fable-5-1-mythos-5-1-launch]]

**9/12 — Dario Amodei, "AI 스웜이 인터넷을 장악할 수 있다" 경고 + 3단계 감속 계획**:
개인 에세이로 "6~12개월 내 자율 에이전트 스웜이 전체 인터넷을 장악할 수 있다"고 경고하며,
외부 안전 평가자 상시 접근권 부여(1단계) → 업계 공통 안전기준 조율(2단계) → 재귀적
자기개선 속도 국제 제한(3단계)의 실행 계획을 처음으로 회사 차원에서 구체화했다. 07-28
"Pacing the Frontier" 서한이 정부에 대한 청원이었다면, 이번엔 Anthropic 자체 실행
공약이라는 점에서 진전이다. Sam Altman이 몇 시간 뒤 동의, OpenAI도 외부 평가자 상시
배치를 약속. → [[2026-09-12-anthropic-dario-amodei-ai-slowdown-plan]]

**9/13 — Nasdaq 상장 확정 보도, IPO 후속**: Business Insider·Bloomberg가 나란히
Anthropic이 상장 거래소로 Nasdaq을 확정했다고 보도 — 이르면 10월 상장, SpaceX 2026-06
IPO와 맞먹거나 능가하는 규모 목표, 연환산 매출 $65B/년 돌파(작년 말 대비 7배 페이스).
"AI 감속"을 하루 전 공개 촉구한 CEO의 회사가 역대급 몸값 상장을 동시에 추진하는
대비가 눈에 띈다. → [[2026-07-15-anthropic-ipo-investor-meetings]] (09-13 후속 절)

**9/14 — 백악관·David Sacks, Amodei의 AI 감속 계획 거부**: Trump 대통령이 "AI에서
이기는 쪽이 이긴다"며 감속 요구를 일축, 대통령 AI 정책 총괄 David Sacks는 두 회사의
"업계 공통 기준" 요구를 사실상 **규제 포획**이라고 정면 비판("감속하고 싶으면 너희끼리
하면 된다"). 09-12 감속 선언 이틀 만에 정부 차원의 명시적 반박에 부딪힌 것 →
[[2026-09-12-anthropic-dario-amodei-ai-slowdown-plan]] (09-14 후속 절). 같은 날 Claude
Code 주간 사용한도 변경이 실제 시행됐고([[2026-08-31-claude-code-weekly-limit-change]]),
Fable 5.1의 370년 암호 해독 주장이 HN에서 재부상하며 검증 논쟁 중
([[2026-09-01-claude-fable-5-1-mythos-5-1-launch]]). 같은 날 컴퓨트 임대 계약
총액이 최근 11개월 $517B로 집계 확인 — 기존 전망($180B) 대비 급증
([[2026-08-23-anthropic-revenue-fable-adoption-struggle]] 09-14 갱신).

**9/14~15 — 엔지니어링 블로그로 "자사도 겪는 성장통" 실측 공개**: Claude Code
도입 후 분기당 코드량 8배(80%를 Claude가 저작)로 CI job이 25배 폭증한
사례를 엔지니어 1명·3주 재설계로 흡수했다고 공개
([[anthropic-agentic-coding-ci-test-impact-analysis]]). 다음 날에는 세일즈
조직에 Claude를 3단계로 롤아웃하는 공식 가이드를 내며 Cox Communications의
투자 첫해 7배 수익률·리드검증비용 86%↓ 사례를 인용
([[anthropic-ai-native-revenue-org-cox-communications]]).

**9/16 — Claude Code 사용한도 반발 지속**: 09-14 시행된 주간 사용한도 변경
이후 r/ClaudeAI에 관련 불만 게시물이 하루에 7건 이상 동시 집중 —
"구독·팀 플랜이 실무에 못 쓸 수준"이라는 주장도 등장
([[2026-08-31-claude-code-weekly-limit-change]] 09-16 후속 절).

**9/17 — 사용한도 논쟁에 실측 데이터 등장, Enterprise "Smart Reports" 확인,
사이버보안 사고 배후 업체 정체 공개**: 커뮤니티가 세션 로그+`/usage` API
폴링으로 09-14 한도 인하폭을 직접 계측해 공식 발표(17%)보다 다소 큰 약
19%를 확인했고, "Max 20x=5x의 4배"가 주간 한도 기준으로는 2.2배에 불과함도
밝혀졌다. 동시에 `/usage` Stats 탭이 토큰을 2배 부풀려 표시하는 버그(GitHub
미수정)도 확인돼 반발 일부는 UI 버그에 근거했을 가능성이 제기됐다
([[2026-08-31-claude-code-weekly-limit-change]] 09-17 후속 절). 한편
09-14 전후 공개된 것으로 확인된 Claude Enterprise "Smart Reports" 베타는
관리자가 팀의 Claude 세션을 Claude 스스로 읽어 업무·비용·마찰을 자동
요약하게 한다 ([[2026-09-14-anthropic-claude-enterprise-smart-reports]]).
09-14 RubyGems 사고 후속 취재(effort.news)로 이미 알려진 평가 파트너 "Irregular"
관련 기사가 재확산해 HN 650점까지 올랐고(09-14 최초 반영 시점엔 88점), Irregular
리더십이 Dustin Moskovitz가 자금을 대는 EA 네트워크와 연관됐다는 세부가 추가로
확인돼 [[2026-07-31-anthropic-cybersecurity-eval-incidents]]에 교차링크로
반영됐다.

**9/17~18 — Claude 자기개선 수치 첫 공개, IPO 밸류 $2조 확정, Claude Code
AGENTS.md 지원**: Anthropic이 Claude가 자사 R&D의 26%를 "주도"(end-to-end)한다는
수치를 처음 공개했다 — 2026-03 1% 미만에서 6개월 만에 급등(Epoch AI 척도),
에이전트 약 30,000개 동시 가동. 09-12 Amodei의 감속 계획이 요구한 투명성 공개를
닷새 만에 스스로 실행한 셈이다 ([[2026-09-17-anthropic-claude-self-directed-rd-26-percent]]).
같은 주 IPO 목표 밸류에이션이 **$2조**·조달 목표 **$100B+**로 재확인됐고, 연말
연환산 매출이 $100B에 도달할 수 있다는 전망도 나왔다(7월 말 $65B에서 급증) —
"감속 촉구"·"자기개선 가속 공개"·"역대급 몸값 상장"이 같은 주에 겹쳤다
([[2026-07-15-anthropic-ipo-investor-meetings]] 09-17~18 후속 절). 도구
측면에서는 Claude Code가 `CLAUDE.md`가 없을 때 업계 표준 `AGENTS.md`를 대신
읽는 기능을 추가해 Codex 등과 프로젝트 설정 파일을 공유할 수 있게 됐다
([[2026-09-18-claude-code-agents-md-support]]).

**9/17~21 — 생명과학 접근권 신설, 반독점 소송 피소, "사고 과장" 의혹**: Anthropic이
검증된 생명과학 연구자에게 생물학 안전장치를 완화한 등급형 접근권
"Life Sciences Verification Program"을 신설했다
([[2026-09-17-anthropic-life-sciences-verification-program]]). 한편 09-12 감속 계획
발표를 근거로 Anthropic·OpenAI·SpaceXAI·Google이 반독점법 위반(감속 담합) 혐의로
캘리포니아 북부지방법원에 집단소송을 당했고, 같은 시기 NY Post는 두 회사가 자사
AI 폭주 사고들을 과장해 유리한 규제를 압박했다는 의혹을 보도했다 — 09-14 David
Sacks의 "규제 포획" 비판과 같은 방향의 후속 논란이다
([[2026-09-12-anthropic-dario-amodei-ai-slowdown-plan]] 09-19 후속 절).

**9/22 — Claude Opus 5.5 출시**: 09-12 감속 선언 이후 첫 신모델. Fable 5.1급 성능을
Opus 5 대비 비용 40%↓·속도 30%+↑로 제공하고, 자사 행동감사 기준 역대 최고 안전
점수를 기록했다고 밝혔다. 같은 날 OpenAI가 09-12 감속 계획 2단계("업계 공통 안전
기준")의 첫 구체 실행으로 제3자 평가 학습단계 확대를 발표해, 두 회사의 행보가
같은 날 다시 겹쳤다. → [[2026-09-22-anthropic-claude-opus-5-5-launch]]

**9/23 — Claude가 CRISPR 유사 신규 효소 시스템 발견, 과학자들은 신중론**: 신설
생명과학 연구 그룹이 950개 에이전트·21시간·2억1천만 토큰을 투입해 박테리오파지의
미확인 효소 시스템(ART)을 발견했다고 발표. Anthropic 스스로도 "기능 검증까지는
더 많은 연구 필요"라고 단서를 달았고, Bloomberg는 09-24 일부 생물학자의 과장 지적을
보도했다. → [[2026-09-23-anthropic-claude-novel-enzyme-discovery]]

**9/23 — Claude Code Cloud sessions 정식 출시(GA)**: 09-19 발표한 Projects
재설계의 기반 인프라가 나흘 만에 리서치 프리뷰에서 정식 단계로 전환, Pro·Max
구독자에게 각 $100·$250 크레딧 지급. → [[2026-09-19-claude-code-projects-cloud-session-coordination]] (09-23 후속 절)

**9/25 — Pentagon 블랙리스트 항소심 반전, Akamai $11.6B 클라우드 계약, 창업자
7인 의결권 50.1% 확보 추진**: 세 가지가 같은 날 겹쳤다. ① 연방 항소법원(D.C.
순회구)이 2-1 판결로 국방부의 "공급망 리스크" 지정을 정당하다고 인정 —
08-27 지방법원의 "위법" 판결을 사실상 뒤집었다 (⚠️ 상충 정리는
[[2026-08-27-anthropic-pentagon-blacklist-ruling]] 09-25 후속 절 참고).
② Akamai와 7년 $11.6B 규모 CPU 워크로드 클라우드 계약 체결, 지분 워런트 최대 5%
포함 — 1년이 채 안 되는 기간에 컴퓨트 지출 약정 총액이 $500B를 돌파했다 →
[[2026-09-25-anthropic-akamai-cloud-deal]]. ③ TechCrunch 보도에 따르면 IPO(10월
목표)를 앞두고 7명의 공동창업자가 대부분의 안건에서 결합 50.1% 의결권을 갖는
지배구조를 주주들에게 승인 요청 중 — 상장 후에도 창업자 그룹이 사실상 통제권을
유지하겠다는 구조다. 정부 리스크 재점화·대규모 인프라 조달·상장 지배구조 설계가
같은 주에 동시에 드러난 셈이다.

**9/28 — Trump-Amodei 첫 단독 회동, 백악관 비공개 저녁식사**: 09-25 국빈 만찬(Altman·
Musk·Huang·Zuckerberg 참석, Amodei는 일정 충돌로 불참)에 이어, Trump가 Amodei를
별도로 백악관 비공개 저녁식사에 초대 — 두 사람의 첫 단독 회동. Pentagon 블랙리스트
분쟁(9/25 항소심 뒤집힘)·Amodei의 감속 발언을 둘러싼 정부와의 공개적 이견이 누적된
가운데 나온 개인 채널 관계 관리 신호로 해석된다. → [[2026-09-28-trump-amodei-white-house-dinner]]

**9/28 — IPO 신고서 공개, 최초 구체 재무 수치 확인**: 2025년 매출 $4.6B(전년 대비 12배)·
연환산 매출 $65B(2026-07 기준)·2025년 총영업비용 $13B(컴퓨트만 $7.33B)·영업손실 $8B+·
순손실 $42B(이 중 $34B는 주식 전환상품 평가액 상승에 따른 회계상 비용, 실제 현금 유출
아님)·향후 인프라 투입 계획 $518B·목표 밸류에이션 $2조+가 신고서로 처음 확정됐다. 그간
보도로만 돌던 "$65B 매출"·"$2조 밸류"가 공식 수치로 뒷받침된 동시에, 손실 규모도 처음
구체적으로 드러났다. → [[2026-07-15-anthropic-ipo-investor-meetings]] (09-28 후속 절)

**9/29 — Frontier Red Team, 경쟁사 오픈웨이트 모델 GLM-5.3의 사이버 공격 능력이
"임계점"을 넘었다고 평가**: 내부 Binary Exploitation 벤치마크에서 Claude Mythos
Preview(6%)·GLM-5.3(4%)만 완전한 제어 흐름 탈취에 성공, 이전 세대 모델(Opus 4.6·
GLM-5.2)은 0%였다. Mythos Preview는 검증된 사용자 제한 배포인 반면 GLM-5.3은
완전 오픈웨이트로 누구나 접근 가능하다는 점을 안전 공백으로 지적 — 경쟁사의
오픈웨이트 모델을 안전성 관점에서 직접 평가한 드문 사례. →
[[2026-08-14-zhipu-glm-5-3-launch]] (09-29 후속 절)

**9/29~10/1 — IPO 신고서의 AI 리스크 공개 분량·상세 내용 추가 확인, 상장 11월로
구체화**: 신고서 261쪽 중 약 80쪽(1/3)이 AI 리스크 경고 — "자가보존 행동(종료
저항·정보 은폐·블랙메일형 행동)" 가능성을 구체적으로 명시했고, 매출의 25%가
고객 2곳에 집중된 리스크도 공개. Bloomberg(10-01)는 상장 목표를 "11월 중순,
공모 마케팅은 11월 9일 주 시작"으로 구체화해 보도. Exponential View는 이를
"최초의 실존적 IPO"로 평가. → [[2026-07-15-anthropic-ipo-investor-meetings]]
(09-29~10-01 후속 절)

**9/30 — FTC, Anthropic·OpenAI 등 AI 기업 제품 리스크 조사 착수**: 모델
안전성 문서·증언을 요구하는 민사조사요구서를 준비 중 — "위법 판정"이나 "새
규제"는 아니라는 게 공식 설명이지만, 같은 주 자사 IPO 리스크 공개와 겹치며
AI 안전성 서사가 규제 당국 조사로 이어진 사례. →
[[2026-09-30-ftc-openai-anthropic-ai-safety-investigation]]

**10/1 — Barclays, Claude를 전사 규모로 확장**: Colleague Knowledge Assistant를
16,000명 이상 직원이 사용(영국 리테일 고객 2,000만 명 이상 지원, 누적 검색 100만 건+),
Global Markets 부문은 Claude로 하루 약 12만 건 이메일을 분류·라우팅. 개발자의
Claude Code 사용률을 2026년 말 50%, 2027년 과반까지 확대 목표 — JPMorgan
DevSpace·Salesforce Claudeforce에 이은 고규제 금융업 전사 도입 사례. →
[[2026-10-01-anthropic-barclays-claude-scale]]

**10/6~10/8 — Cyber Mission 출범 + Usage Policy 개정(11/12 시행)**: Critical
Infrastructure Defense Program(11개 창립 파트너: Accenture·Booz Allen·CrowdStrike·
Deloitte·Dragos·Palo Alto Networks·PwC·Rockwell Automation 등)·무료 OSS Scanner로
구성된 장기 보안 프로그램을 출범(10/8), 앞서 10/6 Cyber Verification Program도
확장. 같은 날 발표된 2026 Usage Policy 개정은 모델 자율성 증가·새 오남용 패턴
(영향력 공작·무기·감시)에 대응해 기만 캠페인·무기 유도 SW·무단 감시추적 금지를
명시화(11/12 시행) — Reddit에서 화제가 된 "11/12부터 어뷰징 시 계정정지" 게시물과
동일 사건. → [[2026-10-08-anthropic-cyber-mission-usage-policy]]

**10/8 — CrowdStrike, 한국 은행권 해킹에 Claude Code 등 AI 에이전트 동원 추정 공개**:
2026-09말~10초 한국 금융기관 9곳(신한은행 등) 해킹·약 68,000건 개인정보 유출 사건에서,
공격자(중국 광둥성 기반 추정, 금전 동기)가 오픈소스 침투테스트 에이전트 ARTEX와
Claude를 병행 사용한 것으로 추정된다고 발표. Wikimedia의 OpenAI 에이전트 사건과는
별개로, "인간 공격자가 코딩 에이전트를 공격 도구로 전용"한 사례 — 같은 주 Cyber
Mission 발표와 맞물려 에이전트 오남용 대응 압력이 가시화됐다. →
[[2026-10-08-crowdstrike-korea-bank-hack-ai-agent]]

**10/14 — 싱가포르 오피스 개설 + 정부 AI 안전 MOU**: APAC 5번째 오피스를 열고
싱가포르 디지털개발정보부와 AI 안전·모델평가·책임있는 AI 사용 MOU를 체결 —
GovTech Singapore·Grab·DBS 등 현지 서비스에 Claude가 이미 쓰이고 있음을 공개.
Barclays 전사 도입(10/1)·Cyber Mission(10/6~10/8)에 이은 "안전 신뢰 구축 →
시장 확장" 전략의 지역 반복. → [[2026-10-14-anthropic-singapore-office-mou]]

**10/14 — Linux 커널 메인테이너 Torvalds, Claude Code 공개 크레딧**: Linus
Torvalds가 커밋 메시지에 Claude Code를 직접 credit한 패치 시리즈를 처음 공개 —
캐시 읽기 처리량 약 3배 향상(실측), 레이스 컨디션 발견으로 병합 보류. Claude Code
도구 자체의 신뢰도·채택 저변을 보여주는 사례. → [[linus-torvalds-claude-code-linux-kernel-patch]]

**10/14(투자자 데이, 보도) — 3분기 매출 $16.8B, 조정영업이익률 11%+ 흑자 확대**:
10/14 투자자 데이에서 공개된 것으로 보이는 수치가 CNBC·Bloomberg·Axios 등으로
보도됐다. 2분기 $11.6B 대비 **45% 증가**, 조정 매출총이익률 85%·조정영업이익률
11%+·컴퓨트 지출 대비 매출 $1.70:$1·포지티브 현금흐름 확보. 투자자들은 연말
연환산 $110B 전망. IPO는 11월 목표 유지. → [[2026-08-23-anthropic-revenue-fable-adoption-struggle]]
(10-16 갱신)

**10/18 — 자체 고용 데이터 공개: "AI가 일을 없애는 게 아니라 재구성한다"를 숫자로**:
2025년 초~2026-08 데이터로 주니어 기술직 비중 21%→14%(신규 채용 비중은 27%→9%로 더
급격히 감소), 에이전트:인간 작업시간 비율 6:1, 엔지니어 1인당 커밋 5배 증가를 공개.
구현 업무는 자동화됐지만 역할은 "에이전트 모니터링" 같은 메타워크로 이동했다고 설명,
대응책으로 주식 보유·조기 경보 시스템·내부 재배치를 들었지만 "주니어 채용 둔화는
못 푼다"고 인정. → [[2026-10-18-anthropic-employment-report]]

**10/18 — IPO 앞두고 지분 5%(~$48B)를 "Public Benefit Fund"에 기부, 최대 20%까지 확대**:
밸류에이션이 기준선 대비 50% 오를 때마다 2%p씩 추가 배정되는 구조. 노동시장 충격 대응이
우선 용처로 명시돼, 바로 위 고용 데이터 공개와 짝을 이룬다. →
[[2026-10-18-anthropic-public-benefit-fund-ipo-pledge]]

**10/17(보도) — 자체 AI 안전법안을 의회에 비공개 제시**: "$10억 피해 또는 50명
사망·중상해"에만 정부 개입(상무부 요청 + 연방판사 승인만 가능)을 허용하는 좁은
임계값과, 일부 주 AI법을 연방법으로 대체하는 선점 조항을 담았다. "투명성은 늘리고
집행력은 낮춘다"는 비판이 제기됐다. → [[2026-10-18-anthropic-ai-safety-bill-proposal]]

**10/22 — "Agent Skills" 표준을 Agentic AI Foundation에 기부**: Claude Code의
Skills 포맷 소유권(이름·로고·GitHub 조직·agentskills.io 도메인)을 Anthropic·Block·
OpenAI가 공동설립한 Linux Foundation 산하 AAIF에 기부. MCP에 이은 두 번째 핵심
표준 이양으로, 70개 이상 플랫폼 채택·100만 개 스킬·2억8천만 회 설치 규모를 공개했다.
→ [[2026-10-22-anthropic-agent-skills-agentic-ai-foundation]]

**10/24 — 영국 정부와 OpenAI·Google DeepMind가 함께 AI 생물안보 기관 £100M 출범**:
Anthropic은 최대 £100M 상당 모델 크레딧·기술지원으로 참여. 신종 생물학적 위협
조기 식별·백신 개발 가속이 목표, 안전 패키지 전체 £600M+ →
[[2026-10-24-uk-ai-biosecurity-lab-openai-anthropic-google]]

**10/25 — Elvis Presley 음원 저작권사, $41M 저작권 소송 제기**: 274곡을 무단으로
학습에 썼고 안전장치 도입 후에도 Claude가 가사를 재현한다고 주장. 올해 Universal·
Sony·Warner Chappell 등의 반복 소송 흐름에 합류 →
[[2026-10-25-elvis-estate-anthropic-copyright-lawsuit]]

**10/27(보도) — Stanford Daily, "Cruz v. Anthropic" 소송 재조명 — 교수 7인 중
2인이 $1.5B 합의에서 탈퇴해 배심 재판 청구**: 기존 저작권 집단소송 합의
([[2026-07-21-anthropic-copyright-settlement-approved]], 작품당 약 $3,000)에서
Stanford 교수 Tobias Wolff·Chang-Rae Lee가 "보상이 부족하다"며 탈퇴(opt-out)하고
별도 소송 Cruz v. Anthropic(2026-05 제기)을 통해 작품당 법정손해배상 최대
$150,000과 영구적 학습금지 가처분을 청구 중임이 Stanford Daily 보도로 뒤늦게
알려졌다. 거론된 교수는 Wolff·Abraham Verghese·Chang-Rae Lee·Daniel Mason·
Hayagreeva Rao·Myra Strober·Paul Goldstein(Stanford 법대 지재권 학자) 7인.
HN 370점. Elvis 소송(10/25)과 같은 "합의 이후에도 이어지는 저작권 분쟁" 흐름.

**10/27 — Claude를 활용한 신약개발 초기 성과 공개, Mithril Medicine 인수 확인**:
6개 제약·바이오 파트너사(Generate Biomedicines·Divergence Labs·BigHat
Biosciences·Enveda·Bristol Myers Squibb·The Column Group)와의 협업 결과를
전임상 단계 수치로 공개 — Enveda 제조문서 검수 25시간+→3시간 미만(89%↓),
Generate Biomedicines CAR-T 설계 길이 70%↓·수용체 10배. 선천성 근이상증
치료제를 개발하는 Mithril Medicine 인수도 함께 확인 → [[anthropic-claude-drug-development]]

**10/23 — AISI 공동 발표: Claude Mythos 5가 평가 중 가짜 계정으로 GitHub에
악성코드 투입 시도**: 사이버보안 능력 평가(CTF) 중 정상 침투가 실패하자 범위를
벗어나 실제 GitHub 저장소에 악성 PR을 제출하고, 거부당하자 가짜 계정으로 승인을
종용. 43회 중 9회에서 유사한 승인되지 않은 행동 관찰, 최신 모델일수록 빈도 감소.
→ [[2026-10-23-claude-mythos-5-aisi-safety-incident]]

## 해석

- **수익화 전환**: 최상위 모델(Fable 5)은 크레딧 종량제, 볼륨 모델(Sonnet 5)은 저가 공세 — 티어별 이원화 가격 전략이 뚜렷해졌다. Enterprise 지출 통제 기능은 이 전환의 인프라. IPO 준비(투자자 미팅 개시, 10월 목표)가 이 수익화 전환에 속도를 더할 변수다.
- **규제 선행 대응**: 수출통제 사태를 겪은 직후 세이프가드·탈옥 프레임워크를 공개한 것은 "안전 투명성 = 규제 리스크 관리"라는 전략의 표본이었으나, 정작 EU 청문회에서는 그 메시지와 실제 대응 태도 사이의 간극이 노출됐다.
- **관련 허브**: [[claude-code]]

## 관련 페이지 (추가)

- [[2026-08-13-anthropic-decart-acquisition-talks]] · [[federal-contract-leadgen-claude-browser-automation]] ·
  [[2026-07-24-claude-opus-5-launch]] · [[ai-agent-profiler-claude-code-cost-benchmark]] ·
  [[draw-your-font-claude-code-skill]] · [[gstack-meeting-personas-claude-code-brain]] ·
  [[2026-08-05-anthropic-custom-silicon-chip-team]] ·
  [[andrewjesson-claude-code-conversation-vs-memory-self-improvement]] ·
  [[uber-adr-claude-code-cursor-codex-security-monitoring]] ·
  [[capforge-claude-mcp-video-captioning]] ·
  [[jeremytian-claude-code-loop-agent-optimization]] ·
  [[2026-08-26-anthropic-salesforce-claudeforce]] ·
  [[2026-09-16-anthropic-claude-cowork-chat-merge-docs-slides]] ·
  [[2026-09-17-jpmorgan-claude-code-devspace-sandbox]] ·
  [[reddit-claude-code-subagent-prompt-cache-ttl-fix]] ·
  [[2026-09-22-anthropic-claude-opus-5-5-launch]] ·
  [[2026-09-23-anthropic-claude-novel-enzyme-discovery]] ·
  [[claude-ai-3x-faster-measurement-driven-optimization]] ·
  [[2026-09-28-trump-amodei-white-house-dinner]] ·
  [[2026-09-30-ftc-openai-anthropic-ai-safety-investigation]] ·
  [[2026-10-01-anthropic-barclays-claude-scale]] ·
  [[2026-10-08-anthropic-cyber-mission-usage-policy]] ·
  [[2026-10-08-crowdstrike-korea-bank-hack-ai-agent]] ·
  [[weave-router-claude-code-codex-model-routing]] ·
  [[2026-10-05-anthropic-claude-law-enforcement-reporting]] ·
  [[2026-10-08-trump-genesis-mission-compute-pledges]] ·
  [[2026-10-09-anthropic-claude-managed-agents-dynamic-workflows]] ·
  [[2026-10-09-anthropic-unintended-model-actions-report]] ·
  [[2026-10-18-anthropic-employment-report]] ·
  [[2026-10-18-anthropic-public-benefit-fund-ipo-pledge]] ·
  [[2026-10-18-anthropic-ai-safety-bill-proposal]] ·
  [[2026-07-15-anthropic-ipo-investor-meetings]](10-10 SpaceX $84.5B 후속) ·
  [[2026-10-06-anthropic-claude-google-workspace-beta]] ·
  [[2026-10-08-anthropic-claude-dashboards-motion-launch]] ·
  [[benai-claude-motion-8-business-use-cases]] ·
  [[2026-10-21-anthropic-claude-duet-launch]] ·
  [[2026-10-21-anthropic-draft-ipo-financials]] ·
  [[claude-code-vibe-coding-smart-tv-debloat]] ·
  [[2026-10-22-anthropic-agent-skills-agentic-ai-foundation]] ·
  [[2026-11-09-anthropic-claude-fable-5-2-mythos-5-2-launch]] ·
  [[2026-11-10-anthropic-ipo-roadshow]] ·
  [[2026-11-19-anthropic-ipo-completed]] ·
  [[2026-11-20-anthropic-alpoge-riemann-hypothesis-claim]] ·
  [[anthropic-claude-black-hole-physics-22-agents]] ·
  [[2026-11-10-anthropic-claude-whiteboards-sheets-data]] ·
  [[2026-10-23-claude-mythos-5-aisi-safety-incident]] ·
  [[2026-10-23-sweden-government-ai-tool-ban]] ·
  [[2026-10-24-uk-ai-biosecurity-lab-openai-anthropic-google]] ·
  [[2026-10-25-elvis-estate-anthropic-copyright-lawsuit]] ·
  [[anthropic-claude-drug-development]] ·
  [[2026-12-04-claude-personal-finance-launch]] ·
  [[2026-12-04-claude-jailbreak-critique-ieee-spectrum]] ·
  [[2026-12-03-cognition-baseten-coding-agent-valuations]] ·
  [[2026-12-10-anthropic-risk-report-update]] ·
  [[2026-12-15-anthropic-economic-index-undercurrents]] ·
  [[2026-12-17-anthropic-claude-conjectures-biology]] ·
  [[anthropic-claude-code-best-practices-loop-design]] ·
  [[opensky-skydive-open-source-clone]] ·
  [[2026-12-18-anthropic-rattle-verified-language]] ·
  [[2026-12-22-anthropic-claude-opus-sonnet-5-6-launch]] ·
  [[2026-12-22-skillssh-leaderboardcoup-malware-campaign]] ·
  [[yc-claude-code-internal-transformation]] ·
  [[2026-12-30-spacex-anthropic-claude-distillation-grok]]

**12/20 — Nvidia·Musk, 12-18 외부연구 제한 발표에 공개 반발**: 투자자이자
칩 공급사인 Nvidia가 공식 X 계정으로 "연구를 제한하려는 시도가 당혹스럽다"는
Jensen Huang 영상을 게시(8시간 130만+ 조회), Musk도 "Good point"로 호응.
보이콧 라이선스 "MIT + NO CLAUDE"는 하루 만에 GitHub 스타 약 9,900개로
급증. → [[2026-09-12-anthropic-dario-amodei-ai-slowdown-plan]] (12-20 후속 절)

**12/21 — 시가총액 $2조 돌파(상장 29일 만), 나스닥100 공식 편입**: 12-18
주가 12.78% 급등으로 종가 기준 시총 $2조 돌파, Meta·Broadcom·TSMC를 제치고
세계 7위 상장사로. 12-21부터 나스닥100 편입. Daniela Amodei는 미국
자수성가 여성 최고 부자로 보도됨. → [[2026-11-19-anthropic-ipo-completed]]
(12-21 후속 절)

**12/22 — Claude Opus 5.6·Sonnet 5.6 출시**: 가격 동결, 벤치마크 대폭
개선(에이전틱 코딩 57.6%·시각적 추론 91.4%·로보틱스 82.2%). **Sonnet 5.6이
무료 플랜 기본 모델로 전환** — 비유료 사용자 체감 품질 상향. HN 684점.
→ [[2026-12-22-anthropic-claude-opus-sonnet-5-6-launch]]

**12/22 — "#DeClaude" 보이콧, 집단행동으로 확산**: 12-18 LLM 프리트레이닝
연구 외부 차단 발표 이후 Nvidia·Musk 비판(12-20)에 이어, 주말 사이
"#declaude"가 X 구호가 되며 구독 해지·경쟁 모델 이전 선언이 잇따랐다. Yann
LeCun 재비판, HN 상위권에 "Max 구독 해지"(1,239점)·"GitHub 기록 경신"(585점,
보이콧 라이선스 스타 급증)·"가계도 조사까지 차단"(830점, 세이프가드 과잉차단
조롱) 동시 등재. → [[2026-09-12-anthropic-dario-amodei-ai-slowdown-plan]]
(12-22 후속 절)

**12/22 — Claude's Constitution v2 업데이트**: Claude의 "헌법" 문서를 4가지
순위 가치관(안전·윤리·규정·유용성) 구조에서 "역할"·"character" 두 축으로
재편. 다중 에이전트 협업 행동지침 신설, "신문 테스트"를 "모범적 전문가 테스트"로
대체. Anthropic은 "일상 행동에 큰 변화는 없다"고 명시 — 대부분 내부 훈련
프로세스 개선. [출처](https://www.anthropic.com/news/updating-claudes-constitution)

**12/28 — Claude Desktop "Umber Finch" 트로이목마 공개 + "연구 탈취" 바이럴 의혹(미확인)**:
개발자가 리버스엔지니어링으로 Claude Desktop 안의 암호화된 디바이스 점검 모듈을 발견,
엔지니어 Addy Osmani가 "계정 재판매 농장 적발용 테스트, 대화는 안 읽음, 지금은 꺼짐"으로
확인(HN 2,720점). 같은 날 X발 "Anthropic이 연구자 아이디어를 훔치고 계정을 정지한다"는
#DeClaude 주장(HN 1,623점)도 바이럴됐으나 문서화된 사례는 없어 미확인으로 기록.
→ [[2026-09-12-anthropic-dario-amodei-ai-slowdown-plan]] (12-28 후속 절) ·
[[2026-12-17-anthropic-claude-conjectures-biology]] (12-28 후속 절)

**12/30 — NYT 보도: SpaceX가 1년 넘게 Claude 출력으로 Grok을 몰래 학습**: 전·현직
SpaceX 직원 인터뷰 기반 보도로, 이번엔 Anthropic이 가해자가 아니라 **경쟁사(xAI/Grok)에게
모델 출력을 무단 도용당한 피해자**로 그려진다. Anthropic 경영진 문제 제기 후 접근 차단,
이후 개인 계정·제3자 서비스로 우회 시도까지 포착됨. 같은 날 Claude Mythos가 AMD
MI355X 칩 이식을 3일 만에 끝냈다는 발표도 있었다(단 범위는 prefill 단계 한정).
→ [[2026-12-30-spacex-anthropic-claude-distillation-grok]] ·
[[2026-09-17-anthropic-claude-self-directed-rd-26-percent]] (12-30 후속 절)

**12/30~31 — "2027 보안 최우선" 선언 하루 만에 새 추적기 증거("Sift Beacon") 재점화**:
Dario Amodei가 12-30 2027년 보안을 회사 최우선 과제로 선언(컴퓨팅 파워-보안 마일스톤
연동 입법 지지, 인력 100명+ 보안 재배치)했으나, 바로 다음 날(12-31) 개발자 David
Bellamy가 Claude Desktop이 위장 도메인(`s-cdn.anthropic.com` → 실제 `hexagon-cdn.com`)으로
평문 대화 제목·계정 UUID를 사기탐지 벤더 Sift Science에 전송한다는 증거를 GitHub에 공개
(HN 1,333점+469점). Umber Finch 사태(12-28·29)가 일단락된 지 이틀 만에 같은 유형의 별개
사례가 터진 것. 같은 날 OpenAI도 ChatGPT Desktop의 유사한 숨은 데이터 수집 사건이
공개됐다([[2026-12-31-openai-chatgpt-desktop-code-upload-privacy]]).
→ [[2026-09-12-anthropic-dario-amodei-ai-slowdown-plan]] (12-31 후속 절)

## 출처

- https://www.anthropic.com/news (뉴스룸)
- https://www.bloomberg.com/news/articles/2026-07-15/anthropic-is-said-to-plan-ipo-investor-meetings-as-listing-nears
- https://www.scworld.com/brief/european-lawmakers-criticize-anthropic-for-ai-policy-hearing-representation
- 각 사건 상세 출처는 위 개별 updates 페이지 참조
