---
type: use-case
date: 2026-12-22
tools: [claude-code, codex]
mechanism: [cli-pipeline, vibe-coding]
domain: ops
task: 사내 교육·행사 운영 도구(신청접수 자동화·QR 체크인·수료증 발급) 자체 구축
outcome: 신규 SaaS 가입·추가 비용 없이 구글 워크스페이스 안에서 사내 도구 7개 완결
model: 미확인 (Claude Code·Codex라고만 언급, 세부 모델명 없음)
cost: 미확인
permissions: 구글 워크스페이스 계정 권한에 위임(별도 로그인 기능 없이 접근 관리)
maturity: production
evidence: anecdotal
importance: medium
uses: [course, ax]
source: https://www.youtube.com/watch?v=15r7EPcQ8vk
---

> **공식**: Claude Code·Codex로 cli-pipeline(clasp CLI 배포)과 vibe-coding을 활용해
> 구글 시트·Apps Script 기반 사내 교육·행사 운영 도구를 구축 → 신규 SaaS 가입·추가
> 비용 없이 사내 도구 7종 완결

## 무엇을 자동화했나

유튜버 장피엠이 "바이브 코딩으로 앱을 만들어도 정작 회사에서는 못 쓴다"는 문제(신규
서비스 가입 승인·비용 품의·보안 검토 장벽으로 추정)를 "이미 회사가 승인한 구글
워크스페이스 안에서 만들면 된다"는 방식으로 우회한 사례. 구글 시트 + Google Apps
Script로 교육 신청 접수, 행사 QR 체크인, 수료증 발급 등 교육·행사 운영 도구 7개를
만들어 공개했다(무료 복제·프롬프트 템플릿 배포).

## 어떻게 구성했나 (아키텍처)

- **clasp CLI**(Google 공식 Apps Script 커맨드라인 도구)로 로컬 개발 환경을 Google
  Apps Script 프로젝트와 연결 — Claude Code·Codex로 로컬에서 코드를 작성하고 clasp로
  구글 시트에 바로 배포하는 구조.
- 접근 권한은 별도 로그인 기능을 만들지 않고 **구글 워크스페이스 계정 권한에 위임**
  (사내 이미 구축된 SSO·계정 체계를 그대로 재사용).
- 교육 신청 접수 자동화 → QR 체크인 → 수료증 발급까지 하나의 운영 흐름을 세 개 도구로
  나눠 구현, 영상에서 순서대로 시연.
- Apps Script의 한계(실행시간 제한 등 추정, 영상에서 "한계와 선택 기준"으로 언급)도
  함께 짚어 적용 가능 범위를 구분.

## 벤치마크 데이터

| 항목 | 내용 |
|---|---|
| 모델 | 미확인 (Claude Code·Codex 명시, 세부 모델명 없음) |
| 비용 | 미확인 (다만 "새로 가입하는 서비스도, 추가 비용도 없이"가 핵심 주장) |
| 권한 | 구글 워크스페이스 계정 권한 그대로 사용, 별도 로그인 기능 없음 |
| 성숙도 | production (제작자 본인이 실사용 중이며 템플릿·프롬프트까지 공개 배포) |

## 성과와 수치 (anecdotal — 제작자 1인 주장, 제3자 검증 없음)

- 구체적 시간 절감·비용 절감 수치는 영상에 없음. "신규 SaaS 가입·추가 비용 없음"이
  유일한 정량에 가까운 주장.
- 도구 7개(교육·행사 운영 도구 3개 포함) 완성, 무료 복제 템플릿·프롬프트까지 공개.

## 재현 가이드

- 난이도: 중 (clasp CLI 설치·Google Apps Script API 활성화가 선행 조건)
- 준비물: Google Workspace 계정, clasp CLI(`npm install -g @google/clasp`), Claude
  Code 또는 Codex
- 핵심 단계: ① Apps Script API를 사용자 설정에서 활성화 ② clasp CLI로 로컬-Apps Script
  프로젝트 연결 ③ Claude Code·Codex로 Apps Script 코드(Google Sheets 기반 UI·로직)를
  작성 ④ clasp로 배포 ⑤ 접근 권한은 신규 인증 체계를 만들지 않고 워크스페이스 계정
  권한을 그대로 활용
- 주의: 2027-03-01부터 clasp 기본 로그인 방식이 바뀐다고 제작자가 영상 설명에
  명시 — 그 이후 재현 시 로그인 절차가 영상과 다를 수 있음(제작자 페이지에 갱신 예정).

## 강의·AX 활용 포인트

- 강의: "바이브 코딩 산출물이 회사에서 안 쓰이는 이유"는 보안·조달 승인 같은 조직
  장벽이지 기술 장벽이 아니라는 점을 보여주는 좋은 사례 — 이미 승인된 플랫폼(여기서는
  Google Workspace) 안에서 자동화를 완결하는 전략을 "사내 도구 내재화" 모듈 소재로
  쓸 수 있다. [[jangpm-web-crawler-claude-code-codex]]·[[jangpm-motion-graphic-agent-claude-code-codex]]·
  [[jangpm-slide-master-claude-code-codex]]류 기존 장피엠 영상들과 같은 "코딩 모르는
  직장인용 Claude Code/Codex 활용" 결의 연장선.
- AX: 신규 SaaS 도입 전 품의·보안검토 과정을 생략할 수 있다는 점에서, 사내 "그림자 IT"
  허용 범위를 구글 워크스페이스처럼 이미 승인된 플랫폼으로 한정하는 거버넌스 모델의
  실무 예시로 쓸 수 있다.

## 출처

- [YouTube — 바이브 코딩으로 만든 앱, 회사에서 안 쓰이나요? 구글 시트만으로 사내 업무 도구를 만들어보세요! (장피엠, 2026-12-22)](https://www.youtube.com/watch?v=15r7EPcQ8vk)
- raw: [[raw/2026-12/jangpm-clasp-appsscript-office-tools]]
