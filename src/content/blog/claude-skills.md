---
title: CLAUDE - Skills
description: claude 에서 skill 사용 방법 정리
draft: false
pubDate: 2026-11-29
updatedDate: ''
category: CLAUDE
tags:
  - claude
  - ai
heroImage: ''
---

> 특정 작업을 할 때 필요한 메뉴얼과 도구를 한 묶음으로 만들어둔 것.내가 그 작업을 하려는 걸 감지하면 자동으로 꺼내서 참고함.

- 내가 매번 처음부터 생각 안해도 됨.
- 좋은 방법이 이미 메뉴얼에 적혀있어서, 내가 그대로 따라가면 일관된 결과가 나옴.

### Skills vs Slash Commands vs Subagents

|  | Slash Command | Skill | Subagent |
| --- | --- | --- | --- |
| 파일 | `.claude/commands/*.md` | `.claude/skills/<name>/SKILL.md` | `.claude/agents/*.md` |
| 호출 | 내가 `/명령어` 수동 | 내가 상황 보고 자동 로드 | 내가 작업 위임할 때 |
| 내용 | 프롬프트 템플릿(단순) | 매뉴얼 + 참고자료 + 스크립트(풍부) | 또 다른 에이전트 정의 |
| 컨텍스트 | 내 컨텍스트에 그대로 들어온다. | 처음엔 description만 로드, 필요할 때 전체 로드 | 별도 컨텍스트엥서 실행 |
| 쓰는 때 | 자주 반복하는 간단한 요청 | 복잡한 절차 + 참고자료가 많은 작업 | 조사/구현 등 큰 작업을 떼어낼 때 |

- Command : 자주 치큰 건 긴 프롬프트 단축어
- Skill : 작업 메뉴얼+ 도구 상자
- Subagent : 하청 전문가

### Skills 작업 위치

```plain
~/.claude/skills/              ← 모든 프로젝트 공통 (개인)
└── my-skill/
    └── SKILL.md

<프로젝트>/.claude/skills/     ← 이 레포 전용 (팀 공유)
└── new-feature/
    └── SKILL.md
```

> `Skill` 하나 당 폴더 하나. 꼭 `SKILL.md` 라는 이름의 파일이 있어야 함. 보조 파일(스크립트, 참고 문서)은 같은 폴더 아래 자유롭게.

### 작성 방법

> 구조는 `frontmatter(머리) + 본문(몸)` 두 덩어리로 구성되어져 있음

```plain
---
name: new-feature
description: src/features/ 아래에 새 기능 폴더를 표준 구조로 생성한다. 사용자가 "새 기능 만들기", "feature scaffold", "feature 추가" 같은 말을 할 때 사용.
---

# New Feature Scaffolding

## 언제 쓰나
사용자가 feature를 새로 만들 때.

## 절차

1. feature 이름을 snake_case로 확인
2. 아래 폴더/파일 생성:
   - screens/<Name>Screen.tsx
   - components/{atoms,molecules,organisms}
   - hooks/
   - ...

(이하 매뉴얼)
```

**Frontmatter (매우 중요!)**

| 키 | 역할 |
| --- | --- |
| `name` | 스킬 식별자 (폴더명과 일치 추천) |
| `description` | "언제 이 skill을 꺼낼지" 판단하는 유일한 기준 |

**description**

- description 이 skill의 운명을 결정한다.

> 세션 시작 시 보는 건 `이름 + description` 한 줄씩만. 본문은 내가 "이거 지금 필요하네" 라고 판단해야 비로소 로드된다.

- 트리거 키워드를 명시 : 사용자가 X, Y, Z 할 때 사용
- 구체적으로 : "코드 리뷰" <- 모호함. "PR 의 변경 파일에 대해 correctness 중심 코드 리뷰" <- 좋음
- 반드시 처음 몇 단어가 중요함
- 안 좋은 예시 : `description: 유용한 유틸` -> 언제 꺼낼지 모름 -> 안 쓰임
- 좋은 예시 : `description: src/features/아래에 신규 기능 폴더를 표준 Atomic Design 구조로 생성. 새 feature", "feature 추가", "scaffold" 요청 시 사용.` 

### 보조 파일

> Skill 폴더 안에 자유롭게 넣을 수 있다.

```plain
.claude/skills/new-feature/
├── SKILL.md           ← 매뉴얼 (필수)
├── scripts/
│   └── scaffold.sh    ← 실제 폴더 생성 스크립트
├── references/
│   └── naming.md      ← 네이밍 컨벤션 상세
└── templates/
    ├── Screen.tsx.tpl
    └── hook.ts.tpl
```

- SKILL.md 본문에서 템플릿은 `templates/Screen.tsx.tpl` 참고. 실제 생성은 `script/scaffold.sh<name>` 실행. 이런 내용을 참조하기

**핵심 설계 원칙**

- SKILL.md 자체는 짧게, 상세는 참고 파일로 분리.
- SKILL.md 는 트리거되면 전부 내 컨텍스트에 들어오지만, `references/`는 내가 필요하다고 판단될 때만 연다.

### Skill을 쓰기 좋은 상황 vs 나쁜 상황

**좋은 상황**

1. 반복되는 복잡한 절차 : "새 feature 만들기" -> 폴더 구조, 네이밍, 보일러플레이트가 정해져 있음.
2. 참고 자료가 많음 : SQLite 마이그레이션" -> 순서 틀리면 크래시 -> 체크리스트로 강제
3. 도메인 지식이 필요한 작업 : "Supercluster 양자화" -> 숨겨진 제약 많음

**안 어울리는 상황**

- 한 줄 요청 : 그냥 CLAUDE.md 에 쓰거나 command로 충분
- 매번 조건이 달라짐 : 매뉴얼화 안 됨
- 코드가 이미 다 알려줌 : 괜히 중복 문서화

**CLAUDE.md도 비슷한 걸 쓸 수 있지만 skill로 빼면**

- CLAUDE.md 본문이 안 길어진다. (매 턴 토큰 절약)
- 관련 스크립트 / 템플릿을 같은 폴더에 묶어 관리
- 필요할 때만 로드

**조심할 것**

1. description을 대충 씀 : 클로드가 skill 있는 줄 몰라서 안 꺼냄. 가장 큰 실패 원인.
2. SKILL.md 본문이 너무 김 : 트리거되는 순간 내 컨텍스트가 터진다. 상세는 `references/` 로 분리.
3. 스크립트가 복잡 : 실행 권한 (chmod +x) 안 준 채로 끝내면 안됨.

### 예제

**.claude/skills/new-feature/SKILL.md**

```plain
3. **라우트 연결**: `app/<name>/index.tsx` 생성, 해당 screen을 import.
4. **CLAUDE.md 확인**: 이 feature에 특수 규칙 필요하면 `src/features/<name>/CLAUDE.md` 추가 검토.

## 금지
- 전역 상태를 바로 만들지 말 것 → 꼭 필요하면 `store/` 아래
- `axios` 인스턴스 직접 생성 금지 → `src/services/apis/` 모듈 사용
- `SQLite.openDatabaseAsync` 직접 호출 금지 → `getDatabase()` 사용

## 체크리스트
- [ ] 폴더 생성됨
- [ ] 라우트 파일이 얇은 껍데기인지 (import만)
- [ ] CLAUDE.md의 의존 방향 준수 (Screen → Component → Hook → ...)
- [ ] `yarn lint` 통과

템플릿 세부는 `templates/` 참고.
```

**.claude/skills/new-feature/scripts/scaffold.sh**

```plain
#!/usr/bin/env bash
set -e
name=$1
[[ -z "$name" ]] && { echo "Usage: scaffold.sh <feature_name>"; exit 1; }

base="src/features/$name"
mkdir -p "$base"/{screens,components/{atoms,molecules,organisms},hooks,services,data/{repositories,datasources},types,constants,utils,styles}

echo "✅ $name feature scaffolded at $base"
```

**사용 흐름**

1. 내가 `새 feature allergy_check 추가해줘` 라 명령
2. 클로드는 아래처럼 생각함.

    - 세션 시작 때 본 description에 새 feature 키워드 있으면 `아, new-feature skill 있지!` 라고 생각.
    - SKILL.md 본문 업로드 -> 절차 / 금지 / 체크리스트 확인
    - `scripts/scaffold.sh allergy_check` 실행
    - 라우트 /CLAUDE.md 확인. 체크리스트 돌림.

**CLAUDE.md 대신 skill로 뺐을 때 장점**

1. CLAUDE.md 본문이 안 길어진다. (매 턴 토큰 절약)
2. 관련 스크립트 / 템플릿을 같은 폴더에 묶어서 관리.
3. 필요할 때만 로드된다.
