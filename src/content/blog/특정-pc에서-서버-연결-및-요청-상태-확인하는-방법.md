---
title: 특정 PC에서 서버 연결 및 요청 상태 확인하는 방법
description: 특정 서버 접속 및 네트워크 통신 가능 여부 테스트
draft: false
pubDate: 2026-12-30
updatedDate: ''
category: 개발
tags:
  - linux
heroImage: ''
---

### 패킷이 어디까지 갔는지 구간별로 확인

> [웹서버] curl --(네트워크/방화벽)--> [GPU 서버] NIC --> 방화벽 --> 앱(4001)

- NIC -> 방화벽 부분에서 `tcpdump` 로 확인

### `tcpdump -ni any` 

> 서버 방화벽(iptables)이 패킷을 처리하기 전, 네트워크 카드에 도착한 시점의 패킷을 본다.
> 그래서 "서버까지 도착했는가"는 `tcpdump` 로 "앱까지 전달됐는가"는 `tcptump와 curl` 결과를 함께 보고 판단한다.

### 결과 해석 표

**tcpdump에 보이는 것**

| tcpdump 출력 | 의미 | 의심할 곳 |
| --- | --- | --- |
| 아무것도 안 찍힘 | 패킷이 서버에 오지도 않음 | 중간 방화벽, 보안그룹(클라우드), 라우팅, IP 오타 |
| `Flags [S]` 만 반복 | 도착은 했지만 응답이 없음 | 서버 방화벽이 DROP하는 경우가 대부분 |
| `[S]` 후 `[R.]` | 서버가 연결을 거부함 | 포트에 리스닝 중인 앱이 없음 (또는 방화벽 REJECT) |
| `[S] -> [S.] -> [.]` | 3-way handshake 성공 | 네트워크는 정상, 이후는 앱 문제 |

**플래그 뜻**

- `S`=SYN(연결 요청)
- `S.`=SYN-ACK(수락)
- `R`=RST (거절)
- `.`=ACK
- `P`=데이터 전송
- `F`=종료

**curl 에러**

| curl 출력 | 의미 |
| --- | --- |
| `Connection timed out` | 응답이 아예 없음 -> 중간이나 서버 방화벽에서 DROP |
| `Connection refused` | 서버까지는 갔지만 거절당함 -> 리스닝 중인 앱이 없거나 방화벽 Reject |
| `No route to host` | 라우팅 문제 또는 방화벽의 ICMP reject |
| `Connected to ...` 후 에러 | 네트워크는 정상 -> HTTP, 앱 레벨 문제 (404, 500 등) |
| `Could not resolve host` | DNS 문제 (IP 대신 도메인을 썼을 때) |

### 단계별로 확인하는 여러 방법

1. 기본 연결 (L3: IP)

```plain
ping <대상IP> # ICMP 응답 확인 (ICMP만 막힌 서버도 많아서 실패해도 단정 금지)
traceroute -T -p 4001 <IP> # TCP로 경로 추적, 어느 홈에서 끊기는지 확인
mtr -T -P 4001 <IP> # traceroute + 지속 측정 (손실률 확인)
ip route get <대상IP> # 내 서버가 어느 인터페이스, 게이트웨이로 보내는지
```

2. 포트 연결만 빠르게 (L4: TCP)

> curl 없이 포트가 열렸는지만 볼 때 쓴다.

```plain
nc -zv <IP> 4001 # succeeded / refused / timeout
nc -zv -w 3 <IP> 4000-4010 # 포트 범위 스캔
nmap -p 4001 <IP> # open / closed / filtered(=DROP) 구분이 명확함
```

- `nmap` 의 filtered는 방화벽 DROP, closed는 앱이 없는 경우라서 원인을 가장 직관적으로 구분해준다.

3. 서버 쪽에서 앱 리스닝 확인

```plain
ss -lntp | grep 포트번호
```

- 여기서 바인딩 주소가 중요하다

| 출력 | 의미 |
| --- | --- |
| `0.0.0.0:4001` 또는 `*:4001` | 모든 인터페이스에서 받음 → 외부 접속 가능 |
| `127.0.0.1:4001` | **로컬에서만 받음** → 외부에서는 refused |
| 아무것도 없음 | 앱이 안 떠 있음 |

4. 서버 방화벽 확인

~~~plain
sudo ufw status verbose # Ubuntu
sudo firewall-cmd --list-all # CentOS/Rocky
sudo iptables -l -n -v --line-numbers # 공통, pkts 카운트가 올라가는 DROP 규칙을 찾기
sudo nft list ruleset # 최신 배포판

# 포트 열기
sudo ufw allow from <웹서버IP> to any port 4001 proto tcp
sudo firewall-cmd --add-port=4001/tcp --permanent && firewall-cmd --reload
~~~

### tcpdump 추가 내용

```plain
tcpdump -ni any tcp port 4001 and host <웹서버IP> # 특정 출발지만
tcpdump -ni eth0 'tcp port 4001 and tcp[tcpflags] & tcp-syn != 0' # SYN만
tcpdump -ni any tcp port 4001 -w cap.pcap # 파일로 저장 -> Wireshark로 분석
tcpdump -ni any tcp port 4001 -c 20 # 20개만 잡고 종료
```

- `-n` : IP와 포트를 이름으로 바꾸지 않음 (빠르고 명확)
- `-i any` : 모든 인터페이스. 인터페이스 이름은 `ip a` 로 확인
- 양쪽에서 동시에 tcpdump 를 걸면 더 확실하다. 웹 서버에서는 SYN이 나갔는데 GPU 서버에 없다면, 그 사이 구간이 범인이다.

### 점검 순서

```plain
[요청 받을 서버] ss -lntp | grep 포트번호 # 앱 자체가 0.0.0.0으로 떠 있는지? (모두 허용으로)
[요청 받을 서버] curl localhost:포트번호 # 앱 자체는 정상인지?
[요청할 서버] nc -zv <IP> 포트번호 # 포트까지 닿나
[요청 받을 서버] tcptump + [요청할 서버] curl # 패킷이 도착하고, 응답하는지?
```

**결과**

- 도착 x : 보안그룹 / 중간 방화벽 / 라우팅
- 도착 o, 응답 x : 서버 방화벽 (ufw / firewalld / iptables)
- RST 응답 : 앱 바인딩 / 포트 확인
- 연결 o : 앱 로그 확인
