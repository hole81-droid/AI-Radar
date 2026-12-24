# HN — "OpenAI is nerfing their models too, even with Daybreak" (수집 메모)

- HN: story_id 51027707, 559점, "Ask HN" (stackghost), created/updated 2026-12-24
  https://news.ycombinator.com/item?id=51027707
- 수집: WebFetch(HN 아이템 페이지, 스레드 요약)

## 핵심 내용

- 원글: Daybreak(OpenAI 보안 연구용 접근 등급) 권한이 있음에도 기초적인 사이버보안
  작업을 거부당했다는 불만.
  - GPT-6.1-Sol이 CTF(해킹 대회) 문제의 XOR 암호 해독을 "암호분석(cryptanalysis)에
    해당한다"며 거부.
  - GPT-6.3-Astra가 "sbox"·"rkeys" 같은 암호학 관련 심볼명을 감지하고 Go 바이너리
    분석 자체를 거부.
- 댓글 반응: 보안 업계 종사자 다수가 공감 — 세그폴트·메모리 손상 분석 같은 일상적
  디버깅 작업도 "보안 연구 패턴"으로 오탐되어 거부당한다는 사례 보고.
- 대안 설명: ① 라우팅 문제 — 플래그된 계정이 GPT-6.3-Astra 대신 더 약한 5.6 Luna로
  우회 라우팅됨. ② Daybreak 등급 자체의 한계 — 소비자용 Daybreak Blue는 방어적
  작업만 지원하고 공격적 암호분석은 애초에 대상이 아님. ③ 분류기 오탐 — OpenAI
  직원(fouadmatin)이 과잉거부(overrefusal) 문제를 인정하고 수정을 약속.
- Claude 비교: 한 댓글은 "GPT가 코드 오분류는 Claude보다 훨씬 심하다"고 평가했으나,
  다른 댓글은 Claude도 CVP(Cyber Vulnerability Program) 승인을 받은 자사 애플리케이션의
  보안 취약점 식별조차 거부한 사례를 보고 — 양사 모두 유사한 과잉거부 문제가 있다는
  방향으로 수렴.

## 메모

- 2026-12-18 Anthropic의 "생물학·보안 연구 과잉차단" 반발
  ([[2026-09-12-anthropic-dario-amodei-ai-slowdown-plan]] 12-18 후속)과 같은 패턴 —
  "보안 세이프가드의 과잉 발동"이 Anthropic만의 문제가 아니라 업계 공통 이슈임을
  보여주는 사례. 도구 실사용 평가 섹션에 채택.
