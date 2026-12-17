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

### Worktree

> 일반적으로 Git 작업 방식은 아래와 같다

```plain
프로젝트
ㄴ main
  ㄴ feature/기능명
```

- 브랜치를 변경하면서 작업하면 기존 작업과 새 작업이 같은 디렉터리를 공유한다.
- 반만 ORCA는 Worktree를 활용해 작업별로 별도의 디렉터리를 만든다.

**아래 작업을 동시에 시킬 수 있다.**

- Claude Code : 로그인 API 구현
- Codex : 로그인 화면 UI 리펙토링
- Claude Code : 기존 코드의 버그 분석

각 작업이 서로의 파일을 덮어쓰지 않고 진행할 수 있다는 게 핵심이다.

단, Worktree 는 파일 브랜치를 격리하는 것이지 보안 샌드박스는 아니라서 Agent 의 파일 접근 및 실행 권한은 별도로 관리해야된다.

**일반 터미널 분할해서 각각 명령하는 것과 Worktree는 서로 대체 관계가 아니다.**

- 터미널 분할 : 화면과 명령 실행 공간을 나누는 것
- Worktree : Git 프로젝트의 실제 작업 디렉터리와 브랜치를 분리하는 것

### Agent 를 여러 개 실행하는 방법

ex. 아래와 같은 형태로 기능을 개발한다 생각해보자.

```plain
              개발자 (전체 작업을 정의하고 최종 검토)
                           ↓
                  Coordinator Agent
      ↓                    ↓                   ↓
Agent A (API 구조 분석)  Agent B (에러 처리 개선) Agent C (테스트 코드 작성)
                           ↓
      개발자 최종 통합 (Diff 검토 -> 테스트 -> Merge)
```

이런 방식이 Agent Orchestration 이다.

- 단, Coordinator가 Worker 를 실행하는 기능은 단순히 터미널 세 개를 여는 것과 다르고, 작업 간 의존성과 파일 충돌을 고려해야 한다.
- 특히 서로 같은 파일을 수정하는 작업은 병렬화하지 않는 편이 좋다.

### Browser 기능

> ORCA 에는 Worktree 별로 독립된 Chromium 브라우저가 있다.

**React 프로젝트를 개발한다면**

1. Worktree 생성
2. 터미널에서 `npm run dev` 실행
3. ORCA 브라우저에서 `localhost:5173` 접속
4. 화면 확인 
5. Agent에게 UI 수정 요청
6. 새로고침 후 결과 확인

이런 방식으로 브라우저는 Agent가 자동으로 조작할 수도 있다.

또한 Design Mode 를 사용하면 실제 화면의 요소를 확인하고 UI 수정 피드백을 전달하는 작업도 가능하다.

### Quick Commands

- 매번 터미널을 열고 동일한 명령어를 입력하지 않도록 명령어를 저장하는 기능이다.

| 이름 | 명령어 |
| --- | --- |
| Frontend Dev | `npm run dev` |
| Frontend Build | `npm run build` |
| Backend Dev | `uvicorn app.main:app --reload` |
| Python Test | `pytest` |
| Git Status | `git status` |

- Settings -> Quick Commands 에서 설정할 수 있다.
- 프로젝트별 명령어와 전체 프로젝트에서 공통을 사용하는 명령어를 구분할 수 있다. Agent 실행용 프롬프트도 저장 가능하다.

### Remote SSH 기능

> ORCA 는 로컬에서만 작업하는 프로그램이 아니다. 아래처럼 구성이 가능.

```plain
[집 MacBook]
    |
    | ORCA
    |
    +---- Local Workspace
    |       React 프로젝트
    |
    +---- SSH Workspace
            |
            +---- 회사 Linux 서버
                    |
                    +---- Python
                    +---- FastAPI
                    +---- ComfyUI
                    +---- GPU
```

- 원격 Worktree를 생성하면 원격 서버에서 Agent와 Git 작업을 실행하고, 로컬 ORCA에서 편집 Diff 확인을 할 수 있다.

### Orca CLI

> 일반 터미널에서 Orca의 작업 공간, Agent, 브라우저 등을 제어할 수 있는 기능이다.

**활용 영역**

- Worktree 생성 및 조회
- Agent 터미널 실행 및 제어
- 브라우저 자동화
- 파일 및 Diff 열기
- 자동화 작업 실행
- Skills 설치
