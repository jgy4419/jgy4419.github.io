---
title: curl 명령 정리
description: curl 내용, 사용 방법 정리
draft: false
pubDate: 2026-12-11
updatedDate: ''
category: 개발
tags:
  - linux
heroImage: ''
---

> 리눅스에 파이썬 환경 세팅 이후 http 요청 테스트 할 때 curl 명령을 사용하는 것을 확인해서 공부. 사용 방법이나 그 외로도 활용할 수 있는 방법 있는지 확인해보려고 함

> curl 은 서버에서 다른 서버로 HTTP 요청을 보내거나, 현재 서버에서 실행 중인 API 에 테스트 요청을 보내는 데 사용할 수 있다.

- 단순히 파일을 다운로드 하는 명령어로만 생각 x
- URL을 대상으로 다양한 네트워크 요청을 수행하는 명령줄 도구이다.

### 가장 기본적인 사용 방법

> `curl https://example.com` 

- 이 명령은 해당 주소로 HTTP 요청을 보내고 응답 내용을 출력한다.
- 예시로 서버에서 아래 명령을 실행했다고 가정

```plain
curl http://localhost:9111
```

- 현재 서버의 9111 포트에 HTTP 요청을 보내는 것.
- 즉, GPU 서버에서 실행했다면 GPU 서버 자신의 9111 포트에 요청하는 것이다.

**자주 사용하는 옵션**

| 옵션 | 의미 |
| --- | --- |
| `-X` | HTTP 메서드 지정 |
| `-H` | HTTP 헤더 지정 |
| `-d` | 요청 데이터(body) 전달 |
| `-i` | 응답 헤더 + 본문 출력 |
| `-I` | 응답 헤더만 출력 |
| `-v` | 요청 및 응답 상세 정보 출력 |
| `-s` | 진행 상황 등 불필요한 출력 생략 |
| `-o` | 응답을 파일로 저장 |
| `-O` | URL의 파일명을 사용해 저장 |
| `-L` | 리다이렉션 따라가기 |

**많이 사용하는 조합**

```plain
# 응답 헤더와 본문 확인
curl -i http://localhost:8000

# 상세한 통신 과정 확인
curl -v http://localhost:8000

# 응답 헤더만 확인
curl -I http://localhost:8000

# 응답 내용을 파일로 저장
curl -o result.json http://localhost:8000/result
```

### GET 요청

> 데이터 조회할 때 사용하는 메서드

```plain
curl http://localhost:8000/users
```

- FastAPI 에 아래 API 가 있다고 가정

```plain
@app.post("/users")
def get_users():
  return {
    "users": ["mango", "apple"]
  }
```

- `curl` 을 실행하면 다음과 같은 응답을 받을 수 있다.

```plain
{
  "users": ["mango", "apple"]
}
```

### POST 요청과 Python 소스코드

> 아래 예시처럼 `|` 기호 뒤에 Python 소스 코드처럼 보이는 내용을 본 적이 있을 수도 있다.

```plain
# | 예시
curl -s "http://127.0.0.1:9111/object_info" | python3 -c "import sys,json; ,,,

# / 예시
curl -X POST http://localhost:8000/generate \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "A cat running",
    "width": 1024,
    "height": 1024
  }'
```

- `\` : 리눅스 셀에서 명령어를 다음 줄로 이어서 작성
- `|` : 앞 명령어의 출력을 뒤 명령어의 입력으로 전달

**위 명령 간단 해석**

- `X POST` : POST 요청을 보낸다.
- `-H` : JSON 형식으로 데이터를 전달한다고 명시함
- `-d` : 실제 전달할 JSON 데이터를 작성
- `/generate` : 요청을 받을 API 주소

> 위 `/` 예시 코드는 python 으로 작성된 서버 API 에 전달할 JSON 데이터를 작성한다는 것.

위 방법으로 프론트엔드 없이 API가 정상적으로 동작하는지 확인할 수 있다. 아래 세 가지를 구분해서 테스트가 가능하다.

| 테스트 | 명령어 예시 | 확인 목적 |
| --- | --- | --- |
| 서버 실행 여부 | `curl -I localhost:8000` | HTTP 응답 여부 |
| API 호출 여부 | `curl -X POST ...` | API 로직 정상 동작 |
| 다른 서버 접근 여부 | `curl http://192.168.0.10.:8000` | 네트워크를 통한 접근 여부 |

> `curl` 이 실패했다고 서버가 꺼진 건 아님. 포트, 방화벽, 주소, API 경로, 인증 등의 문제도 확인해야된다.

**`|` 파이프 기호와 Python 실행**

> 리눅스에서 `|` 는 파이프(Pipe) 라고 부르며, 앞 명령어의 표준 출력(stdout)을 뒤 명령어의 표준 입력(stdIn)으로 전달하는 역할을 한다.

```plain
curl https://example.com/script.py | python
```

1. `curl` 이 URL 요청을 보냄
2. 서버가 Python 소스 코드를 응답으로 반환함
3. `|` 가 응답 내용을 Python 명령어의 입력으로 전달함
4. Python 인터프리터가 전달받은 코드를 실행함

- 이런 방식은 설치 스크립트를 실행할 때 사용되기도 한다. 다만 보안상 주의해야됨.

```plain
curl `https://unknown-site.com/install.py | python
```

- 이런 명령어는 다운로드한 코드를 확인하지 않고 바로 실행하는 것이기 때문에 위험할 수 있다.
- 가능하면 아래처럼 먼저 다운로드 해서 내용을 확인하는 습관 들이기

```plain
curl -o install.py https://example.com/install.py

# 소스 코드 확인
cat install.py

# 확인 후 실행
python install.py
```

- 파이프는 Python 뿐 아니라 명령어를 연결할 때도 사용한다.

```plain
# 프로세스 목록에서 python 검색
ps aux | grep python

# 로그에서 ERROR 가 포함된 줄만 추출
journalctl -u comfyui.service | grep ERROR

# 파일 목록 중 python이 포함한 항목 검색
ls -al | grep python
```
