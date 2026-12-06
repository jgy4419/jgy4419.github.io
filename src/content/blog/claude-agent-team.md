---
title: CLAUDE - agent team
description: 클로드로 agent team 만들어서 사용해보기
draft: false
pubDate: 2026-12-06
updatedDate: ''
category: 개발
tags:
  - claude
heroImage: ''
---

- subagent : 직원 한 명에게 심부름
- agent team : 매니저가 여러 직원에게 역할을 나눠주고 결과를 교차검증하고, 종합까지 하는 하나의 팀

> 여러 명 + 조율 개념이 추가됐다. subagent는 재료(작업자 1명), 에이전트 팀은 그 재료들을 **구조적으로 엮는 것**

```plain
[오케스트레이터(매니저)]
        │
   ┌────┼────┬────┐        ← ① 역할 나눠 동시 투입 (fan-out)
   ▼    ▼    ▼    ▼
 버그  보안  성능  중복    (각자 다른 관점으로 탐색)
   └────┴────┴────┘
        │ 발견 사항 모음
        ▼
   ┌────┴────┐            ← ② 각 발견을 "검증 전담" 에이전트가 재확인
   ▼         ▼               (진짜 버그인지 반박 시도)
 검증A      검증B
        │
        ▼
   [종합 에이전트]          ← ③ 살아남은 것만 모아 최종 보고
```

> 나누고 (fan-out) -> 검증 하고 (verify) -> 종합 (synthesize) 이 에이전트 팀의 뼈대이다.

**subagent와 결정적으로 다른 점 3가지**

|  | 단일 subagent | 에이전트 팀 |
| --- | --- | --- |
| 인원 | 1명 | 여러 명 |
| 조율 | 없음 (그냥 결과 받음) | 애니저가 흐름을 설계 |
| 검증 | agent 말을 믿음 | 다른 에이전트가 교차검증 |
| 품질 | 1명의 판단 | 여러 관점 -> 놓침, 오판 줄어듦 |

> 특히 검증이 핵심이다. 에이전트 1명은 그럴듯하지만 틀린 답을 자신 있게 내놓을 수 있는데, 팀은 다른 에이전트가 반박을 시도해서 가짜를 걸러냄. (혼자서는 못 하는 일)

**자주 쓰는 팀 패턴 (개념 위주)**

| 패턴 | 뭐 하는지 | 언제 |
| --- | --- | --- |
| 판정단(judge panel) | 여러 안을 독립적으로 만들고 점수매겨 최선 선택 | 설계, 의사 결정 |
| 적대적 검증 | 발견마다 "반박 전담" N명 투입, 다수가 반박하면 폐기 | 리뷰, 버그 찾기 |
| 멀티 모달 탐색 | 각자 다른 방식으로 검색(이름별/내용별/시간별) | 빠짐없는 탐색 |
| 마를때까지 반복 | 새로운 게 안 나올 때까지 탐색 라운드 반복 | 전수 감사 |

- 에이전트 팀을 자동으로 조율해주는 게 Workflow 기능이다.
- `find -> verify -> synthesize` 같은 흐름을 스크립트로 정해두면 수십 명의 에이전트를 결정적으로 (순서대로, 병렬로) 돌려준다.
- 다만 이건 토큰을 많이 써서 사용자가 명시적으로 요청해야만 돌아간다.

### 실제로 작은 팀 만들어보기

**생성 방법**

1. 말로 요청 (추천, 기본값)

> `~ 를 3개 관점으로 리뷰하는 팀 만들어서 돌려줘` 라고 하면 JS 워크플로 스크립트를 대신 작성해준다.

2. 직접 JS 작성

> 가능은 하지만 보통 불필요함. 워크플로 문법(pipeline, parallel, agent, 스키마)을 알아야 해서 처음엔 권장하지 않음.

3. 저장해두고 이름으로 재사용

> 같은 팀을 반복해서 쓸 거면, 스크립트를 `.claude/workflows/` 폴더에 저장. 그 다음부터는 `"mini-review-team"` 워크플로 돌려줘. 이름으로 부를 수 있음

**저장 위치**

- 에이전트 팀(워크플로)은 subagent 처럼 영구 폴더에 저장되는 게 아닌 실행 시 세션 디렉토리에 자동 저장된다.

|  | subagent(code-reviewer) | 에이전트 팀(워크플로) |
| --- | --- | --- |
| 위치 | \~/.claude/agents/ | 세션 디렉터리 안(.../세션 ID/workflows/scripts/) |
| 형식 | .md (선언형 - 성격 설명) | .js (명령형 - 조율 스크립트) |
| 성격 | "이런 직원" 젖ㅇ의 | "이 팀을 이렇게 돌려라" 절차 |
| 재사용 | 자동 등록, 어디서나 /agents | 세션별 자동 저장, 영구 등록은 별도 |

- subagent는 "누구"를 md로 선언하고, 에이전트 팀은 "흐름"을 실제 JS 코드로 작성한다.
- 그래서 팀 파일을 열어보면 `pipeline(), parallel(), agent()` 같은 조율 명령이 보임.
- 소스 안에 "나누고 -> 검증하고 -> 종합" 구조가 그대로 코드에 박혀있다.

**영구 재사용 하고 싶을 땐**

> `.js` 파일을 `.claude/workflows/` 폴더에 넣으면 이름으로 부를 수 있는 저장된 워크플로가 된다.
> 지금 돌린 팀이 마음에 들면 완료 후 옮기면 된다.

**작성된 js 파일**

```plain
export const meta = {
  name: 'mini-review-team',
  description: 'video.py를 3개 관점으로 리뷰하고 각 발견을 적대적으로 검증하는 미니 에이전트 팀',
  phases: [
    { title: 'Find', detail: '버그/보안/성능 3개 관점 병렬 리뷰' },
    { title: 'Verify', detail: '각 발견을 반박 시도로 교차검증' },
  ],
}

const TARGET = '/Users/jeong-gyuyeong/Desktop/dev/study/videMaker_20261013/app/routes/video.py'

const FINDINGS_SCHEMA = {
  type: 'object',
  properties: {
    findings: {
      type: 'array',
      items: {
        type: 'object',
        properties: {
          location: { type: 'string', description: '파일:줄번호' },
          severity: { type: 'string', enum: ['critical', 'major', 'minor'] },
          summary: { type: 'string', description: '한 문장 요약' },
          detail: { type: 'string', description: '왜 문제인지 + 제안' },
        },
        required: ['location', 'severity', 'summary', 'detail'],
      },
    },
  },
  required: ['findings'],
}

const VERDICT_SCHEMA = {
  type: 'object',
  properties: {
    isReal: { type: 'boolean', description: '실제 문제가 맞으면 true' },
    reasoning: { type: 'string', description: '반박 시도 결과 근거' },
  },
  required: ['isReal', 'reasoning'],
}

const LENSES = [
  { key: 'bug', prompt: '버그와 정확성(로직 오류, 엣지 케이스, 미정의 변수, 예외 처리, 0-division 등)' },
  { key: 'security', prompt: '보안(입력 검증 부재, DoS, 비밀값 노출, 인젝션, 신뢰할 수 없는 입력)' },
  { key: 'quality', prompt: '성능과 코드 품질(중복 코드, 리소스 누수, 비효율적 패턴, 연결 재사용)' },
]

log(`대상 파일: ${TARGET}`)
log('① 3개 관점 리뷰 → ② 각 발견 적대적 검증')

const results = await pipeline(
  LENSES,
  // ① 탐색: 관점별 리뷰
  (lens) => agent(
    `${TARGET} 파일을 읽고 "${lens.prompt}" 관점에서만 리뷰해라. ` +
    `이 파일은 FastAPI 영상 생성 프록시 라우터다. 실제 코드를 근거로 한 문제만 보고하고, 스타일 취향 지적은 하지 마라.`,
    { label: `find:${lens.key}`, phase: 'Find', schema: FINDINGS_SCHEMA, agentType: 'code-reviewer' }
  ),
  // ② 검증: 각 발견을 반박 시도
  (review, lens) => parallel((review?.findings || []).map((f) => () =>
    agent(
      `다음 코드 리뷰 지적이 진짜 문제인지 ${TARGET} 를 직접 읽어 검증하라. ` +
      `적극적으로 반박을 시도하라 — 확신이 없으면 isReal=false 로 기울여라.\n\n` +
      `지적 위치: ${f.location}\n심각도: ${f.severity}\n요약: ${f.summary}\n상세: ${f.detail}`,
      { label: `verify:${f.location}`, phase: 'Verify', schema: VERDICT_SCHEMA }
    ).then((v) => ({ ...f, lens: lens.key, verdict: v }))
  ))
)

const all = results.flat().filter(Boolean)
const confirmed = all.filter((f) => f.verdict?.isReal)
const rejected = all.filter((f) => !f.verdict?.isReal)

const rank = { critical: 0, major: 1, minor: 2 }
confirmed.sort((a, b) => (rank[a.severity] ?? 9) - (rank[b.severity] ?? 9))

log(`발견 ${all.length}건 → 검증 통과 ${confirmed.length}건 / 반박 폐기 ${rejected.length}건`)

return {
  summary: { total: all.length, confirmed: confirmed.length, rejected: rejected.length },
  confirmed: confirmed.map((f) => ({ severity: f.severity, location: f.location, summary: f.summary, detail: f.detail, lens: f.lens })),
  rejected: rejected.map((f) => ({ location: f.location, summary: f.summary, why: f.verdict?.reasoning })),
}
```
