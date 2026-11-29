---
title: CLAUDE - Hooks
description: claude rules 파일 관리
draft: false
pubDate: 2026-11-29
updatedDate: ''
category: CLAUDE
tags:
  - ai
  - claude
heroImage: ''
---

## Hooks

> 클로드가 특정 행동을 할 때 하네스(Claude Code 자체)가 자동으로 실행하는 쉘 명령이다.

- 내가 실행하는 게 아닌 하네스가 실행함.
- 그래서 내가 안 할래\~ 그런 건 안 되며, 강제성이 있음.
- Memory나 CLAUDE.md 로는 매번 \~해라 를 보장은 못하지만 hook은 보장해준다.

**ex**

```plain
{
  "hooks": {
    "PostToolUse": [ # 이벤트별 배열
      {
        "matcher": "Edit|Write", # 어떤 도구에서 발동하는지?
        "hooks": [ # 그때 돌릴 명령들의 배열
          { 
            "type": "command", 
            "command": "npm run format" 
          }
        ]
      }
    ]
  }
}
```

> 해석 : 내가 Edit 이나 Write 도구를 쓸 때마다, 하네스가 `npm run format` 을 자동으로 실행하도록 할 것. (코드 수정하면 자동 포맷팅)

**객체 구성**

| 속성 | 필수 | 설명 |
| --- | --- | --- |
| `type` | o | 지금은 "command" 하나 뿐 |
| `command` | o | 실제 쉘에서 돌릴 명령 문자열 |
| `timeout` | x | 초 단위. 기본 60초. 넘으면 강제 종료 |

**matcher 속성 종류**

> `Stop, SessionStart, UserPromptSubmit` 처럼 도구와 무관한 이벤트는 matcher 자체가 의미 없음. 생략하거나 `"*"` 로 설정

- `"matcher": "Edit"` : Edit 만 가능
- `"matcher": "Edit|Write"` : Edit 또는 Write
- `"matcher": "Edit|Write|MultiEdit"` : 셋 중 하나
- `"matcher": "Bash` : Bash 만
- `"matcher": "*"` : 전부

### 이벤트 종류

| 이벤트}언제 | 대표 용도 |
| --- | --- |
| `PreToolUse` | 도구 실행 직전 |
| `PostToolUse` | 도구 실행 직후 |
| `UserPromptSubmit` | 사용자가 메시지 보낸 직후 |
| `Stop` | 내 응답 끝날 때 |
| `SubagentStop` | 서브에이전트 끝날 때 |
| `SessionStart` | 세션 시작 시 |
| `PreCompact` | 컨텍스트 압축 전 |
| `Notification` | 승인 대기 |

### 주의사항

1. 보안 : hooks는 내 계정 권한으로 돈다. (`settings.json`을 공유하면 다른 사람 머신에서도 그대로 실행함. 그래서 민감한 명령 금지. 레포 공개 시 검토 필요)
2. 성능 : 매 Edit 마다 2초 걸리면 체감이 심하다. 빠르게 끝나는 스크립트로 짜기 (왜 2초?)
3.디버깅 : `stdout/sterr` 가 Claude Code UI에 나오는데, 복잡하면 로그 파일에 쓰기.

### 예제

**수정한 파일만 eslint 돌리기**

```plain
// settings.json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write|MultiEdit",
        "hooks": [
          {
            "type": "command",
            "command": ".claude/hooks/lint-changed.sh",
            "timeout": 30
          }
        ]
      }
    ]
  }
}

// .claude/hooks/lint-changed.sh
# stdin으로 들어온 JSON에서 수정된 파일 경로 뽑기
file=$(jq -r '.tool_input.file_path // empty')

# .ts/.tsx/.js/.jsx 아니면 통과
[[ "$file" =~ \.(ts|tsx|js|jsx)$ ]] || exit 0

# 그 파일만 린트
yarn eslint --fix "$file"
```

- 실행 전 한 번만 실행

> 입력하는 이유 : 새로 스크립트 파일을 만들면 보안상 기본적으로 "읽기/쓰기" 권한만 주어지고 "실행" 권한은 빠져 있다. 이 상태에서 Claude Code 가 훅을 작동시키려 하면 `Permission denied (권한 거부)` 에러가 발생하며 스크립트가 멈춤.

```plain
#Claude Code 가 특정 시점에 코드 검사 스크립트(lint-changed.sh)를 자동으로 실행할 수 있도록 해당 파일에 실행 권한을 부여하는 터미널 명령이다.
# chmod : 읽기, 스기, 실행 권한을 변경하겠다는 명령.
# +x : 파일에 실행 권한을 추가하겠다는 의미.
chmod +x .claude/hooks/lint-changed.sh
```

- 효과 : ex. `foo.tsx` 수정 시 -> `fot.tsx` 만 린트. 2초 안쪽

### 정리

- 이벤트마다 여러 hook 등록한다. ex. `PostToolUse` 시점에 걸어놓은 hook 순차적으로 모두 실행.
- hook 은 sh 파일이나 쉘에 돌릴 수 있는 명령어을 인라인으로 넣어도 됨 ex1. `npm run build` ex2. `python3 .claude/hooks/check.py`모두 가능.
- `exit 0`은 성공 (아무 일 없음, 다음으로 넘어 감)
- `exit 2` 은 특별 신호
- `exit 1, 3, ... 기타` 은 그냥 에러 알림
-
