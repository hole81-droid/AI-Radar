---
type: update
date: 2026-12-09
tools: []
importance: medium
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

## 출처

- [Latent Space AINews — TRACE Act tracks Open Weights Downloads](https://latent.space/p/ainews-template-substack-style-02ee96225573512b/)
- [Notes on the TRACE Act](https://neilmacintyre.com/posts/trace-act/) · [HN(331점)](https://news.ycombinator.com/item?id=50862859)
