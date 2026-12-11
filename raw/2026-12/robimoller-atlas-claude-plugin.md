# Visualizing code helps a lot (Atlas) — 수집 메모

원문: https://www.robimoller.com/blog/article/2026/12/visualizing-code-helps-a-lot
저장소: https://github.com/papapitufo/atlas (MIT, 557 stars, 2026-12-11 기준)
HN 토론: https://news.ycombinator.com/item?id=50843876 (front page #4, 358점·103댓글, 2026-12-10)

## 핵심 내용 (WebFetch 수집, 2026-12-12)

- 저자 Robi Möller는 LLM이 주는 코드 설명(텍스트)에 피로를 느꼈고, Claude 아티팩트도
  "정보가 너무 많아 오히려 이해하기 힘들었다"고 밝힘 — 필요한 건 "컨테이너와 관계를 보는 것".
- **Atlas**: Claude Code 플러그인. `/atlas` 실행 시 (1) Claude가 `.atlas/model.json`에
  박스 이름·요약·파일 소유권("의미")을 정의 → (2) 빌드 스크립트가 실제 import·DB
  테이블·외부서비스·커밋 이력("사실")을 채움 → (3) 인터랙티브 `atlas.html` 생성.
- C4 모델 기반: 최상위(유저·메인앱·외부서비스) 컨테이너 → 더블클릭 시 내부 구조
  하위 레벨로 드릴다운. Claude가 코드를 바꿀 때마다 커밋 줄 위 두 번째(퍼플) 줄에
  "무엇을 요청했는지" 라벨과 함께 기록 — 커밋 전 변경사항도 포함.
- 지원: JS/TS·Java/Kotlin·Python·C/C++·Go·Salesforce Apex/LWC, DB는 Drizzle·JPA
  `@Entity`·SQL `CREATE TABLE`·Prisma.
- 설치: `/plugin marketplace add papapitufo/atlas` → `/plugin install atlas@atlas`
  (로컬 클론·`pi install` 경로도 가능).
- 실제 사용례: 오픈소스 LLM 하네스 "pi"(pi-ai)에 적용 — CLI·Mac/Windows 래퍼 등 주요
  컴포넌트가 명확히 드러남.
- **저자가 직접 밝힌 한계**: 메인 에이전트 루프 관련 질문에는 시각화가 "너무 얕아서"
  답하지 못했고 CLI로 돌아가야 했다 — 깊이(depth) 한계 존재.

## 활용

[[robimoller-atlas-claude-code-codebase-visualization]] use-case 페이지로 반영
(2026-12-12). 도구 실사용 평가(저자 1인, 장단점 모두 명시)와 업무 적용 Case를
겸하는 사례로 판단해 Case 섹션에 배치.
