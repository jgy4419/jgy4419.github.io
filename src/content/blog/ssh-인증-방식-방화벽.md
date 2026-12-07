---
title: SSH 인증 방식, 방화벽
description: SSH 인증 방식 -> SSH 접속 과정 -> 방화벽의 개념 -> 방화벽 설정 및 확인 -> 실제 서버 운영 정리
draft: false
pubDate: 2026-12-07
updatedDate: ''
category: 개발
tags: []
heroImage: ''
---

### SSH (Secure Shell)

> 네트워크를 통해 다른 컴퓨터에 안전하게 접속하고 명령어를 실행할 수 있도록 해주는 통신 방식이다.
> 예시로 내 맥북에서 회사 GPU 서버에 접속해서 명령어를 실행하고 싶다면 SSH 를 사용할 수 있다.

```plain
내 노트북 (SSH Client 접속을 시도하는 컴퓨터)
↓↑ SSH / TCP 22번 포트 (암호화된 통신)
회사 Linux GPU 서버 (SSH Server 접속을 받아주는 컴퓨터)
```

아래 명령어로 접속할 수 있다.

> `ssh 사용자명 @서버IP`

- 사용자명은 Linux 서버에 존재하는 사용자 계정. `서버IP` 는 서버의 IP 주소이다.
- SSH 는 기본적으로 TCP 22번 포트를 사용하며, `-p` 명령어로 특정 포트로 접근 가능하다.

`ssh -p 2222 test@192.168.0.100`

### SSH 인증 방식

- SSH 는 단순히 서버에 연결한다고 접속할 수 있는 게 아니다.
- 접속을 시도한 사람이 실제로 접속 권한이 있는 사람인지 확인하는 인증 과정이 필요하다.

1. 비밀번호 인증

> 서버에 존재하는 사용자 계정의 비밀번호를 입력해서 인증하는 방식

**장점**

- 설정이 간단함
- 별도의 키 파일이 필요하지 않음

**단점**

- 비밀번호 유출 위험
- 무작위 비밀번호 대입 공격 (Brute Force) 에 노출될 수 있음

> Brute Force 공격 : 공격자가 여러 비밀번호를 반복적으로 입력해서 계정에 접근하려는 공격 방식.

그래서 실제 운영 서버에서는 비밀번호를 인증을 제한하고 SSH Key 은증을 사용하는 경우가 많다.

2. SSH Key 인증 (공개키 인증)

> SSH Key 인증은 비밀번호 대신 한 쌍의 키 (Key) 를 이용해서 사용자를 인증하는 방식이다.

- Private Key (개인키) : 내 pc 에 보관하며, 절대 다른 사람한테 공유하면 안 된다.
- Public Key (공개키) : 서버에 등록하며, 서버에 전달해도 괜찮다.

두 키는 수학적으로 연결되어 있으며, 공개키로 개인키를 역산하는 것은 현실적으로 매우 어렵도록 설계되어 있다.

3. SSH Key 인증과 비밀번호 인증 비교

| 구분 | 비밀번호 인증 | SSH Key 인증 |
| --- | --- | --- |
| 인증 수단 | 비밀번호 | 개인키 소유 증명 |
| 서버에 저장 | 계정 비밀번호 검증 정보 | 공개키 |
| 보안성 | 비밀번호 강도에 영향 | 일반적으로 더 강력 |
| 설정 난이도 | 쉬움 | 상대적으로 복잡 |
| 운영 서버 | 제한적으로 사용 | 많이 사용 |

- 추가로 개인키 자체에 암호를 설정할 수도 있다.
- 이렇게 하면 개인키 파일이 유출되더라도 Passphrase 없이는 바로 사용하기 어려워진다.

4. OTP (One-Time Password)

> 서버 접속 시 `Authy` 와 같은 인증 앱에서 6자리 숫자를 입력하는 방식.
> `ssh 접속 -> OTP 입력 요청 -> SSH Key 또는 비밀벊 인증 -> 인증성공` 과정을 거친다.

- 이런 식으로 두 가지 이상의 인증 요소를 사용하는 방식을 `MFA(Multi-Factor Authenfication)` 즉, 다중 인증 방식이라고 한다.
- OTP는 `TOTP`(시간 기반 일회용 비밀번호), `HOTP`(횟수 기반 일회용 비밀번호) 종류가 있다.

### 내 pc에서 특정 Linux 서버에 접속하고 싶은 경우

- 접속을 시도하는 pc(Client) : 개인키 보유
- 접속을 받아주는 컴퓨터(Server) : 공개키 보유
- 키가 생성되면 내 PC 에서는 `/Users/{계정 이름}/.ssh` 경로에 `id_ed25519, id_ed25519.pub` 파일이 생긴다. **(여기서 공개키만 Linux 서버로 전달)**
- Linux 서버에는 `authorized_keys` 로 공개키만 등록한다.
- 즉, 내 노트북에 개인키와 공개키가 모두 생성되고, 그중 공개키만 리눅스 서버에 전달.

1. **내 pc 에 SSH Key 생성**

> `ssh-keygen -t ed25519`

- `ssh-keygen` : SSH 키를 생성하는 명령어
- `-t` : 생성할 키의 종류(Type)를 지정하는 옵션
- `ed25519` : SSH 에서 사용하는 공개키 암호 알고리즘 중 하나임.
- 생성하면 아래 두 파일이 만들어 진다.

```plain
~/.ssh/
ㄴ id_ed25519 #개인키
ㄴ id_ed25519.pub #공개키
```

2. **공개키를 서버에 등록**

> 서버의 사용자 계정에는 다음 경로가 있다.
> `~/.ssh/authorized_keys` 이 파일에 내 공개키를 등록한다.

- 이제 서버는 이 공개키를 통해 해당 개인키를 가진 사용자인지 확인할 수 있다.
- 아래 명령어를 내 pc에서 실행을 시킨다.

```plain
ssh-copy-id -i ~/.ssh/id_ed25519.pub test@192.168.0.100 # test는 계정명임
```

- 중요한 점은 `ssh-copy-id` 가 공개키를 서버의 아래 경로에 등록된다. (GPU 서버에서 별도로 SSH Key를 생성할 필요는 없음)

```plain
# 구조에 따라 다를 수 있지만 test라는 폴더 안의 .ssh 폴더 안에 생성된다 생각하면 됨
/home/test/.ssh/authorized_keys
```

3. **내 노트북에서 GPU 서버 접속**

- 이제 서버에 등록된 공개키와 내 노트북의 개인키를 이용해서 인증한다.

```plain
ssh test@192.168.0.100
```

접속 시 아래 과정이 진행된다.

- 내 컴퓨터에서 접속 요청 : SSH 서버에 접속하고 싶다고 요청한다.
- 서버가 인증을 위한 정보를 전달 : 서버는 등록된 공개키를 바탕으로 인증에 필요한 검증을 진행한다.
- 내 컴퓨터가 개인키로 소유 증명 : 개인키를 이용해 서명하고, 서버가 이를 검증할 수 있도록 전달한다.
- 서버가 공개키로 검증 : 등록된 공개키로 서명을 검증한다.
- 인증 성공 : 서버 접속을 허용한다.

중요한 점은 개인키 자체가 서버로 전송되는 게 아니라는 것이다. 이게 SSH Key 인증의 핵심이다.

**SSH 서버의 인증 설정 관리 위치**

> Linux 서버에서 SSH 서버의 설정 파일은 `sudo vi /etc/ssh/sshd_config` 안에 있다.
> 이 파일에서 SSH 접속 정책을 설정함

| 설정 | 의미 |
| --- | --- |
| Port | SSH 접속 포트 |
| PermitRootLogin | root 계정의 SSH 접속 허용 여부 |
| PasswordAuthentication | 비밀번호 인증 허용 여부 |
| PubkeyAuthentication | 공개키 인증 허용 여부 |
| AuthenticationMethods | 요구할 인증 방식 지정 |
| AllowUsers | SSH 접속을 허용할 사용자 지정 |
| MaxAuthTries | 인증 실패 허용 횟수 |

- 예시로 아래처럼 설정이 가능하다.

```plain
Port 22 # 22번 포트로 SSH 접속
PermitRootLogin no # root 계정의 직접 접속 차단
PubkeyAuthentication yes # 공개키 인증 허용
PasswordAuthentication no # 비밀번호 인증 차단
AllowUsers test # test 계정만 허용

# 아래는 OTP인증, Keyboard-interactive 인증 모두 요구하는 구성
KbdInteractiveAuthentication yes
AuthenticationMethods publickey,keyboard-interactive
```

**설정 주의사항**

> SSH 설정 변경 시 기존 접속 세션을 절대 먼저 종료 x
> 잘못 설정하면 서버에 접속하지 못하는 상황이 생길 수도 있다.

- 설정 백업
- 설정 문법 검사 : `sudo sshd -t`
- 별도 터미널에서 새 접속 테스트
- 정상 접속 확인 후 기존 세션 종료

### SSH 접속과 방화벽의 관계

- SHS 는 기본적으로 TCP 22번 포트를 사용한다 했다.
- 그런데 SSH 서버가 실행 중이라고 무조건 외부에서 접속할 수 있는 건 아니다.
- 중간에 방화벽이 통신을 차단할 수 있기 때문

**방화벽(Firewall)이란?**

> 네트워크 통신을 허용하거나 차단하는 보안 시스템이다.

- 허용된 사용자는 통과
- 허용되지 않은 사용자는 차단
- 특정 출입구만 허용
- 특정 시간이나 조건에 따라 제한을 둘 수 있음

ex. 회사에서 아래 서비스들이 실행중이라 가정

| 서비스 | 포트 |
| --- | --- |
| SSH | 22 |
| ComfyUI | 9111 |
| HTTP | 80 |
| HTTPS | 443 |

방화벽에서 SSH 22번 포트만 허용하거 나머지는 차단한다면? -> SSH 접속 : 가능, 나머지 접속 차단.

### **Linux 방화벽 관리**

> Linux 에서는 여러 방화벽 관리 도구를 사용할 수 있다.

| 도구 | 설명 |
| --- | --- |
| `firewalld` | Linux 방화벽 관리 서비스 |
| `firewall-cmd` | firewalld를 제어하는 명령어 |
| `ufw` | Ubuntu 등에서 많이 사용하는 방화벽 관리 도구 |
| `nftables` | 현재 Linux의 패킷 필터링 프레임워크 |

**현재 방화벽 상태 확인**

> `sudo firewall-cmd --state`

- 결과로 `running` 이 나와야됨 (방화벽 서비스가 실행 중이라는 뜻)
- 주의할 점은 `running` 이라고 해서 모든 포트가 차단되어 있다는 의미는 아님. 단순히 `firewalld` 가 실행 중이라는 뜻.

**현재 방화벽 설정 확인**

> `sudo firewalld-cmd --list-all`

- 결과 예시

```plain
public (active)
  target: default
  interfaces: ens33
  services: ssh dhcpv6-client
  ports: 9111/tcp
  protocols:
  forward: yes
  masquerade: no
  rich rules:
```

| 항목 | 의미 |
| --- | --- |
| `public` | 현재 적용 중인 방화벽 Zone |
| `active` | 활성화된 Zone |
| `interfaces` | 이 Zone에 연결된 네트워크 인터페이스 |
| `services` | 허용된 서비스 |
| `ports` | 허용된 포트 |
| `protocols` | 허용된 프로토콜 |
| `forward` | 패킷 전달 관련 설정 |
| `masquerade` | IP 주소 변환(NAT)관련 설정 |
| `rice rules` | 세부 조건을 지정하는 방화벽 규칙 |

**Zone**

> 네트워크 인터페이스에 적용하는 방화벽 정책의 묶음

- public : 신뢰도가 낮은 외부 서비스
- home : 가정용 네트워크
- trusted : 신뢰할 수 있는 네트워크

이렇게 Zone 마다 허용하는 서비스와 포트를 다르게 설정할 수 있다.

**interface (네트워크 인터페이스)**

> 컴퓨터가 네트워크에 연결되는 장치나 논리적인 연결 지점이다.
> 예시르 `ens33, eth0` 같은 이름이 있다.

**Protocol (프로토콜)**

> 컴퓨터끼리 데이터를 주고받기 위한 통신 규칙임

- TCP : 연결을 관리하며 안정적인 데이터 전달을 중시한다. **(SSH는 TCP를 사용한다.)**
- UDP : 연결 과정 없이 데이터를 전달하는 방식으로, 속도와 지연시간이 중요한 경우 사용

**Rich Rules**

> 단순히 포트만 허용하는 게 아니라 특정 IP에서만 접속할 수 있도록 제한하는 방법

```plain
# 특정 출발지 IP에서 TCP 22번 포트로 접근하는 것을 허용하는 규칙
sudo firewall-cmd --permanent \
  --add-rich-rule='rule family="ipv4" source address="192.168.0.10" port port="22" protocol="tcp" accept'
```

**Inbound / Outbound**

- Inbound : 외부에서 서버로 들어오는 통신
- Outbound : 서버에서 외부로 나가는 통신

**특정 포트 허용하기**

```plain
sudo firewall-cmd --add-port-9111/tcp
```

- 이 명령어는 기본적으로 런타임 설정에 적용된다.
- 서버를 재부팅하거나 방화벽을 다시 불러오면 사라질 수 있음.

영구적으로 적용하려면

```plain
sudo firewall-cmd --permanent --add-port-9111/tcp
sudo firewall-cmd --reload # 그리고 설정을 다시 불러와야됨
```

삭제하려면

```plain
sudo firewall-cmd --permanent --remove-port=9111/tcp
sudo firewall-cmd --reload
```

- Runtime : 현재 실행 중인 설정
- Permanent : 설정 파일에 저장하는 설정

운영 환경에서는 영구 설정을 변경할 때 현재 설정과 적용 결과를 반드시 확인하는 습관이 필요하다.

### 실제 SSH 접속이 안 될 때 어떻게 확인?

> SSH 접속이 안 된다고 무조건 방화벽 문제는 아니다. 여러 가지 원인이 있을 수 있음

| 원인 | 설명 |
| --- | --- |
| 네트워크 문제 | 서버까지 통신이 되지 않음 |
| SSH 서비스 중지 | SSH 서버 프로그램이 실행되지 않음 |
| 포트 차단 | 방화벽에서 SSH 포트를 차단 |
| 인증 실패 | 비밀번호 또는 개인키 인증 실패 |
| 계정 문제 | 해당 사용자 계정이 없거나 접속 권한이 없음 |

1. 서버의 IP 확인

```plain
ip addr # 서버의 네트워크 인터페이스와 IP 주소를 확인하는 명령어다.
```

2. SSH 서비스 실행 상태 확인

```plain
sudo systemctl status sshd
```

- `systemctl` 은 Linux 의 서비스를 관리하는 명령어임
- `status` 는 현재 상태를 확인하는 옵션이고, `sshd` 는 SSH 서버 프로그램이다.

3. SSH 포트가 열려 있는지 확인

```plain
sudo ss -lntp | grep ':22'
```

- `-l` : Listening 상태인 소켓
- `-n` : 숫자로 표시
- `-t` : TCP
- `-p` : 프로세스 정보

Listening은 프로그램이 특정 포트에서 접속을 기다리고 있다는 뜻이다.

```plain
LISTEN 0 128 0.0.0.0:22 0.0.0.0:* users:(("sshd",pid=1234)) # 결과 예시
```

- `0.0.0.0:22` 는 모든 IPv4 네트워크 인터페이스에서 22번 포트 접속을 기다리고 있다는 뜻이다.

4. 방화벽 확인

```plain
sudo firewall-cmd --list-all
```

> SSH 서비스 또는 SSH 포트가 허용되어 있는지 확인한다.

5. 클라이언트에서 연결 테스트

> 내  노트북에서 `nc -vz 192.168.0.100 22` 실행.

`nc` 는 netcat 이라는 네트워크 통신 테스트 도구임

- `-v` : 상세 결과 출력
- `-z` : 실제 데이터를 보내지 않고 포트 연결 여부 확인

성공 시 아래처럼 나온다

```plain
Connection to 192.168.0.100 port 22 succeeded!
```

**실제 회사 서버를 운영한다면 아래 주제들이 중요하다**

1. `~/.ssh/config` : 여러 서버를 편리하게 관리하는 방법
2. `sshd_config` : SSH 서버의 인증 및 접속 정책 설정
3. `authorized_keys` : 여러 사용자의 공개키 관리
4. `firewalld Zone` : public, trusted 등 Zone 의 실제 동작
5. `rich rules` : 특정 IP만 SSH 접속 허용하기
6. `fail2ban` : 반복적인 SSH 로그인 실패를 자동으로 차단하는 도구
