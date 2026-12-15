---
title: GPU Xid 79 "fallen off the bus" 에러
description: 리눅스 서버 증설 도중에 발생한 에러 해결
draft: false
pubDate: 2026-12-16
updatedDate: ''
category: 개발
tags:
  - linux
heroImage: ''
---

> 최근에 영상 서버를 추가 설치했다. 그런데 영상 생성을 시작하면 GPU 메모리카드가 PCIe 버스에서 떨어지는 증상이 발생함. `nvidia-smi` -> `Unable to determine the device handle for GPU0: Unknown Error / No devices were found` 라고 뜨는 문제

**dmes 로그 (원인 확정)**

- 실행한 명령어들

```plain
# ① GPU 상태 — 떨어졌으면 "Unable to determine the device handle / No devices were found"
nvidia-smi

# ② 커널이 GPU 하드웨어를 아직 보나 (PCI 레벨) — 여기 보이면 물리적으론 안 빠짐
lspci | grep -i nvidia
#   → 02:00.0 ... RTX 5090 ... (보임=물리 정상, 안 보임=카드가 전기적으로 사라짐)

# ③ ★핵심: dmesg 에서 GPU 에러(Xid) 확인 — 원인이 여기 다 찍힘
dmesg | grep -iE "nvrm|xid|fallen|gpu has fallen" | tail -40
#   또는 실시간 감시(부하 주면서): dmesg -w | grep -iE "nvrm|xid|fallen"

# ④ 드라이버 모듈 살아있나 (reload 로 복구 가능한지 판단용)
lsmod | grep nvidia
#   nvidia_drm 사용카운트가 -1 이면 비정상 → 모듈 reload 안 됨 → reboot 필요
```

- 로그

```plain
NVRM: Xid (PCI:0000:02:00): 79, GPU has fallen off the bus.
NVRM: GPU0 ... GSP RPC ... [NV_ERR_GPU_IS_LOST]
NVRM: A GPU crash dump has been created. ... run nvidia-bug-report.sh
NVRM: Xid (PCI:0000:02:00): 154, GPU recovery action changed from 0x0 (None) to 0x2 (OS Reboot)
NVRM: uvm encountered global fatal error 0x60, requiring os reboot to recover.
```

- `Xid 79` : GPU 가 작동 중 PCIe 버스에서 전기적으로 떨어지는 문제 발생 (가장 심각한 하드웨어 레벨)
- `Xid 154` : OS Reboot = 드라이버가 재부팅만이 복구법으로 판단
- 위 에러 발생 시 `reboot` 명령을 해도 재부팅이 안되거나 굉장히 오래 걸리는 문제가 있었음

**원인 분석을 위해 기존 서버들과 비교**

| 서버 | GPU | 드라이버 | 상태 |
| --- | --- | --- | --- |
| 기존 정상 서버 | RTX 5090 | 615.71.09 | 574W 풀로드 정상 |
| ai412 (운영) | RTX 4090 | 520.70.06 | 정상 |
| ai508 (문제) | RTX 5090 | 620.70.10 | x Xid79 에러 |

- 같은 5090이 `615.71.09` 버전에서는 575W 풀로드 정상 -> 단순 전원 /하드웨어 결함이 아닌 것 확인
- 5090 + 620.70.10 버전 조합이 문제. RTX 5090(2025 출시 Blackwell)은 드라이버 성숙도가 낮은 것으로 확인

**기존 알려진 문제**

> RTX 5090(GB202) Xid 79 에러는 NVIDIA 공식 깃헙/포럼에 다수 보고된 알려진 이슈. (겪은 증상과 정확하게 일치)

### 해결 방법

- 전력 제한(`nvidia-smi -pl N` ) 이 유효하다. 웹 리포트 "100% 효과, 대신 속도 10\~15% 손해가 있음"
- ai508(문제되는 서버) 실측 : `575W/500W` -> 생성 3회 중 Xid 79 재발. `450W` -> 안정 동작 확인

### 전력 제한 450W 영구적 등록

> `nvidia-smi -pl 450` 으로 설정 시 서버 reboot 하면 설정이 초기화 되는 문제가 있었다. (`-pl` 은 드라이버가 올라올 때마다 default 로 돌아가는 런타임 설정)

**systemd 에 등록**

- 부팅 자동 실행 수단은 여러 개 (cron @reboot, /etc/rc.local 등)지만. cron @reboot 는 NVIDIA 드라이버가 완전히 올라오기 전에 실행돼 조용히 실패하는 경우가 있다.
- systemd 는 `After=` 로 실행 순서를 잡을 수 있고, `systemctl status` 로 적용 / 실패 여부를 바로 확인할 수 있어서 신뢰성, 추적성이 낮다.

**등록 방법**

1. `nvidia-smi` 경로 확인 (ExecStart 경로와 일치해야 됨)

```plain
which nvidia-smi # -> /use/bin/nvidia-smi
```

2. 서비스 파일 생성 `/etc/systemd/system/nvidia-power-limit.service` 

```plain
[Unit]
Description=Set NVIDIA GPU power limit to 450W
After=multi-user.target
Wants=multi-user.target

[Service]
Type=oneshot
ExecStartPre=/usr/bin/nvidia-smi -pm 1
ExecStart=/usr/bin/nvidia-smi -pl 450
RemainAfterExit=true

[Install]
WantedBy=multi-user.target
```

- `ExecStartPre` 의 `-pm 1` 은 persistence mode 활성화 (설정 유지 안정성)
- `Type=oneshot` + `RemainAfterExit=true` : 한 번 실행하고 끝나는 설정이라 "실행 후에도 active 상태로 유지"로 표시

3. 활성화 + 즉시 실행

```plain
sudo systemctl demon-reload
sudo systemd enable --now nviia-power-limit.service
```

**확인 방법**

1. 서비스 상태 - `active (exited)` + 두 프로세스 `status=0/SUCCESS` 이면 정상

```plain
systemctl status nvidia-power-limit.service --no-pager -l
# 성공 로그 확인
Active: active (exited)
nvidia-smi[...]: Power limit for GPU 00000000:02:00.0 was set to 450.00 W from 575.00 W.
nvidia-smi[...]: All done.
```

2. 현재 전력 상한 값 확인 - `450.00W` 이면 적용된 것.

```plain
nvidia-smi -q -d POWER | grep -i "Current Power Limit"
```

3. 재부팅 후 검증(핵심) - 재부팅 뒤 다시 2번 명령 실행 시 `450.00W` 면 적용 완료

```plain
sudo reboot
# 부팅 후
nvidia-smi -q -d POWER | grep -i "Current Power Limit"
systemctl status nvidia-power-limit.service   # 부팅 시각에 active (exited) 인지
```

> 전력 제한은 임시 완화책일뿐 완전히 고쳐진 것은 아니다. 대체할 서버가 있다면 교체 후 수리 맡겨야됨
