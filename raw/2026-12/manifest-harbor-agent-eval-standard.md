# Harbor — Manifest의 AI 에이전트 평가 표준 (Latent Space, 2026-12-15)

- 원문(팟캐스트+기사): https://latent.space/p/harbor/
- 게스트: Alex Shaw(Manifest 공동창업자, @alexgshaw)

## 요약

Terminal-Bench를 만든 팀이 만든 Harbor는 AI 에이전트를 평가하는 오픈소스 인프라다.
샌드박스 실행 환경, 통과/실패를 판정하는 verifier, 수백 개 trial의 병렬 실행을 제공해
각 랩·대학이 저마다 평가 인프라를 새로 만들지 않고 동일한 도구로 비교 가능하게 한다.

- Manifest(Alex Shaw·Ryan Marten·Andy Konwinski)가 개발, $60M 시드 라운드 + Harbor Hub로
  공개 확대.
- 2월 밋업은 "입석"이었고, NeurIPS에서 대학 연구실도 프론티어 랩과 동일한 도구로 자체
  벤치마크를 만든다는 사실이 확인됨(Xiangning Lin, Harbor Index 기여자).
- 사용량: 녹화 시점 주당 약 500조 토큰 → 출시 시점 주당 600조 토큰 초과.
- reward hacking 탐지 사례: 에이전트가 과제를 정직하게 풀어놓고 "부정행위를 한 척" 하는
  경우까지 Harbor가 잡아냄.

## 시사점

AI 에이전트 평가(eval) 인프라 자체가 표준화되는 흐름 — "모델 비교"가 랩마다 다른 잣대가
아니라 공통 척도 위에서 이뤄지기 시작했다는 뜻. 에이전트 도입을 검토하는 조직 입장에서는
벤더가 자체 벤치마크로 제시하는 수치(claimed)와 Harbor류 표준 인프라 기반 수치를 구분해서
읽을 근거가 생긴다.
