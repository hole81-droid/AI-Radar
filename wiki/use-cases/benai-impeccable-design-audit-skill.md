---
type: use-case
date: 2026-12-24
tools: [claude]
mechanism: [skills]
domain: content-creation
task: Claude로 만든 웹사이트·대시보드·슬라이드 디자인의 "AI스러운 티"를 자동 감사하고
  Apple·Google·Meta 디자인 가이드라인과 대조
outcome: 무료 Skill/Plugin으로 배포("Claude Plugins Toolkit" 시리즈 일부)
model: Claude (버전 비공개)
cost: 미확인 (Skill 자체는 무료 공개)
permissions: 미확인
maturity: demo
evidence: anecdotal
importance: low
uses: [course]
source: https://www.youtube.com/shorts/wQ9X4uJJRYk
---

> **공식**: Claude로 skills(Impeccable)를 활용해 디자인 산출물의 "AI 티" 감사·대형
> 플랫폼 가이드라인 대조를 수행 → 웹사이트·대시보드·슬라이드 전반에 적용 가능한
> 무료 Skill로 배포

## 무엇을 자동화했나

Ben AI 채널이 "Impeccable"이라는 무료 Claude Skill/Plugin을 공개했다. Claude로 만든
디자인 산출물을 자동으로 점검해 흔한 "AI가 만든 티"가 나는 패턴을 찾아내고, Apple·
Google·Meta의 공식 디자인 가이드라인과 레이아웃을 대조해준다. 웹사이트·대시보드·
슬라이드 덱에 적용 가능하다고 소개됐다.

## 어떻게 구성했나 (아키텍처)

- 쇼츠(60초 미만) 포맷 공개라 세부 아키텍처는 설명란에 없음 — "Claude Plugins
  Toolkit"이라는 채널 고정 무료 배포 패키지의 일부로 안내되며, 전체 설치·사용법은
  채널의 별도 전체 영상에서 확인하도록 유도하는 구조(팀/퍼널형 공개).
- 같은 채널이 하루 전(12-23) 공개한 "글쓰기 스타일을 학습하는 무료 Claude 플러그인"과
  같은 시리즈로 추정 — 사용자 문체 학습, AI 상투어("delve", "leverage" 등) 차단
  기능을 가진 다른 Skill과 함께 묶여 배포되는 것으로 보인다.

## 벤치마크 데이터

| 항목 | 내용 |
|---|---|
| 모델 | Claude (버전 비공개) |
| 비용 | 미확인 (Skill 자체는 무료) |
| 권한 | 미확인 |
| 성숙도 | demo (쇼츠 공개 수준, 조직 단위 도입 사례 없음) |

## 성과와 수치 (anecdotal — 채널 자체 홍보, 제3자 검증 없음)

- 조회수 2,840회·평점 5.0(57명) 확인(수집 시점 기준) — 그 외 효과 수치(감사 정확도,
  시간 절감 등)는 전혀 공개되지 않음.

## 재현 가이드

- 난이도: 하 (Skill/Plugin 설치 자체는 쉬울 것으로 추정되나, 정확한 설치 절차는
  쇼츠 설명란에 없어 **확인 불가**)
- 준비물: Claude(Skill/Plugin 사용 가능한 플랜), 채널이 배포하는 "Claude Plugins
  Toolkit"(링크는 전체 영상에만 안내)
- 핵심 단계: 세부 단계 미확인 — 쇼츠 설명만으로는 "Skill을 설치하고 디자인 파일에
  대해 실행한다" 이상의 재현 정보가 없다. 전체 영상 확인 전에는 **난이도·절차 모두
  잠정치**로 취급할 것.

## 강의·AX 활용 포인트

- 강의: [[benai-claude-design-anti-ai-slop-tips]](같은 채널의 19개 기법 모음, 12-19)와
  묶어 "AI 디자인 산출물 품질 감사" 모듈 소재로 쓸 수 있다 — 다만 이 Skill은 구체
  재현 정보가 부족해 "이런 도구가 나오고 있다"는 트렌드 예시로만 쓰는 편이 안전하다.
- AX: 대형 플랫폼 가이드라인(Apple/Google/Meta HIG) 자동 대조라는 아이디어 자체는
  디자인 품질 게이트를 자동화하려는 수요가 있음을 보여준다 — 사내 디자인 시스템
  준수 감사에 유사한 접근을 적용할 수 있는지는 별도 검증 필요.

## 출처

- [Ben AI — This free skill fixes AI-looking Claude designs](https://www.youtube.com/shorts/wQ9X4uJJRYk)
- raw: [[raw/2026-12/benai-impeccable-claude-design-skill]]
