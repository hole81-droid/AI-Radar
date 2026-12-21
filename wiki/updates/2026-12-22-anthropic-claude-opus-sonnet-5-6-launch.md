---
type: update
date: 2026-12-22
tools: [claude, claude-code]
importance: high
uses: [ax, course]
source: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
---

# Claude Opus 5.6·Sonnet 5.6 출시 — Sonnet이 무료 플랜 기본 모델로

## 무엇이 있었나

Anthropic이 Claude Opus 5.6과 Sonnet 5.6을 출시했다. 가격은 전작과 동일하게 유지하면서
(Opus 5.6: 입력 $4·출력 $20/백만 토큰, Sonnet 5.6: 입력 $2·출력 $10/백만 토큰) 벤치마크가
큰 폭으로 개선됐다 — Opus 5.6의 에이전틱 코딩 57.6%(Opus 5.5 47.3%), 시각적 추론
91.4%(65.3%), 로보틱스 82.2%(39.4%). Opus 5.6은 비전·공간추론·3D 모델 생성에 강화됐고,
신규 아티팩트 타입 "Claude 3D Builds"를 지원한다. **Sonnet 5.6이 Claude 무료 플랜의 기본
모델로 바뀐 것**이 이번 출시의 실질적인 대중 체감 포인트다 — 비유료 사용자도 더 강한
모델을 기본으로 쓰게 됐다. 연말 프로모션으로 1월 3일까지 사용한도를 2배로 올렸다.
HN에서 684점을 기록하며 화제가 됐다.

새 세이프가드로 생물학·암호학·사이버보안·LLM 프리트레이닝 연구 관련 민감 요청은
구버전 모델로 우회 처리된다 — 12-18 발표한 외부 연구 제한 정책
([[2026-09-12-anthropic-dario-amodei-ai-slowdown-plan]] 12-20 후속 참조)과 같은 방향의
조치다.

## 왜 중요한가

- 모델 성능 경쟁이 "더 비싸게, 더 세게"가 아니라 "같은 값에 훨씬 세게"로 가는 흐름이
  이번에도 이어졌다(09-22 Opus 5.5·11-09 Fable 5.2와 같은 패턴).
- 무료 사용자 기본 모델 상향은 Claude 생태계 저변을 넓히는 전략으로, 유료 전환 유도보다
  "일단 좋은 걸 써보게 하자"는 쪽에 가깝다.
- 같은 주 Anthropic의 최대 칩 공급사·투자자인 Nvidia가 거버넌스 위기로 흔들리는 가운데
  (아래 빅뉴스 참조) 제품 로드맵은 차질 없이 굴러가고 있다는 신호이기도 하다.

## 활용 포인트

- **course**: effort·모델 선택 기준을 다룰 때 "무료 플랜 기본 모델도 바뀐다"는 사실을
  함께 짚으면 구독 등급별 체감 차이 변화를 설명하기 좋다.
- **ax**: 가격 동결 + 성능 개선이 반복되고 있어, 기업 예산 재산정 주기를 분기 단위로
  당겨야 한다는 기존 결론([[2026-11-09-anthropic-claude-fable-5-2-mythos-5-2-launch]])이
  이번에도 유효하다.

## 출처

- [Anthropic — Claude Opus 5.6 and Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) ([[raw/2026-12/anthropic-claude-opus-sonnet-5-6-launch]])
- [Hacker News](https://news.ycombinator.com/item?id=50995718)
