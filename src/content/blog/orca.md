---
title: ORCA
description: ORCA 를 사용해서 AI 개발 작업을 관리하는 통합 작업 공간으로 활용
draft: false
pubDate: 2026-12-16
updatedDate: ''
category: 개발
tags:
  - ai
heroImage: ''
---

## 1 .ORCA의 주요 기능 전체 구조

1. Workspace 관리

- 여러 프로젝트 등록
- 프로제그별 작업 공간(Worktree) 생성
- 작업별 브랜치와 차일 분리
- 여러 작업을 사이드바에서 관리

2. AI Agent 관리

- Claude Code, Codex, Gemini 등 실행
- Chat UI 와 Terminal 전환
- 여러 Agent 동시 실행
- Coordinator / Worker 방식의 작업 분배

3. Git 통합 관리

- Worktree 별 변경 사항 확인
- Diff 비교 및 코드 리뷰
- Commit / Push / PR
- 작업별 브랜치 관리
- AI가 작성한 코드 변경 사항 검토

4. Browser / Editor

- 내장 Chromium 브라우저
- 프로젝트별 브라우저 탭
- 개발 서버 결과 확인
- DevTools 활용
- Design Mode 를 통한 UI 확인 및 피드백

5. Terminal / CLI

- 터미널 분할
- 자주 사용하는 명령어 저장 (Quick Commands)
- Agent가 실행 및 명령 제어
- Orca CLI를 이용한 자동화

6. Remote 개발 환경

- SSH를 통한 원격 서버 연결
- 원격 Linux 에서 Agent 실행
- 로컬 PC 에서 원결 프로젝트 편집
- 별도 Orca Server 및 Cloud VM 활용

7. 자동화 / 확장

- MCP, Hooks, Skills 연동
- Slack, GitHub, Linear 등 연동
- Bots 를 통한 외부 작업 요청
- 반복 작업 자동화

> 위 기능들을 제공한다. 각 상세 기능 사용법 및 설명은 게시물을 업데이트 꾸준히 하면서 작성할 예정
