# Anthropic suspended us in the busiest week of the year (Weli) — 수집 메모

원문(1차): https://weli.dev/blog/anthropic-suspended-us-in-the-most-critical-time-of-the-year/
HN 토론: 480점+ (제목 "Anthropic suspended us in the most critical time of the year")
2026-12-01 게시. WebSearch 요약으로 수집(블로그 원문 상세는 검색 결과 종합).

## 회사·제품

Weli — 온라인 쇼핑몰(이커머스 판매자)을 위한 AI 고객지원 에이전트를 만드는 스타트업.
Claude(Opus 5.5)를 주 모델로 사용.

## 사건 타임라인

1. 블랙프라이데이 다음 주(연중 가장 바쁜 시기, 주문상태·반품·환불 문의 폭증) 한창에
   Anthropic Trust & Safety로부터 "트래픽이 Usage Policy와 상충 — distillation(증류)
   의심" 이메일 수신, 24시간 내 답변 요구.
2. 실제로는 Weli의 **자동화 테스트 스위트**(변경 배포 전 스크립트화된 고객지원 대화를
   자사 에이전트에 반복 실행)가 플래그에 걸린 것으로 판단 — Claude 출력으로 모델을
   학습(distillation)하지 않는다고 주장.
3. Weli는 수 시간 내 코드·로그·통화를 제안하며 답변했으나, 그 후 **1주일간 무응답**.
4. 이후 요청이 실패하기 시작 — 정지 오류, 케이스 번호·이의제기 경로 없음.

## 결과

- 가맹 소상공인(머천트)들은 장애를 전혀 체감하지 못함 — Weli가 애초에 **단일 모델·
  단일 공급자에 의존하지 않도록** 설계해뒀고, 폴백 모델이 이미 연결되어 있었기 때문.
- HN 토론은 Anthropic의 자동화된 리스크 통제(automated risk control)가 정당한 유료
  고객을 오탐(false positive)으로 정지시키고, 이의제기 경로가 없다는 점을 주요 쟁점으로
  다룸.

## AX 시사점 (자체 판단)

"AI 벤더 1곳에만 의존하지 말고 폴백을 미리 연결해두라"는 설계 원칙이 실제 사고에서
비즈니스를 구한 사례 — 멀티 프로바이더 이중화가 이론이 아니라 실전 가치로 확인됨.
