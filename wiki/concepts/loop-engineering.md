---
type: concept
date: 2026-07-01
tools: []
importance: medium
uses: [course, ax]
source: https://adtmag.com/articles/2026/07/01/loop-engineering-emerges-as-developers-put-ai-coding-agents-on-repeat.aspx
---
# 루프 엔지니어링 (Loop Engineering) — "프롬프트 다음은 루프다"

## 무엇인가

"프롬프트 엔지니어링 다음은 루프 엔지니어링"이라는 표현으로 2026년 중반 개발자 커뮤니티에서 화두가 된 개념. 한 번 잘 짜인 프롬프트로 결과를 얻는 방식이 아니라, AI 코딩 에이전트가 **계획(plan) → 코드베이스 탐색(explore) → 수정(modify) → 검증(verify) → 재시도(retry)**를 스스로 반복하도록 만드는 "피드백 루프 자체"를 설계·운영·개선하는 역량을 가리킨다.

- AI 에이전트를 한 번 쓰고 끝나는 코드 생성기로 취급하는 대신, 소프트웨어 작업을 반복 시스템으로 다룬다 — 목표 정의 → 코드베이스 점검 → 변경 → 검증 실행 → 결과 확인 → 다음 행동 결정의 순환.
- 2026년 중반 들어 AI 코딩 에이전트가 수 시간 단위로 자율 작업을 수행할 만큼 성능이 올라오면서, 병목이 "모델 성능"에서 "이 반복을 어떻게 설계하는가(오케스트레이션)"로 옮겨갔다는 것이 이 개념이 부상한 배경이다.
- 용어 자체는 2026년 6월 Google Chrome 엔지니어링 리드 **Addy Osmani**가 Anthropic Claude Code 제작자 **Boris Cherny**와 OpenClaw 제작자 **Peter Steinberger**의 아이디어를 종합해 대중화시켰고, 이후 Cherny·Steinberger의 관련 언급이 소셜미디어에서 화제가 되며 널리 퍼졌다.

## 계보 — 1차 출처 확인 (2026-08-17 검증)

용어가 유행하기 전에 **실물 증명**이 먼저 있었다. 아래 두 건은 모두 1차 출처로 직접 확인했다.

**① 원류 — Andrej Karpathy `autoresearch` (2026-03)**

전 OpenAI 연구자 Karpathy가 2026-03-06 공개한 저장소
([github.com/karpathy/autoresearch](https://github.com/karpathy/autoresearch), 2026-08-17 기준
**94,042 스타**). "AI 에이전트가 단일 GPU nanochat 학습을 자동으로 연구한다"는 설명 그대로,
**코드 수정 → 5분 학습 → 개선 여부 확인 → 채택/폐기 → 반복**하는 630줄짜리 루프다. 이틀간
약 700회 실험을 돌려 20여 개의 실제 최적화를 남겼다.

핵심은 **사람이 Python 파일을 건드리지 않는다**는 설계다. 대신 에이전트에게 맥락을 주는
`program.md` 마크다운을 프로그래밍한다 — Karpathy 본인 표현으로 "인간은 연구 디렉터, AI
에이전트가 연구실 인력 전체"다. 그는 "합리적으로 평가 가능한 지표라면 무엇이든 에이전트
군집으로 autoresearch할 수 있다", "모든 프론티어 랩이 이걸 할 것 — 최종 보스전"이라고 덧붙였다.
Fortune 등 주요 매체가 이를 **"The Karpathy Loop"**로 명명해 보도했다(2026-03-17).

> 참고: Karpathy는 이로부터 두 달 뒤인 2026-05-19에 **Anthropic 프리트레이닝 팀에 합류**해
> "Claude로 프리트레이닝 연구를 가속하는" 팀을 맡았다 — autoresearch가 개인 실험이 아니라
> 프론티어 랩의 실제 연구 방향이 된 셈이다. → [[2026-05-19-karpathy-joins-anthropic]]

**② 형식화 — Andrew Ng "Three Key Loops" (The Batch, 2026-06-26)**

Ng은 0→1 제품 개발을 세 겹의 루프로 정리했다: **에이전틱 코딩 루프**(분 단위 — 명세와 eval을
주면 에이전트가 코드 작성·테스트·반복) → **개발자 피드백 루프**(시간 단위 — 개발자가 결과물을
보고 방향을 잡아줌) → **외부 피드백 루프**(일 단위 — 알파 테스터·A/B 테스트).

주목할 점은 Ng이 이 용어를 자기가 만들었다고 하지 않고 **Cherny·Steinberger를 명시적으로
인용**한다는 것, 그리고 **"인간이 맥락 우위를 가지므로 human-in-the-loop이 필수"**라고
강조한다는 것이다.

> ⚠️ 상충 (2026-08-17 확인): X(트위터)에서 *"Andrew Ng: 100% of my tasks are done by AI agents,
> 3~6개월 뒤엔 프롬프팅은 끝난다"* 는 인용문이 여러 계정을 통해 널리 퍼져 있으나, **The Batch
> 원문에 그런 발언은 없다.** 오히려 Ng은 위와 같이 human-in-the-loop의 필요성을 강조한다.
> 같은 인용문이 계정마다 "loops"/"graphs", 강연 길이 "6분/15분/30분/31분/40분"으로 서로 다르게
> 유통되는 것으로 보아 바이럴 과정에서 변형된 것으로 판단된다 — **인용 시 The Batch 원문을 쓸 것.**

**③ "그래프 엔지니어링"은 두 사람의 말이 아니다**

"loops 다음은 graphs"라는 프레이밍은 Karpathy도 Ng도 한 적이 없다. 해설자·블로거들이 "루프
하나로 부족할 때 도달하는 상위 레이어"로 정리한 것이고, DeepLearning.AI의 관련 코스도 Ng이
아니라 **Neo4j의 Andreas Kollegger**가 가르친다. 두 사람에게 귀속시키지 말 것.

## 왜 중요한가

- 이 위키의 기존 사례들이 이미 이 패턴의 실전 증거다. [[mozilla-claude-mythos-firefox-vulnerability-detection]]에서 다룬 Mozilla의 Firefox 보안 파이프라인이 교과서적 사례에 해당한다 — LLM 심사자가 파일에 점수를 매겨 우선순위 지정 → 통과/불통과 신호가 명확한 좁은 문제를 인간보다 오래 재시도하게 두는 "목표 루프" → 거짓양성 필터링용 검증 서브에이전트 → 최종 패치는 인간 리뷰 후 배포. 이 구조 덕분에 월간 보안 버그 수정이 20~30건에서 423건(약 14배)으로 늘었다.
- (병렬로 다른 문서에서 다뤄지는) ploy.ai의 프로덕션 에이전트 마이그레이션 사례 역시 유사한 반복 검증 패턴을 보여주는 것으로 알려져 있다.
- "모델 성능과 하네스(파이프라인 설계) 기여도를 50:50으로 본다"는 Mozilla 사례의 시사점처럼, 루프 엔지니어링은 "어떤 모델을 쓰는가"만큼 "루프를 어떻게 짜는가"가 성과를 좌우한다는 것을 보여준다.

## 관련 사례

- [[mozilla-claude-mythos-firefox-vulnerability-detection]] — 목표 루프 + 검증 서브에이전트 + 인간 리뷰로 구성된 보안 탐지 파이프라인. 루프 엔지니어링의 대표 실전 사례.
- [[2026-08-24-headlong-persistent-agent-microharness]] — 요청-응답형 루프를 넘어 "요청 없이도
  스스로 사고를 이어가는" 상시 가동형(persistent) 에이전트를 표방한 MIT·Laude Institute의
  오픈소스 하네스(2026-08-24). 자기중단·시간당 비용·프라이버시 실패 사례를 투명하게 공개해
  루프 엔지니어링 다음 단계인 "지속성 설계"의 현실적 리스크를 보여준다.

## 이론적 뒷받침 (2026-08-04 추가) — "하네스 엔지니어링"

OpenAI 연구자 **Lilian Weng**이 2026-07-04 발표한 글("Harness Engineering for
Self-Improvement")이 2026-08-04 HN 화제(118점)에 오르며 이 개념에 이론적 틀을
보탰다. 핵심 주장은 "모델이 스스로 가중치를 재작성하는 방식의 자기개선이 아니라,
**모델을 둘러싼 하네스(오케스트레이션·컨텍스트 관리·도구 연동·평가 방식)를
계속 진화시키는 것이 단기적으로 실현 가능한 자기개선 경로**"라는 것 — 루프
엔지니어링이 왜 지금 병목인지를 설명하는 근거로 쓸 수 있다.

세 가지 설계 패턴을 제시: ① 계획-실행-관찰-개선의 목표지향 워크플로 자동화,
② 컨텍스트 창 대신 파일시스템을 영구 메모리로 쓰는 구조, ③ 명시적 작업 관리를
갖춘 서브에이전트·백엔드 잡 병렬 실행. Claude Code·Codex·Cursor 등 주류 코딩
에이전트가 파일 탐색/수정·셸 실행·버전관리·외부 컨텍스트·에이전트 위임이라는
비슷한 도구 집합으로 수렴한 것도 "하네스가 표준화되고 있다"는 같은 흐름으로
설명된다.

## 실전 프레임워크 — 6계층 하네스 엔지니어링 (2026-08-31 추가)

AX LABS 블로그가 2026년 8월 공개된 하네스 엔지니어링 플레이북을 리뷰하며 이론(Lilian
Weng의 위 절)을 실무 템플릿으로 구체화했다. 핵심 명제는 **"에이전트 = 모델 + 하네스"**
— 엔터프라이즈 AI 에이전트의 95%가 프로덕션에 도달하지 못하는데, **모델은 그대로 두고
하네스만 바꿔** GAIA 벤치마크 성적을 43.64%p 끌어올린 사례가 있다는 것이다.

**6계층**: ① Guide(과거 실패에서 얻은 교훈을 담은 사전 지침, AGENTS.md류) ② Sensor(LLM
심사 이전에 린터·테스트·스키마 검증으로 먼저 거르는 사후 검증) ③ Agentic Loop(재시도
3회·30분 타임아웃·$5 비용 상한 같은 경계 있는 실행 주기) ④ Memory(파일 기반 체크포인트·
결정 로그로 상태를 명시적으로 관리) ⑤ Authority & Budget(권한 경계·지출 통제로 스코프
크립 방지) ⑥ Observability(비용 급증·에러 패턴에 경보를 주는 구조화 로깅).

**제공 도구**: AGENTS.md 템플릿(BUILD·TEST·LINT 명령+날짜 붙은 안티패턴), 7일 구축
로드맵, 12항목 프로덕션 체크리스트, 재사용 프롬프트 4종(초기 AGENTS.md 생성·회귀 방지
"래칫 원칙" 대응·권한 정책 생성·월간 가이드 감사).

**인용된 수치**: Claude Sonnet 30.91%→74.55%(같은 모델, 하네스만 개선) · LangChain
랭킹 30위→5위 · OpenAI Codex 150만 줄 프로덕션 코드 생성 중 사람이 직접 짠 코드는
0줄. "인간은 조종하고, 에이전트는 만든다(Humans steer. Agents build.)"는 문구로 요약.

이 6계층 모델은 [[theaxlabs-harness-r1-failure-driven-editing]](같은 AX LABS의 "모델은
그대로, 에이전트만 개선" 주간 루틴 — 개입 4지점 중 실행 전후 개입이 성능에 가장 큰
영향)과 상호보완적이다 — R1 루틴이 ②Sensor·③Loop 계층을 매주 자가개선하는 구체 절차라면,
6계층 모델은 그 절차가 들어갈 전체 뼈대를 제공한다.

## 실전 교훈 — Exponential View "에이전트 관리 7가지 교훈" (2026-09-02 추가)

Exponential View(2026-08-05, "Seven lessons for managing AI agents")가 자체 팀의 에이전트
운영 경험에서 정리한 실무 교훈. 2026-09-01 첫 백필 때는 20건 중 1건만 정독하며 스크리닝
대상에서 빠졌으나, 재점검(2026-09-02)에서 정독해 구체적 수치(A등급)를 확인해 반영했다.
**원문은 유료 구독 페이월로 7개 교훈 중 앞 3개만 무료 열람 가능** — 나머지 4개는 미확인으로
남긴다.

**공개된 3가지 교훈**:
1. **결승선을 목표보다 먼저 써라** — "이 정도면 정리된 것"처럼 모호한 지시 대신
   "큐브를 풀어라, 모든 면이 단색이어야 한다"처럼 명시적·검증 가능한 완료 기준을 준다.
2. **지능을 결과가 갈리는 지점에 써라** — 의사결정 지점에는 고성능 모델을, 반복 작업에는
   저비용 모델을 전략적으로 배치. "최대 노력의 소형 모델보다 저노력의 대형 모델을
   우선하라"는 지침.
3. **토큰 수가 아니라 레버리지로 측정하라** — 원시 토큰 소비가 아니라 품질보정 산출로
   에이전트 가치를 측정. 표본 감사에서 62개 작업 1주일치가 AI 인프라 비용 $800 vs 동등한
   사람 작업 비용 약 $19,000로 나타남.

**인용된 수치**: 2026년 5월 기준 Codex 사용자의 약 25%가 사람 8시간 분량 작업을 요청
(2025년 12월 2%에서 급증) — OpenAI Codex·Anthropic·DeepSeek 언급.

**참여도**: 이 글은 107 shares·7 comments·6 saved 기록(참고용, 채택 근거는 참여도가
아니라 위 구체 수치).

## 실증 사례 추가 — 물리학 9-루프 계산 (2026-09-25)

"멈추라고 할 때까지 계속 작업하라"는 최소 지시 + 4~6시간 간격 진행상황 확인만으로
Claude가 이론물리학 미해결 계산(9-루프 산란 진폭)을 완주하고 전문가 독립검증을
통과한 사례 — "결승선을 목표보다 먼저 써라" 원칙의 과학 연구 버전. 상세 아키텍처·
벤치마크는 [[2026-09-25-anthropic-claude-nine-loop-amplitude]] 참조.

## 실전 사례 추가 — "루프 엔지니어링 9원칙" + 엇갈린 커뮤니티 반응 (2026-12-16 추가)

개발자 Jonathan Nen이 2026-12-15 공개한 "Principles of Loop Engineering"이 HN에서
**479점·319 댓글**로 화제가 됐다 — 이 개념이 뜬 지 반 년 만에 처음으로 "실전에서 하루
수백 건 규모로 돌려본" 구체적 운영 원칙과 수치가 제시된 사례다.

**9원칙**: ① 배압(PR 큐가 차면 출력 정지) ② 순환 피하기(루프마다 다른 산출물 소유)
③ 루프 닫기(배포 후 지표로 피드백 수집) ④ 단일 목적(루프당 측정 가능한 목표 하나)
⑤ 하네스는 코드베이스 안에(테스트 인프라·지침을 레포에 보관) ⑥ 뺄셈 허용(리팩터링·폐기도
루프의 일) ⑦ 빠른 피드백(2분 미만 빌드) ⑧ 권한 분리(루프는 자기 지침을 스스로 못 고침)
⑨ 안전장치(정지 트리거+수동 킬스위치).

**실측 수치**: 자동화로 **일일 100~200건 PR 병합**까지 확장(사람 리뷰를 늘리지 않고).
automerge 95%에서 하루 200건 중 수동 리뷰 10건이면 충분. 프롬프트 반복 개선으로 저품질
PR 비율 33%→8%.

**엇갈린 반응**: 상위 댓글 중 하나(weego)는 "은유로 억지로 엮은 재활용 아이디어 — 일관성·
실용성이 거의 없다", "새 유행어로 존재감을 유지하려는 개발자가 많다"고 비판 — 용어 자체에
대한 피로감이 여전히 상당하다는 신호다. 이 위키의 기존 수집 사례(Mozilla 423건, 조코딩
맥북가이버류 cron 자동화)와 비교하면 **숫자의 겹치는 패턴**(품질 게이트를 좁혀 자동화
범위를 늘리는 것)은 확인되지만, "루프 엔지니어링"이라는 이름표 자체의 유용성에는 실무자
사이에서도 이견이 있다.

## 공식 벤더 확인 — Claude Code 베스트 프랙티스 전면 개정 (2026-12-18 추가)

Anthropic이 2026-12-16 전후로 Claude Code 공식 베스트 프랙티스 문서를 "프롬프트를
쓰지 말고 루프를 설계하라"는 방향으로 대폭 개정했다 — 개인 실천가들의 "원칙" 수준에
머물던 이 개념이 **벤더 공식 문서**로 올라선 사례다. 핵심 변화 5가지:

1. CLAUDE.md에서 코드로 유추 가능한 내용·과잉 강조어 제거
2. 매 단계 사람 승인 대신 Auto mode(분류기 판단) 신뢰
3. 되돌릴 수 없는 작업만 선별적으로 deny rule 등록(전면 차단 아님)
4. 변경 전 수용 테스트를 먼저 쓰고 hook·CI로 실행 강제
5. 메인 세션이 서브세션을 조율하되, **클라우드 세션엔 로컬 deny rule·hook이
   적용되지 않으므로** CI·리뷰로 별도 보완

바로 위 "9원칙"(2026-12-15, 개인 실천가 Jonathan Nen)과 공통점(배압·권한 분리·빠른
피드백에 해당하는 항목들)이 뚜렷하다 — 개인 실전 지식과 벤더 공식 가이드가 같은
결론에 거의 동시에 도달한 셈이다. 상세: [[anthropic-claude-code-best-practices-loop-design]]

## 실증 벤치마크 — "에이전트가 자기 하네스를 고칠 수 있는가" (2026-12-27 추가)

논문 **RSIBench**(2026-12-24 공개, HF 업보트 180)가 이 개념의 핵심 질문 —
"하네스(파이프라인)를 바꾸는 자기개선이 실제로 작동하는가" — 을 벤치마크로 정면
검증했다. 설계: 에이전트가 과거 작업 궤적을 바탕으로 **오픈소스 "Pi" 하네스를 직접
수정**하되 모델 가중치는 고정, 수정한 하네스가 학습용 과제에서 성능이 오르면 채택해
다음 라운드로 넘어간다. 핵심은 최종 하네스를 **홀드아웃(학습에 안 쓴) 과제**로 평가해
"학습 과제에만 맞춰 과적합한 가짜 개선"을 걸러낸다는 점이다.

7개 모델을 터미널·환경학습·SW엔지니어링·과학 4개 영역 100개 과제로 평가한 결과,
**Claude Opus 5(RSI lift +8.33%p)**는 전 영역 홀드아웃 과제에서 뚜렷한 개선을 보인
반면 **GPT-5.5는 전체 개선폭이 +0.55%p에 그쳤고 영역별로 들쭉날쭉**했다 — 과학 영역
학습 과제에서는 개선했지만 해당 영역 홀드아웃 과제에서는 오히려 8.33%p 손실을 봤고,
영역 간 전이(cross-domain transfer) 양상도 모델마다 달랐다. 코드는 공개돼 있다
(`has_official_implementation: true`).

이 결과는 바로 위 "9원칙"(개인 실천가)·"공식 벤더 확인"(Anthropic 공식 가이드)이
공유하는 전제 — "모델이 아니라 하네스를 고치는 것이 지금 가능한 자기개선 경로다" —
를 **모델 간 비교가 가능한 수치**로 뒷받침하면서 동시에 "모든 모델이 똑같이 잘
하는 것은 아니다"라는 단서를 추가한다. Lilian Weng의 "하네스 엔지니어링" 이론
(위 절)이 처음으로 held-out 기준의 정량 벤치마크를 얻은 사례다.

## 실증 사례 추가 — "하네스는 가벼울수록 이긴다"(Freehand)·"에이전트용으로 코드 자체를
압축한다"(Nanolize) (2026-12-28 추가)

Papers with Code 트렌딩에서 같은 주 2건이 겹쳐 올라왔다. 둘 다 공식 구현이 공개돼
있고(`has_official_implementation: true`), 위 "실전 프레임워크"·"실증 벤치마크" 절의
결을 서로 다른 방향에서 보강한다.

- **Freehand**(Microsoft Research, arXiv 2612.02442): "비터 레슨(Bitter Lesson)이
  에이전트 하네스에도 왔다"는 주장을 실험으로 뒷받침한다. 행동 규칙·런타임 리마인더·
  사전 지정 도구 목록·임계값 기반 자동 압축 같은 **정교한 설계를 다 걷어내고**
  ~200단어 설명 + bash 도구 하나 + 모델 스스로 관리하는 컨텍스트 + 비용·시간 계측기만
  남겼더니, 5개 영역·3개 모델 패밀리에서 OpenCode·Pi·DeepSeek Harness·bash-only 하네스를
  **더 낫고, 더 싸고, 더 빠르게** 앞질렀다. 단, **하위 티어 모델에서는 반대로 자체
  제작사 하네스가 이겼다** — "하네스를 가볍게 할수록 좋다"는 결론이 프런티어 모델에만
  적용된다는 단서가 붙는다. 코드: [github.com/microsoft/FreeHand](https://github.com/microsoft/FreeHand)
- **Nanolize**(NVIDIA, arXiv 2612.10354): 하네스가 아니라 **코드 자체**를 에이전트가
  읽기 쉽게 재작성해 토큰 비용을 줄이는 접근. 레거시 코드의 비대함이 에이전트의 "인지
  부하"를 높여 이해·수정·실행 토큰 비용을 직접 늘린다는 문제의식에서, 동작을 보존하는
  behavior check(고정된 테스트)로 먼저 원본의 동작을 못박은 뒤 압축 재작성한다.
  Detectron2 등 9개 저장소에서 코드 크기 평균 45.3% 감소(715개 behavior check 전부
  통과), C·C++·Rust·Go 포함 14개 저장소에서는 58.8% 감소(603개 체크 통과). 재작성된
  Detectron2에서 에이전트가 쓰는 토큰이 예측 작업 36.5%, 엔드투엔드 실행 35.1% 감소.

**읽는 법**: Freehand는 "하네스를 어떻게 설계할 것인가"(행동 설계층), Nanolize는
"에이전트가 다룰 코드 자체를 어떻게 만들 것인가"(대상 자체의 설계)를 다룬다 —
"에이전트에게 맞는 환경을 만드는 것"이 모델 교체보다 비용·성능에 미치는 영향이
크다는, 이 개념 문서 전체를 관통하는 주장에 두 각도의 실증이 추가된 셈이다.

## 출처

- [Freehand: The Bitter Lesson Comes to Agent Harnesses (arXiv 2612.02442)](https://arxiv.org/abs/2612.02442) — [GitHub](https://github.com/microsoft/FreeHand)
- [Nanolize Code with Agents (arXiv 2612.10354)](https://arxiv.org/abs/2612.10354) — [Papers with Code](https://paperswithcode.co/paper/2612.10354)
- [Andrej Karpathy — autoresearch (GitHub, 2026-03)](https://github.com/karpathy/autoresearch) — 원류 저장소, README가 1차 출처
- [Andrew Ng — Three Key Loops for Building Great Software (The Batch, 2026-06-26)](https://www.deeplearning.ai/the-batch/three-key-loops-for-building-great-software) — 세 겹 루프 원문
- [Fortune — 'The Karpathy Loop' (2026-03-17)](https://fortune.com/2026/03/17/andrej-karpathy-loop-autonomous-ai-agents-future/) — 명명·대중화 보도
- [ADTmag — Loop Engineering Emerges as Developers Put AI Coding Agents on Repeat](https://adtmag.com/articles/2026/07/01/loop-engineering-emerges-as-developers-put-ai-coding-agents-on-repeat.aspx)
- [Lilian Weng — Harness Engineering for Self-Improvement (2026-07-04)](https://lilianweng.github.io/posts/2026-07-04-harness/)
- [Hacker News — Harness Engineering for Self-Improvement (2026-08-04 화제, 118점)](https://news.ycombinator.com/item?id=49164896)
- [AX LABS — AI 에이전트 하네스 엔지니어링 6계층 가이드 (2026-08-31)](https://theaxlabs.com/blog/harness-engineering-6-layer-guide)
- [Exponential View — Seven lessons for managing AI agents (2026-08-05, 일부 페이월)](https://www.exponentialview.co/p/seven-lessons-for-managing-ai-agents)
- [Jonathan Nen — Principles of Loop Engineering (2026-12-15)](https://jonathannen.com/principles-of-loop-engineering/)
- [Hacker News — Principles of Loop Engineering (2026-12-15, 479점)](https://news.ycombinator.com/item?id=50903585)
- [RSIBench: Can AI Agents Improve Their Own Harnesses? (arXiv 2612.41450, 2026-12-24)](https://arxiv.org/abs/2612.41450) — [Hugging Face Papers](https://huggingface.co/papers/2612.41450)
