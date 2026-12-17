---
type: update
date: 2026-10-31
tools: [chatgpt, codex]
importance: medium
uses: [ax]
source: https://www.techrepublic.com/article/news-chatgpt-codex-shared-usage-limits/
---

# OpenAI, ChatGPT와 Codex 사용한도를 하나로 통합(2026년 12월부터 적용)

## 무엇이 바뀌었나

OpenAI가 고객센터 문서("Understanding ChatGPT and Codex usage limits", 2026-10-31
전후 게시)를 통해 2026년 12월부터 ChatGPT Plus·Pro·Business 구독자의 ChatGPT(Work 포함)와
Codex 사용한도를 **하나의 토큰 기반 풀로 통합**한다고 밝혔다. ChatGPT 웹·앱, 코드 에디터,
터미널 어디서 Codex를 쓰든 같은 풀에서 차감되며, 짧은 대화(Instant chat)만 한도에서 제외된다.
Free·Go·Enterprise·Edu 계정은 이번 변경 대상이 아니다. 구체적인 토큰 한도 수치·리셋 주기는
공개되지 않았다.

## 왜 중요한가

지금까지 ChatGPT(대화)와 Codex(코딩 에이전트)는 별도의 사용한도로 운영돼, 개발자가 코딩에
Codex를 많이 써도 일반 대화용 ChatGPT 한도에는 영향이 없었다. 두 한도가 합쳐지면 **같은
구독료로 쓸 수 있는 실질 코딩 작업량이 줄어들 수 있다** — ChatGPT를 업무 보조로 많이
쓰는 구독자일수록 Codex에 남는 여유가 줄어든다. 이는 "도구를 어떻게 나눠 쓸지"에 대한
실무적 판단(구독 등급 선택, Claude Code 등 경쟁 도구와의 비용 비교)에 직접 영향을 준다.

## 활용 포인트

- **AX**: 사내에서 OpenAI 구독(Plus/Pro/Business)으로 ChatGPT와 Codex를 함께 쓰는 팀이
  있다면, 12월 한도 통합 이후 실질 가용량을 재점검할 필요가 있다 — 특히 개발팀이 Codex를
  상시 사용 중이라면 일반 ChatGPT 사용(보고서 작성 등)과 자원을 다투게 된다.
- **강의**: 같은 모델사 안에서도 제품 간 과금 구조가 바뀔 수 있다는 점 — 도구 선택 기준에
  "현재 요금제"뿐 아니라 "요금 정책이 언제든 바뀔 수 있다"는 점을 함께 가르칠 소재.

## 12-14 후속 — 실제 시행 시작 + Chat·Work 탭 통합까지 겹침

예고됐던 사용한도 통합이 2026-12-14 Pro 구독자부터 실제로 시작됐다(Plus·Business는
그 주 안에 순차 확대). 같은 날 OpenAI는 별도로 예고해온 **ChatGPT의 Chat 탭과 Work
탭 통합**도 함께 시행했다 — 두 개로 나뉘어 있던 화면을 하나로 합쳐, 일반 대화와
Work의 에이전트 도구(검색·파일·연동 앱 등)를 오가며 "따로 전환" 없이 쓸 수 있게
했다. OpenAI는 "즉시 대화(Instant chat)"는 한도에서 계속 제외된다고 재확인했다.

롤아웃은 11-24 일부 Pro 사용자 대상 피드백 수집으로 시작해 12-14 본격 시행으로
이어진 것으로 확인됐다. 초기 사용자 반응은 엇갈린다 — 일부는 몇 달에 걸쳐 맞춰온
"성격(personality)"이 통합 후 사라졌다고 불만을 제기했고, 토큰 한도가 더 빡빡해져
새 한도 체계가 정착되기 전까지는 프론티어 모델 접근이 제한된다는 우려도 나왔다.
10-31 당시 "구체적 수치는 공개되지 않았다"고 적었던 부분은 **12-14 시점에도 여전히
정확한 토큰 한도·리셋 주기가 공개되지 않은 채** 실시행에 들어간 상태다.

10-31에 예상했던 "ChatGPT를 업무 보조로 많이 쓰는 구독자일수록 Codex에 남는 여유가
줄어든다"는 우려가, Chat·Work 통합으로 두 가지 사용처가 물리적으로도 한 화면에
합쳐지면서 더 직접적으로 체감되게 됐다.

## 12-15 후속 — 공식 발표 문구 확정 + HN 반응은 "대체로 부정적"

OpenAI 공식 ChatGPT 릴리스 노트가 "ChatGPT와 Codex가 이제 하나의 사용한도를
공유한다"고 공식 문구로 확정했다. Instant chat은 한도 소진 후에도 계속 무제한이며,
설정 > 사용량에서 잔여량·리셋 시각을 확인할 수 있다.

같은 날 HN 스레드(160점·댓글 109개)의 반응은 **대체로 부정적**이었다.

- 가장 큰 불만은 "유연성 상실" — Codex·Work를 많이 쓰는 사용자가 더 이상 ChatGPT
  일반 대화를 "공짜 리서치 도구"로 못 쓰게 됐다는 것. "애초에 공유 한도 자체를
  원하지 않는다"는 댓글도 있었다.
- 여러 사용자가 "이번 건으로 Claude·Gemini의 기본 요금제를 알아보겠다"며 경쟁
  서비스 이전 의사를 밝혔다.
- OpenAI가 완화책으로 제시한 것은 GPT Astra 6.3 토큰 비용을 1/3로 낮춘 것뿐 —
  일부는 이를 "어느 정도 상쇄"로 평가했지만, Instant chat 자체의 품질이 낮다는
  이유로 대안으로 인정하지 않는 반응도 많았다.
- OpenAI는 구체적인 전후 사용량 수치를 공개하지 않았다. $200 Pro 플랜 일부
  사용자는 롤아웃과 함께 한도가 완전히 리셋됐다고 보고했으나 모두에게 적용된
  것은 아니었다.

10-31 당시 예상했던 "ChatGPT를 업무 보조로 많이 쓰는 구독자일수록 Codex 여유가
준다"는 우려가 실제 사용자 반응으로 그대로 확인된 셈이다.

## 출처

- [TechRepublic — ChatGPT and Codex Will Share Usage Limits in December](https://www.techrepublic.com/article/news-chatgpt-codex-shared-usage-limits/)
- [Android Authority — ChatGPT and Codex will share usage limits for paid users starting in December](https://www.androidauthority.com/chatgpt-codex-shared-usage-limits-3739254/)
- 12-14 후속: [Yahoo Tech — OpenAI will merge ChatGPT's chat and work tabs](https://tech.yahoo.com/ai/chatgpt/articles/openai-merge-chatgpt-chat-tabs-180155877.html) · [Yahoo Tech — ChatGPT's Work and Chat Merger Is Not Going Down Well With Users](https://tech.yahoo.com/ai/chatgpt/articles/chatgpts-chat-merger-not-going-162151798.html)
- 12-15 후속: [OpenAI — ChatGPT release notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes) · [HN — ChatGPT: Chat, Work and Codex now share usage limits(160점)](https://news.ycombinator.com/item?id=50906936)
