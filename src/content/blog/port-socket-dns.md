---
title: Port, Socket, DNS
description: 리눅스 서버를 운영하거나, 외부에서 리눅스 서버에 SSH로 접속하고, api 서버 실행 시 이해해야되는 네트워크 기초 개념 학습
draft: true
pubDate: 2026-12-06
updatedDate: ''
category: 개발
tags:
  - linux
heroImage: ''
---

### Port와 Socket

1. Port란?

> 하나의 컴퓨터에서 실행 중인 여러 네트워크 프로그램을 구분하기 위한 번호

ex. 회사 리눅스 서버의 IP가 아래와 같다 가정

```plain
192.168.0.100
```

이 서버에서는 여러 프로그램이 동시에 실행될 수 있다.

- SSH 서버
- api 서버
- ComfyUI 서버
- Niginx 웹 서버
- db 서버

> 외부에서 서버에 접속 시 어떤 프로그램에 요청을 전달?

포트 설정 예시

| 서비스 | IP | Port |
| --- | --- | --- |
| SSH | 192.168.0.100 | 22 |
| HTTP | 192.168.0.100 | 80 |
| HTTPS | 192.168.0.100 | 443 |
| FastAPI | 192.168.0.100 | 8000 |
| ComfyUI | 192.168.0.100 | 9111 |
| MySQL | 192.168.0.100 | 3306 |

즉, IP 주소가 컴퓨터를 구분한다면 Port 는 해당 컴퓨터 안에서 통신할 프로그램을 구분한다 이해하면 된다.

**Port 번호의 범위**

> Port 는 0\~65535 까지 사용할 수 있다.

| 범위 | 분류 | 설명 |
| --- | --- | --- |
| 0\~1023 | Well-known Port | 대표적인 표준 서비스 |
| 1024\~49151 | Registered Port | 특정 서비스에서 등록해 사용하는 영역 |
| 49152\~65535 | Dynamic / Private Port | 임시 통신 등에 사용하는 영역 |

대표적인 포트번호를 알아두면 좋다.

| Port | 서비스 | 설명 |
| --- | --- | --- |
| 20, 21 | FTP | 파일 전송 |
| 22 | SSH | 원격 서버 접속 |
| 25 | SMTP | 이메일 전송 |
| 53 | DNS | 도메인 이름 조회 |
| 80 | HTTP | 웹 통신 |
| 443 | HTTPS | 암호화된 웹 통신 |
| 3306 | MySQL | 데이터베이스 |
| 5432 | PostgreSQL | 데이터베이스 |

**Socket 이란?**

> Port 가 프로그램을 구분하기 위한 번호라면 Socket 은 실제 네트워크 통신을 위한 연결 지점이라고 이해하면 된다.

- 소켓은 애플리케이션이 네트워크 통신을 수행할 수 있도록 운영체제가 제공하는 통신 인터페이스임.
- 일반적으로 TCP 통신에서 하나의 연결은 아래 정보로 구분 가능

**Linux 에서 Port 와 Socket 확인하기**

1. ss 명령어

> `ss -lntp` 명령

| 옵션 | 의미 |
| --- | --- |
| `-l` | Listening 상태만 표시 |
| `-n` | 포트와 주소를 숫자로 표시 |
| `-t` | TCP |
| `-u` | UDP |
| `-p` | 프로세스 정보 표시 |
| `-a` | 전체 소켓 표시 |

`ss -lntp | grep 9111` 이렇게 입력 시 결과가

```plain
LISTEN 0 128 0.0.0.0:9111 0.0.0.0:* users:(("python",pid=1234,fd=52))
```

라면

- `LISTEN` : 연결 요청을 기다리는 상태
- `0.0.0.0` : 모든 IPv4 네트워크 인터페이스 수신
- `9111` : 사용중인 포트
- `python` : 실행 중인 프로그램
- `pid=1234` : 프로세스 ID
- `fd=52` : 해당 프로세스의 파일 디스크립터

즉, 현재 ComfyUI 를 실행하는 파이썬 프로세서가 9111번 포트에서 연결을 기다리고 있다는 의미이다.

2. 특정 Port 사용 프로세스 확인

```plain
sudo lsof -i :9111
```

> 9111번 포트를 사용하는 프로세스를 확인할 수 있다.

3. 연결 테스트

```plain
nc -zv 192.168.0.100 9111
```

- `-z` : 데이터를 보내지 않고 연결 가능 여부 확인
- `-v` : 상세 결과 표시

> 이 명령어가 성공하려면 네트워크 경로와 방화벽이 허용되어 있어야된다.

### 2. DNS (Domain Name System)

> 사람이 읽기 쉬운 도메인 이름을 IP 주소로 변환해 주는 시스템

**동작 원리**

> 실제 DNS 조회는 여러 단계를 거칠 수 있다.
> 예시로 `www.example.com` 에 접속한다 가정

1. 브라우저에서 도메인 입력 : `www.example.com`
2. 로컬 캐시 확인 : 운영체제나 브러우저 등에 이미 조회한 DNS 정보가 있는지 확인
3. DNS Resolver 에 질의 : 일반적으로 인터넷 서비스 베공자(ISP) 또는 사용자가 설정한 DNS 서버에 요청
4. Root DNS 서버 조회 : `.com` 을 담당하는 DNS 서버 정보를 안내
5. TLD DNS 서버 조회 : `example.com` 을 담당하는 네임서버 정보를 안내
6. Authoritative DNS 서버 조회 : `example.com` 의 실제 DNS 레코드 확인
7. IP 주소 반환 : DNS Resolver 가 결과를 사용자에게 전달

매번 Root DNS 부터 조회하는 건 아니고, 캐시에 정보가 있다면 기존 정보를 사용하고, `Resolver` 가 중간 단계의 결과를 캐싱하기도 한다.

**알아야 되는 용어**

| 용어 | 설명 |
| --- | --- |
| DNS Resolver | DNS 조회를 대신 처리하는 서버 |
| Root DNS | DNS 계층의 최상위 서버 |
| TLD DNS | `.com`, `.net`, `.kr` 등을 관리 |
| Authoritative DNS | 특정 도메인의 공식 DNS 정보를 제공 |
| DNS Cache | 이전 조회 결과를 저장하는 공간 |

**DNS 레코드 종류**

> DNS 는 단순히 도메인을 IP로 변환하는 것 외에도 다양한 정보를 관리한다.

| 레코드 | 역할 | 예시 |
| --- | --- | --- |
| A | 도메인을 IPv4로 연결 | 192.168.0.100 |
| AAAA | 도메인을 IPv6로 연결 | 2001:db8::1 |
| CNAME | 다른 도메인 이름으로 연결 | www → example.com |
| MX | 메일 서버 지정 | mail.example.com |
| NS | 도메인 담당 네임서버 지정 | ns1.example.com |
| TXT | 텍스트 정보 저장 | 도메인 소유권 인증 |
| PTR | IP에서 도메인 이름 조회 | 역방향 조회 |

특히 `A, CNAME, MX, TXT` 정도는 자주 접하게 될것임

**Linux 에서 DNS 확인하기**

1. `nslookup` : 도메인의 IP 주소를 조회할 수 있음
```
nslookup google.com
```
2. `dig` : DNS 조회 결과를 더 상세하게 확인할 수 있음
> 단순히 IP 주소를 알려주는 것뿐 아니라 DNS 응답이 정상인지, 어떤 DNS 가 서버에 질의했는지 등을 확인할 수 있다.
```
dig google.com

# 결과
; <<>> DiG 9.18.24 <<>> google.com
;; global options: +cmd

;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 12345

;; flags: qr rd ra; QUERY: 1, ANSWER: 1,
;; AUTHORITY: 0, ADDITIONAL: 1

;; QUESTION SECTION:
;google.com.          IN    A

;; ANSWER SECTION:
google.com.     300   IN    A    142.250.206.14

;; Query time: 15 msec
;; SERVER: 8.8.8.8#53(8.8.8.8)
;; WHEN: Mon Dec 07 07:00:00 KST 2026
;; MSG SIZE  rcvd: 55
```
- status: NOERROR -> DNS 조회 상태 결과
|상태|의미|해석|
|---|---|---|
|NOERROR|오류 없음|정상적인 DNS 응답|
|NXOMAIN|존재하지 않는 도메인|해당 도메인이 DNS에 존재하지 않음|
|SERVFAIL|서버 처리 실패|DNS 서버가 조회를 정상 처리하지 못함|
|REFUSED|요청 거부|DNS 서버가 해당 요청을 거부|




**특정 레코드만 조회도 할 수 있다.**
```
dig google.com A
dig google.com MX
dig google.com NS
```

3. `ping` : 도메인을 IP로 변경하고 해당 IP에 ICMP 패킷을 보내 연결 여부를 확인할 수 있음.
```
ping google.com
```
- ping 이 실패했다고 해서 DNS 문제라 단정지을 수는 없음. ICMP를 차단한 서버일 수도 있기 때문

4. `DNS 설정 확인` : DNS 조회에 사용할 네임서버 설정을 확인할 수 있다.
```
cat /etc/resolv.conf
```
예를 들어 결과가
```
nameserver 8.8.8.8
nameserver 1.1.1.1
```
- `8,8,8,8` : Google Public DNS
- `1.1.1.1` : Cloudflare DNS
