# Anthropic, Claude의 암호 공격 연구 자체를 정책으로 금지 (2026-12-09)

## 출처
- CoinDesk: https://www.coindesk.com/tech/2026/12/09/anthropic-s-claude-can-no-longer-be-used-to-break-widely-used-encryption
- Dataconomy: https://dataconomy.com/2026/12/09/anthropic-bans-claude-from-helping-break-encryption/
- Washington Post (원문, 403으로 직접 확인 불가, 2차 보도로 대체): https://www.washingtonpost.com/technology/2026/12/09/anthropic-restricts-claude-building-new-ways-break-encrypted-code/

## 핵심 내용

2026-12-09 Anthropic이 Claude 사용정책을 개정해 "널리 쓰이는 암호를 깨는 새로운 방법을
찾는 연구"를 금지했다. 현행 표준 알고리즘 공격, 포스트 퀀텀 대체 알고리즘 공격, 보안
통신 프로토콜 설계 연구를 포괄. Opus 5.5·Fable 5.2·Mythos 5.2 전체 적용, Cyber
Verification Program 가입자도 예외 없음.

- 계기: 12-02 NSA의 "즉시 전환" 권고가 AI 기업들의 암호 취약점 공개를 근거로 들었다는
  보도 이후, Anthropic·Google·OpenAI가 NSA 요청에 따라 AI 통한 암호학 연구를 일시 중단.
- Anthropic 공동창업자·Responsible Scaling Officer Sam McCandlish: "AI capabilities in
  mathematics and cryptography were improving rapidly and that safeguards needed to
  keep pace."
- 영향 범위: Opus 세션의 0.006% 미만으로 추정(Anthropic 자체 추산).
- 방어적 활용(암호 추가, 구식 cipher 설정 갱신)은 계속 허용. 다만 선의의 암호학
  연구도 함께 걸릴 수 있다는 우려.
- 양사 포스트 퀀텀 전환 목표는 2027년 상반기로 유지.

## 처리
- [[2026-12-01-anthropic-lattice-cryptography-quantum-algorithm]]에 "후속 (2026-12-09)"
  섹션으로 추가. 기존 lattice 암호 연구 → NSA 경보 → 공동성명 → 정책 금지로 이어지는
  4단계 스토리라인의 마지막 단계.
