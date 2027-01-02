---
title: Supabase
description: BaaS(Backend as a Service)에 대한 이해와 supabase 에 대한 내용 학습
draft: false
pubDate: 2027-01-02
updatedDate: ''
category: 개발
tags:
  - backend
heroImage: ''
---

### Firebase랑 Supabase의 차이점

> Firebase와 같은 종류로 둘 다 `Baas(Backend as a Service)`이다. 앱에 필요한 서버를 직접 만들지 않고, 안들어진 서버 기능을 빌려 쓴다.

**차이점**

|  | Firebase | Supabase |
| --- | --- | --- |
| DB | Firesotre (NoSQL, 문서 형태) | PostgreSQL (SQL, 표 형태) |
| 데이터 관계 | 관계(조인)를 다루기 불편하다 | 테이블끼리 관계를 맺기 쉽다 |
| 권한 규칙 | Security Rules (전용 문법) | RLS (SQL로 행 단위 권한 지정) |
| 오픈소스 | 아님 | 오픈소스라 직접 호스팅도 가능 |
| 회사 | Google | Supabase |

- 서비스 안에 DB관계가 서로 많이 엮이고, 복잡하다면 SQL 기반인 Supabase를 선택하면 좋다.

### Supabase가 하는 일

| 기능 | 하는 일 |  |
| --- | --- | --- |
| Database | 데이터 저장 (Postgres) |  |
| Auth | 회원가입과 로그인 |  |
| RLS (행 단위 보안) | 누가 어떤 데이터를 볼 수 있는지 DB가 직접 검사한다. |  |
| Storage | 파일 저장소 |  |
| Edge Functions | 서버에서 도는 코드 |  |

### 구축하는 방법

> 코드(테이블, 권한, 서버 함수)는 이미 다 만들어져 있다. 계정을 만들고 연결하는 작업을 하면됨.

1. 프로젝트 만들기 (무료로 시작 가능)

- supabase.com 가입 -> New project -> 리전은 Northeast Asia (Seoul)
- DB 비밀번호는 따로 안전하게 보관하기

2. DB 테이블 만들기

```
brew install supabase/tap/supabase
supabase login
supabase link --project-ref <프로젝트ID> # 프로젝트 ID는 URL읜 xxxx 부분
supabase db push # migrations 폴더 안에 만들어 놓은 DB 관련 파일이 한 번에 적용됨
```

3. 앱과 연결

- 대시보드 Project Settings -> API에서 Project URL과 Publishable(anon) key를 복사한다.
- 프로젝트 루트에 `.env` 파일을 만든다.

```plain
# expo 기준
EXPO_PUBLIC_SUPABASE_URL=https://xxxx.supabase.co
EXPO_PUBLIC_SUPABASE_PUBLISHABLE_KEY=<publishable key>
```

- `service_role / sevret key` 는 DB를 마음대로 다룰 수 있는 관리자 키라서 절대 앱에 넣으면 안 된다.

4. 간편 로그인 (선택)

> 카카오, google, apple 개발자 콘솔에서 키를 발급받아 Supabase의 Authentication -> Providers에 입력한다.

### Supabase에서 제공하는 기능 관련 필요한 cs 지식

> Supabase는 기존 오픈소스 부품 여러 개를 묶어 만든 서비스이다. 그래서 부품마다 어떤 기술인지 알면, 필요한 CS 지식도 자연스럽게 정해진다.

```plain
앱 (supabase-js) - HTTPS / WebSocket
│
▼
API Gateway - 요청을 받아 각 서비스로 전달
- PostgREST : DB 테이블을 REST API로 자동 변환
- Auth(GoTrue) : 회원가입 / 로그인, JWT 발급
- Realtime : DB 변경을 WebSocket으로 전달
- Storage : 파일은 S3에, 파일 정보는 Postgres에
- Edge Functions : Deno로 돌아가는 서버 함수
│
▼
PostgreSQL : 모든 것의 중심이됨
```

> 핵심은 모든 길이 Postgres로 모인다는 것. 권한 검사도, 파일 정보도, 사용자 정보도 결국 Postgres 안에 있다.

1. Database (PostgreSQL)

> 데이터를 표(테이블)로 저장하고 SQL로 다루는 관계형 DB이다.

| CS 지식 | 왜 알아야 하나 |
| --- | --- |
| 관계형 모델, 정규화 | 테이블을 어떻게 난고, 외래키로 어떻게 연결할지 정하는 기준 |
| SQL (JOIN, GROUP BY, 서브쿼리) | 모든 작업의 기본 |
| 인덱스 (B-Tree) | 인덱스가 없으면 데이터가 많아질 때 느려지는 이유, 어떤 컬럼에 인덱스를 걸어야되는지를 알 수 있음 |
| 실행 계획 (EXPLAIN ANALYZE) | 쿼리가 왜 느린지 직접 확인하는 방법 |
| 트랜잭션과 ACID | "돈은 빠졌는데 주문은 안 생김"같은 상황을 막는 원리 |
| 격리 수준, MVCC, 락 | 여러 사람이 동시에 수정할 때 생기는 문제 (데드락 포함). Postgres가 동시성을 처리하는 방식 |
| WAL (Write-Ahead Log) | 장애가 나도 데이터가 안전한 이유. 복제와 Realtime의 기반이기도 함 |
| 커넥션 폴링 | Postgres는 연결 1개당 프로세스 1개를 쓴다. 그래서 연결 수가 제한되고, Supavisor 같은 풀러가 필요함 |
| 마이그레이션 | DB 구조 변경을 코드로 관리하는 방법 |

2. Auth (로그인)

> 로그인에 성공하면 서버가 JWT를 발급하고, 이후 요청마다 그 토큰을 보내 "나는 누구다"를 증명한다.

# (이어서 공부)
