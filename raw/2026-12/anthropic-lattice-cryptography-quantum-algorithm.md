# Anthropic — 미공개 Claude 모델의 격자(lattice) 암호 이론적 양자 공격 연구

- 발행: 2026-11-30~12-01 (복수 매체 보도, Anthropic 1차 발표 정확한 URL 미확보)
- 보도: https://www.aljazeera.com/economy/2026/12/1/anthropic-unveils-algorithm-that-could-theoretically-break-post-quantum-enc
  · https://techxplore.com/news/2026-12-anthropic-theoretical-encryption-internet.html
  · https://www.theblock.co/news/ecosystems/2026-12-01-a-complete-nothingburger-anthropic-releases-lattice-cryptography-research-says-findings-pose-no-practical-threat-today-448218
- 독립 검토: Cryptography Incident Review Group (CIRG) https://cirg.org/statements/1/
  (HN 토론 793점, 댓글 436개, 2026-11-30)

## 핵심 내용 (WebFetch/WebSearch 요약, 2026-12-02 수집)

### 무엇을 발표했나
Anthropic이 미공개(unreleased) Claude 모델들을 활용해 ML-KEM·ML-DSA(NIST가 표준화한
격자 기반 포스트 퀀텀 암호, FIPS 203·204)의 수학적 토대를 공략하는 **이론적 양자 알고리즘**을
발견, 논문 4편(총 541쪽, Lean 4 형식검증 증명 포함, GitHub에 정리 공개 — 132개 주요
정리·190개 중간 정리)을 공개했다.
- 1편: 핵심 양자 알고리즘(구조화 격자를 겨냥)
- 나머지 3편: 구조화되지 않은(unstructured) 격자 암호 일반에 대한 더 엄격한 최악의 경우
  환산(worst-case reduction)과 격자 문제 간 동치관계 — 오히려 unstructured 격자의 안전성
  근거를 보강하는 쪽

공개 전 미국 정부·독립 암호학자들에게 사전 공유(responsible disclosure).

### 7월 HAWK/AES 연구와의 차이
[[2026-07-28-claude-mythos-post-quantum-crypto-break]]는 HAWK(격자 기반 전자서명 후보,
구조적 결함으로 키 강도 절반 저하 — 실질적 취약점)와 AES(고전적 대칭키, 공격 속도
200~800배 개선) 두 건을 다뤘다. 이번 12-01 연구는 **다른 대상**(ML-KEM·ML-DSA, 이미
NIST가 표준으로 확정한 알고리즘)에 대한 **순수 이론적** 양자 알고리즘으로, 아직 존재하지
않는 대규모 양자컴퓨터를 전제로 한다 — 7월 HAWK 결과보다 실제 위협과 더 멀다.

### CIRG(독립 검토기구)의 평가
- 수학적으로 유효하나 "현행 NIST 표준을 무력화하기엔 한참 못 미친다"
- 공격은 **비대칭적(asymptotic)** — 현재 배포 규모가 아니라 미래의 훨씬 커진 시스템을
  이론적으로 위협
- 격자의 대수적 구조(algebraic structure)를 노렸을 뿐, 고전적 공격이나 비구조 격자
  시스템에는 개선이 없음
- 필요한 양자 연산 규모가 동등한 고전 연산보다 훨씬 비용이 큼
- 권고: 포스트 퀀텀 전환을 지체 없이 계속할 것, 최고 보안 등급 채택, 서로 다른 수학적
  기반을 섞는 하이브리드 접근, NIST의 추가 다양한 암호체계 표준화, AI 랩과 암호학계의
  지속적 협력

### 커뮤니티 반응
The Block은 "완전한 nothingburger"라는 제목으로 보도(회사 자체도 "실질적·현실적 위협
없음"을 강조). 독립 암호학자 Nadim Kobeissi는 "Claude에게 프롬프트만으로 전부 발견하게
한 것으로 보인다"고 평가. HN 토론은 793점·댓글 436개로 상당한 관심을 받았으나 논조는
"흥미롭지만 당장 바뀔 것은 없다"에 수렴.
