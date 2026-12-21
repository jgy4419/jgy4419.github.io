---
title: 리눅스 서버 자체에 logrotate 설정 방법
description: 리눅스 서버 자체에 서버 로그를 세팅하는 방법 정리
draft: false
pubDate: 2026-12-22
updatedDate: ''
category: 개발
tags:
  - linux
heroImage: ''
---

> python api 서버 자체에서 로그 세팅을 진행했다. (`/var/log/python 경로에`) 그런데 하루가 지날 때마다 로그가 오늘 날짜별로 쌓이지 않는 문제가 있었다.

### 설정된 곳 확인해보기

> 다른 서버랑 비교해서 문제가 되는 리눅스 서버에서 logrotate를 관리하는 곳에 설정이 적용되어져 있는지 확인

- `ls -al /etc/logrotate.d/` 확인
- 확인 결과 시스템 기본에 대한 설정만 적용되어져 있었음. 즉, `/var/log/python` 경로에 쌓이는 로그 설정 파일이 없었다.
- `/var/log/python` 경로에 logrotate 가 쌓이도록 설정 추가

```plain
cat > /etc/logrotate.d/python <<'EOF'
/var/log/python/*.log {
  daily
  rotate 4
  missingok
  notifempty
  dateext
  copytruncate
  create 0664 test test
}
EOF
```

- `cat` : 파일 내용을 출력하는 명령어
- `>` : 출력 결과를 파일에 저장하는 리다이렉션
- `/etc/logrotate.d/python` : 저장할 파일 경로
- `<<'EOF'` 의 `<<` 는 Here Document(히어 도큐먼트)라고 부르며 "지정한 종료 문자열이 나올 때까지 입력한 여러 줄을 하나의 입력으로 데이터로 전달하겠다" 라는 뜻이다.
- 여기서는 `EOF` 가 종료 문자열이다. 입력 종료를 알리는 표시이며, 종료 표시까지 입력하면 셸이 명령을 실행하고 파일에 내용을 저장한다.

**주의할 점**

> `cat > 파일명` 입력 시 기존 파일이 있다면 기존 내용이 전부 삭제되고 새로운 내용으로 덮어씌워진다.

> `cat >> 파일명` 이렇게 `>>` 를 사용하면 기존 내용 뒤에 추가된다.

보통 설정 파일을 빠르게 생성할 때 자주 사용한다.

### 각 옵션 의미

| 옵션 | 의미 |
| --- | --- |
| `daily` | 하루 1회 로테이션 |
| `rotate 4` | 날짜 파일 4개까지 보관. 더 오래된 건 삭제한다 |
| `missingok` | 로그 파일 없어도 에러 안 냄 |
| `notifempty` | 그날 로그가 비어있으면 로테이션 안 함 |
| `dateext` | 날짜 파일명 (`app.log-20261223`)형태로 생성 |
| `copytruncate` | 앱이 파일을 열어둔 채 append 하는 구조라 필수. 원본 복사 후 비우는 방식 -> 앱 재시작 불필요함 |
| `reate 0664 test test` | 새 로그 파일을 test 소유로 생성 (소유권 문제 재발 방지와 연결) |

### 검증

```plain
# dry-run (실제 변경 없이 로테이션 여부만 출력 - 에러 없으면 설정 정상
logrotate -d /etc/logrotate.d/python

# 강제 1회 실행 -> 날짜 파일 생성 테스트
logrotate -f /etc/logrotate.d/python
ls -al /var/log/python/

# 파이썬에서 설정한 -> access.log-20261223 app.log-20261223 error.log-20261223 생성 확인
```
