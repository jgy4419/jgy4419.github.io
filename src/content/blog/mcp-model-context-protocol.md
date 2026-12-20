---
title: MCP (Model Context Protocol)
description: MCP에 대한 개념과, 예제 만들어보기
draft: false
pubDate: 2026-12-20
updatedDate: ''
category: 개발
tags:
  - claude
  - ai
heroImage: ''
---

### MCP란?

> Claude 같은 AI 앱을 외부 도구나 데이터와 연결하는 표준 규격이다. 서버를 한 번 만들면 MCP를 지원하는 여러 앱에서 쓸 수 있다.

- Claude, Gemini, ChatGPT 등 외부 시스템 (CRM, 캘린더, 노션 등)을 하나로 표준 방식으로 연결해주는 규칙.
- 즉, AI와 외부 시스템의 내부 구조가 아무리 달라도, MCP라는 공통 약속만 지키면 서로 대화가 가능한 것이다.

**프로토콜(protocol)**

> 서로 다른 시스템이 데이터를 주고받기 위해 미리 정해둔 공통 약속이다.
> 서로 다른 언어를 쓰는 사람들이 "우리 앞으로 영어로 얘기하자"고 정하는 것과 같은 원리이다.

### API 연동의 한계

**API(Application Programming Interface)란?**

> 서로 다른 소프트웨어가 데이터를 주고받을 수 있게 해주는 연결 규칙

- MCP 이전에는 흩어진 정보를 AI와 연결하기 위해 API 를 사용했다.
- 하지만 AI 모델마다, 외부 시스템마다 연결 방식이 전부 달라서 API를 하나하나 개별로 만들고 관리해야했다.
- 즉, API 방식은 AI와 시스템이 늘어날수록 연결 구조가 기하급수적으로 복잡해지는 한계가 있다.

### MCP 등장으로 달라진 점

1. 개발 생산성, 확장성 향상

> 외부 시스템을 MCP로 한 번 연결해두면 여러 AI에서 그대로 쓸 수 있다.
> AI가 추가돼도 별도 API를 개발할 필요가 없어서, 반복 개발과 비용이 함께 줄어든다.

2. 유지보수 부담 감소

> 기존 API 방식이면 연결된 모든 API를 모두 수정해야 했지만, MCP를 활용하면 연결된 MCP 서버 하나만 수정하면 된다.

3. 보안 리스크 감소

- API 는 시스템이 직접 연결되기 때문에 연결 지점이 늘어날수록 보안 리스크도 함께 커진다.
- MCP는 MCP 서버라는 단일 창구로만 외부 시스템에 접근하고, 인증이랑 권한 관리도 한 곳에서 통합되기 때문에 리스크가 크게 줄어든다.

### MCP  동작 원리

**구성 요소 : MCP Host, MCP Client, MCP Server**

- MCP Host : Gemini, ChatGPU, Claude 같은 AI 모델
- MCP Client : MCP 호스트와 MCP 서버를 연결해주는 중간 역할을 하는 장치
- MCP Server : AI가 실제로 접근하는 외부 시스템

**MCP 작동 과정 : 요청부터 답변까지**

> ex. AI 에게 내일 미팅하는 고객사 정보 요청해줘 라 요청

1. 의도 파악 : AI는 요청을 "내일 미팅 조회 + 고객 정보 정리"로 해석하고, 필요한 데이터가 어느 시스템에 있는지 판단한다. (미팅 = 캘린더, 고객 = CRM, 최근 소통 = 이메일)
2. 도구 조회 : AI(호스트)가 클라이언트를 통해 캘린터, CRM, 이메일 각각의 MCP 서버에 요청을 보낸다.
3. 서버 응답 : 각 서버가 요청을 처리해서 결과를 반환한다. 캘린더는 미팅 일정을, CRM은 고객 기본 정보와 거래 이력을, 이메일은 최고 주고받은 내용을 전달한다.
4. 최종 답변 생성 : AI는 이 정보를 종합해 내일 오후 2시에 미팅 예정인 A사는 \~\~\~ " 이런 식으로 정리해서 알려준다.

### 연결 방법

```plain
# 원격 서버 (HTTP) ex. 노션
claude mcp add --transport http notion https://mcp.notion.com/mcp

# 내 컴퓨터에서 실행하는 서버 stdio -- 뒤가 실행 명령
claude mcp add --transport stdio my-server -- node server.js

claude mcp list # 상태 확인
claude mcp get notion # 상태 정보
claude mcp remove notion # 제거
```

### MCP 생성 방법

> Claude Code 에서 말로 MySQL을 조회하고 변경하는 로컬(stdio) MCP 서버

- 패키지 : `@modelcontextprotocol/sdk(MCP), mysql2(DB 연결), zod(입력 형식 검증)`

**동작 방식**

> 내가 Claude Code한테 명령 -> mysql-manager(server.js) -> MySQL(localhost:3306/study) 에 반영

**조건**

| 도구 | 역할 | 조건 |
| --- | --- | --- |
| `add_db` | DB 등록 | 비밀번호는 받지 않고 `connections.json` 에 직접 입력 |
| `list_dbs` | 등록 목록 | 비밀번호는 표시하지 않음 |
| `use_db` | DB 선택 | 재시작하면 다시 선택 |
| `create_table` | 테이블 생성 | `CREATE TABLE` 만 가능 |
| `query` | 조회 | 읽기 전용, 최대 50행 제한 |
| `insert` | 추가 | 단순 `INSERT INTO`만 가능, 확인 없이 실행 |
| `change` | 수정 / 삭제 | 단일 테이블, WHERE 필수, 반영 방식 확인 후 실행 |

> `change` 의 반영 방식 : 복사본에서만 시험 / 백업 후 원본에 반영 / 원본에 바로 반영. 취소하면 변경하지 않는다.

**작업 순서**

```plain
# 1. 프로젝트 생성
mkdir -p ~/경로/db-mcp && cd ~/경로/db-mcp
npm init -y && npm pkg set type=module
npm i @modelcontextprotocol/sdk zod mysql2

# 2. MySQL 준비
brew services start mysql
mysql -u root -e "CREATE DATABASE IF NOT EXISTS study"

# 3. Claude Code에 등록
claude mcp add --scope user --transport stdio mysql-manager -- node ~/경로/server.js # server.js 코드는 위 조건을 참고해서 만들어 달라 명령하기
claude mcp get mysql-manater # Connected 확인

# 4. Claude Code 를 재시작하고 말로 실행하기
ex. DB 등록해줘, ~데이터 만들거 3명 추가, 조회해줘, 데이터 ~를 ~로 변경해줘
```

**mcp 프로젝트 폴더 구조**

```plain
db-mcp ls
connections.json  node_modules      package-lock.json package.json      server.js
```

- connections.json : 연결할 db 
- server.js : mcp 등록할 서버. claude code 에 명령 시 mcp가 실제로 동작되는 내부 로직들이 담겨져 있다.

**자주 쓰는 명령**

```plain
claude mcp list # 전체 상태
claude mcp get mysql-manager # 상태 정보
claude mcp remove mysql-manager -s user #등록 해제
/mcp # Claude Code 안에서 상태 확인
```

> `server.js` 를 수정하면 Claude Code 를 재시작 해야 반영된다.
