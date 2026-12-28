# Ben AI — "Anthropic Just Revealed How to Make Claude Work 24/7" (수집 메모)

- 소스: https://www.youtube.com/watch?v=5ulv7Ca1y5M (2026-12-28 업로드)
- 1차 인용: Anthropic 공식 아티클 "Building always-on agents"
  https://claude.com/resources/articles/building-always-on-agents · 제품: Claude Duet
  https://claude.com/product/claude-duet (기존 [[2026-10-21-anthropic-claude-duet-launch]])
- 수집: YouTube RSS(channel UC3KK7ENB_ierAXvrxVNnbZQ) → shortDescription curl 추출

## 핵심 내용

Claude가 스스로 작업을 시작하고, 노트북을 닫아도 클라우드에서 계속 진행하며, 끝나면
사용자에게 메시지를 보낼 수 있게 됐다는 Anthropic 공식 아티클을 토대로, 영상은 이를
구현하는 4가지 방법을 비교한다(챕터 타임스탬프 기준):

1. Way #1 (01:38)
2. Way #2 (04:45)
3. Way #3 (06:43)
4. Way #4 (10:28) — 다른 도구의 이벤트 발생 시점에 Claude를 즉시 트리거하는 방법 포함

영상 제작자는 어느 방법을 선택할지와 설정 단계별 가이드를 제공하고, 스킬·프롬프트
템플릿을 무료 툴킷으로 함께 배포한다(제작자 자체 랜딩페이지, 검증 불가 — 영상 설명
텍스트에서만 확인).

## 처리

- use-case 페이지로 반영: [[benai-claude-always-on-agents]] — "자동화한 업무"는
  항시 가동형 에이전트 설정 자체(트리거·클라우드 지속실행·완료 알림), 도구는
  Claude(Claude Duet 포함). 모델·비용 미확인(영상에 구체 수치 없음).
- 기존 [[2026-10-21-anthropic-claude-duet-launch]] 페이지와 교차링크.
