---
type: use-case
date: 2026-11-29
tools: [claude]
mechanism: [skills, vibe-coding]
domain: content-creation
task: 원본 화면녹화(raw footage)를 모션그래픽 있는 완성 영상으로 자동 편집
outcome: 6단계 파이프라인을 Skill 하나로 패키징해 반복 영상 제작에 재사용 (수치 미확인)
model: claude (세부 버전 미확인)
cost: 미확인
permissions: 미확인
maturity: demo
evidence: anecdotal
importance: medium
uses: [course]
source: https://www.youtube.com/watch?v=tHhlKXpJEHE
---

> **공식**: Claude Skill + Remotion/Whisper/HyperFrames/Higgsfield 조합으로 영상 편집을
> 활용해 원본 화면녹화를 모션그래픽 완성 영상으로 변환하는 작업을 수행 → 6단계 과정을
> 재사용 가능한 Skill 하나로 패키징

## 무엇을 자동화했나

유튜버 Ben AI(benai.co)가 자신의 영상(스크린 레코딩 기반 튜토리얼류)을 편집하는 전체
과정을 Claude 기반 파이프라인으로 자동화했다고 공개했다(2026-11-29). 사람이 수동으로
하던 "커팅 → 스토리보드 → 모션그래픽 애니메이션 → 색보정/배경교체"를 6단계로 정리해
Claude Skill로 패키징했고, 스킬과 프롬프트 전체를 무료로 공개했다.

## 어떻게 구성했나 (아키텍처)

6단계 파이프라인:

1. **단어 단위 컷 편집** — Whisper(OpenAI, 워드 레벨 타임스탬프)로 음성을 분석해
   말 단위로 원본 풋티지를 자른다.
2. **비디오 디자인 시스템 구축** — Refero Styles·Dribbble·21st.dev에서 수집한
   디자인 레퍼런스를 바탕으로 영상 전체의 톤·컴포넌트 템플릿을 정의.
3. **프레임별 스토리보드** — 모든 장면을 사전에 스토리보드로 설계.
4. **애니메이션·리뷰** — HyperFrames(HeyGen, HTML→비디오 변환 도구)로 모션그래픽을
   입히고 검토.
5. **풋티지 업그레이드** — Higgsfield로 조명 재조정(relight)·배경 교체·b-roll
   삽입·카메라 앵글 변경까지 후반 보정.
6. **스킬화** — 위 전체 과정을 하나의 Claude Skill로 저장해 다음 영상부터 반복
   재사용. 화면 녹화 자체는 Screen Studio 또는 OBS 사용.

Remotion(코드 기반 영상 편집 프레임워크)이 애니메이션 렌더링의 기반 기술로 쓰였다.

## 벤치마크 데이터

| 항목 | 내용 |
|---|---|
| 모델 | 미확인 (Claude, 세부 버전 불명) |
| 비용 | 미확인 |
| 권한 설계 | 미확인 |
| 성숙도 | demo (제작자 본인 영상 제작에 실사용 중이나 정량 수치 공개 없음) |

## 성과와 수치

- 실측 수치(제작 시간 절감률, 영상 1편당 비용 등) 공개 없음 — **evidence: anecdotal**.
- 제작자가 "자신의 영상 제작에 실제로 쓰고 있다"고 밝혔을 뿐, 처리량·품질 비교 데이터는
  없다.

## 재현 가이드

- **난이도**: 중 — Whisper·HyperFrames·Higgsfield·Remotion 등 외부 도구 4~5종 연동이
  필요해 단일 도구 사용보다 설정 비용이 높다.
- **준비물**: Claude(Skills 기능) + Whisper(오픈소스) + HyperFrames(유료 SaaS) +
  Higgsfield(유료 SaaS) + Remotion(오픈소스) + 화면녹화 도구(Screen Studio/OBS).
- **핵심 단계**: ① 음성 기반 컷 편집 자동화 → ② 디자인 시스템으로 일관성 확보 →
  ③ 스토리보드 선행 설계 → ④ 모션그래픽 렌더링 → ⑤ 후반 보정 → ⑥ Skill로 재사용화.

## 강의·AX 활용 포인트

- **강의**: "Claude Code + Remotion" 조합의 영상 자동화는 이미 [[2026-10-15]] 전후
  Claude Motion 사례에서도 다뤄졌으나, 이번 건은 **외부 SaaS 도구를 다단계로 엮는
  오케스트레이션 사례**로 차별화된다 — 에이전트가 여러 전문 도구를 순차 호출하는
  워크플로우 설계의 교육 소재로 적합.
- **AX**: 반복적인 콘텐츠 제작 업무(사내 교육영상·제품 데모 등)에서 "사람이 반복하는
  편집 단계를 Skill 하나로 응축"하는 패턴은 다른 반복 업무에도 전이 가능한 설계
  원칙으로 소개할 수 있다.

## 출처

- [Ben AI — "I Fully Automated My Video Editing With Claude (Full Guide)"](https://www.youtube.com/watch?v=tHhlKXpJEHE) (2026-11-29)
