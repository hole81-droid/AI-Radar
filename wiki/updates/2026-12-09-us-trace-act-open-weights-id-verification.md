---
type: update
date: 2026-12-09
tools: []
importance: high
uses: [ax]
source: https://latent.space/p/ainews-template-substack-style-02ee96225573512b/
---

# 미 하원, "TRACE Act" 발의 — 오픈웨이트 업/다운로드에 신원 확인 의무화

## 무엇이 있었나

미 하원의원 Josh Gottheimer·John Moolenaar(초당적)가 2026-12-09 "TRACE Act"를 발의했다.
Hugging Face·GitHub 같은 플랫폼에, **적대국 소속이거나 상무부가 정한 성능 임계값을 넘는
AI 모델**의 업로드·다운로드 전에 사용자 신원 확인을 의무화하는 법안이다.

- **업로더**: 정부 발급 신분증 수준의 신원 확인.
- **다운로더**: 이름·국가·소속기관·인증된 이메일·전화번호, 결제 수단이 있으면 결제 정보까지 제출. **명령줄에서 가중치를 받는 것도 규제 대상 "다운로드"에 포함**된다.
- **임계값 기준**: 상무부가 모델 능력을 **총 파라미터 수**로 정의할 계획 — 활성 파라미터만 줄이는 양자화·라우팅 트릭으로는 규제 범위를 벗어날 수 없다.
- 2026-12-12 HN 토론("Notes on the TRACE Act", 331점)에서도 이 총파라미터 기준이 핵심 쟁점으로 다시 부각됐다.

## 왜 중요한가

- 지금까지 오픈웨이트 모델 배포는 익명·무심사가 기본이었다. 법안이 통과되면 Hugging Face·GitHub 같은 배포 채널 자체가 신원 확인 게이트를 갖추게 되며, 연구자·개발자의 모델 다운로드 관행에 직접 영향을 준다.
- "총 파라미터 기준"은 업계가 비용 절감을 위해 쓰는 양자화·MoE 라우팅 최적화와 정면으로 충돌할 수 있어, 모델 배포 전략 자체를 바꿀 수 있는 조항이다.

## 활용 포인트

- AX: 오픈웨이트 모델을 사내에서 내려받아 쓰는 조직은 이 법안의 "다운로더 신원 확인" 요건이 통과 시 사내 조달 프로세스에 추가될 수 있음을 선제 인지할 필요가 있다.
- 아직 발의 단계(미통과)다 — 확정된 규제로 쓰지 말고 "발의됨"으로만 인용할 것.

## 12-16 후속 — Open Intelligence Foundation, 법안 반대 의회 청원 캠페인 공개(HN 1,218점)

501(c)(3) 비영리 **Open Intelligence Foundation**이 2026-12-16 TRACE Act 반대 청원
"We call upon Congress to protect open source and open-weight A.I."을 공개했다.
시민·연구자·개발자·교육자·학생·단체 명의로 의회에 다섯 가지를 요구한다.

1. TRACE Act(H.R. 11301)를 현재 형태로 거부할 것
2. "계산적 표현"(computational expression)에 대한 수정헌법 1조 권리를 보호할 것
3. 오픈소스·오픈웨이트 AI의 접근·배포를 유지할 것
4. 대기업에 유리한 규제 포획을 막을 것
5. 실제 보안 위험만 겨냥한 증거 기반 규제를 도입할 것

핵심 논리는 법안의 "다운로더 신원 확인" 요건이 **AI 모델에 담긴 지식을 규제 대상
"밀수품"처럼 취급**해 표현의 자유를 침해한다는 것, 그리고 과잉 규제가 대기업으로의
기술 권력 집중을 심화시켜 독립 연구·경쟁·학술 접근을 위축시킨다는 것이다.

이 청원이 HN에서 **1,218점**을 받아 12-09 발의 당시(HN "Notes on the TRACE Act" 331점)
보다 훨씬 큰 반응을 얻었다 — 법안에 대한 반대 여론이 발의 초기보다 뚜렷하게 조직화·
확산되고 있다는 신호다.

## 12-24 후속 — 다자 연합 결성: Hugging Face·Mozilla 등 워싱턴 로비 조직화(HN 653점)

12-23 Semafor 보도에 따르면 TRACE Act 반대 진영이 "청원" 단계를 넘어 **조직적 로비
연합**으로 발전했다. Hugging Face CEO Clément Delangue, Finney Foundation(Conner
Brown), Mozilla, Open Intelligence Foundation(Matt White), DeFi Education Fund가
참여한다.

전략은 ① 신규 의회 의원 대상 교육 ② 2027년 1월 사이버보안 서밋에 의회 보좌진 초청
③ 연구자를 의사당에 더 많이 데려오기 ④ 표현의 자유 단체와 연대 ⑤ "기술 자체가 아니라
위험한 사용 사례 중심으로 규제를 프레이밍"하는 메시지 전략이다. Delangue는 "수학 자체를
규제하지는 않는다. 위험한 맥락에서 쓰일 때 규제하는 것"이라며 AI 모델을 수학·코드에
비유해 규제 대상에서 기술 자체를 빼려는 논리를 폈다. 기사는 Nvidia의 거버넌스 위기가
오픈소스 진영에게 운신의 폭을 넓혀줬다고도 짚었다.

Anthropic 연구제한(#DeClaude)·SB27·RAISE Act와의 직접적 연결은 본문에 없으나(미확인),
"오픈웨이트 모델 접근을 얼마나 규제할 것인가"라는 동일한 축 위에 있는 별도 로비
트랙으로 읽을 수 있다.

## 후속 (2026-12-28) — Geoffrey Hinton, 반대편에서 "오픈웨이트 자체를 금지해야" 주장

같은 축(오픈웨이트 규제 찬반) 위에서, 12-24 후속의 오픈소스 진영 로비 연합과 정반대
입장이 ABC News 인터뷰를 통해 제기됐다. "AI 대부" Geoffrey Hinton이 **"최신·고성능
모델은 가중치를 공개하면 안 된다"**고 주장 — 누구나 내려받아 추가 학습시킬 수 있어
악의적 활용 위험이 크다는 논리다. 가중치를 핵분열 물질에 비유하며("아무도 웹에
올리지 않는다"), 처음부터 강력한 모델을 학습시키는 비용(수억 달러 이상) 자체가
현재의 주요 안전장치이고 가중치를 비공개로 두면 이 비용 장벽이 유지된다고 봤다.
의약품처럼 사전 검증 의무화도 함께 제안했고, "2027년이 AI판 체르노빌이 될 수 있으며
그런 사고가 나야 정치권이 움직일 것"이라는 비관적 전망도 밝혔다. 다만 코드를 읽고
결함을 찾을 수 있는 "오픈소스 소프트웨어" 자체에는 반대하지 않는다고 선을 그어 —
**금지 대상은 최신·고성능 모델의 가중치에 한정**된다. Meta·Mistral·DeepSeek·(최근)
Amazon의 오픈웨이트 전략과 정면으로 배치되는 입장이다.

**읽는 법**: TRACE Act·Open Intelligence Foundation 로비(12-16·12-24 후속)가 "신원 확인
정도로 절충하자"는 입장이라면, Hinton은 "강력한 모델은 애초에 공개 자체를 하지 말아야
한다"는 더 급진적인 반대쪽 극단이다. 같은 주 Anthropic의 #DeClaude 신뢰 위기
([[2026-09-12-anthropic-dario-amodei-ai-slowdown-plan]] 참조)와 겹쳐 읽으면, "폐쇄형
벤더의 신뢰 문제"와 "오픈웨이트의 안전 문제"가 동시에 도마에 오른 한 주였다는 뜻이다.

## 출처

- [Latent Space AINews — TRACE Act tracks Open Weights Downloads](https://latent.space/p/ainews-template-substack-style-02ee96225573512b/)
- [Notes on the TRACE Act](https://neilmacintyre.com/posts/trace-act/) · [HN(331점)](https://news.ycombinator.com/item?id=50862859)
- 12-16 후속: [Open Intelligence Foundation — Protect Open Models](https://openintelligence.foundation/protect-open-models/) · [HN(1,218점)](https://news.ycombinator.com/item?id=50913048)
- 12-24 후속: [Semafor — Open-source AI backers are organizing for a Washington fight](https://www.semafor.com/article/12/23/2026/open-source-ai-backers-are-organizing-for-a-washington-fight)(HN 653점) · raw: [[raw/2026-12/trace-act-coalition-washington-fight]]
- 12-28 후속: [TheNextWeb — Hinton fears an AI 'Chernobyl' in 2027 and wants open weights banned](https://thenextweb.com/news/geoffrey-hinton-ai-chernobyl-2027-open-weights-ban) · [letsdatascience — Geoffrey Hinton Calls for Open-Weights Ban and Drug-Style AI Testing](https://letsdatascience.com/news/geoffrey-hinton-calls-for-open-weights-ban-and-drug-style-ai-392caa01)(HN 234점), raw: [[raw/2026-12/hinton-open-weights-ban-chernobyl]]
