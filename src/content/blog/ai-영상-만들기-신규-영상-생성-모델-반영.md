---
title: AI 영상 만들기 신규 영상 생성 모델 반영
description: REF2V(레퍼런스), First-Last 프레임 기반으로 영상을 생성하는 기능을 GPU 서버에 반영 후 생성까지
draft: false
pubDate: 2026-12-10
updatedDate: ''
category: 개발
tags:
  - comfyui
  - linux
  - python
heroImage: ''
---

### 커스텀 노드, 모델 확인

- 노드 : `object_info` 로 확인 (ComfyUI를 띄운 서버의 `/object_info` 경로로 들어가면 설치된 모델들이 나온다.
- ComfyUI의 `...-api.json` 워크플로우 파일의 class_type 이 필요한 노드나 모델 명칭인데 있는지 찾아보는 것.

```plain
curl -s "http://127.0.0.1:9111/object_info" | python3 -c "import sys,json; d=json.load(sys.stdin); [print(('OK ' if n in d else 'MISSING ')+n) for n in ['MiniMaxH3ReferenceToVideo','MiniMaxH3ImageToVideo','ImageRemoveAlpha+','ImageResize+','GetImageSize','ComfyMathExpression']]"
```

- `curl(Client URL)` : 터미널에서 URL로 데이터를 보내거나 받아오는 명령줄 도구. 브라우저 없이 HTTP, HTTPS, FTP 같은 요청을 날릴 때 쓴다.
    - `curl -s (--silent)` : 진행률 막대나 에러 메시지를 숨기고 응답 본문만 출력하는 옵션. (그냥 쓰면 진행률 표가 같이 섞이거나 화면이 지저분해진다. `-s` 를 붙이면 본문만 깔끔하게 넘어간다.)
    - `curls -S (--show-error)` : `-s` 와함께 쓸 때 에러만 표시
    - `curl -f (--fail)` : HTTP 4xx/5xx 에서 비정상 종료.
    - `curl -L (--location)` : 3xx 리다이렉트 따라감.
- `python -c` : `.py` 를 만들지 않고 문자열로 넘긴 python 소스를 바로 실행시키는 명령어.
    - `ex. python3 -c "import os; print(os.getcwd())"` 여러 문잘 실행 (세미콜론 또는 줄바꿈)
    - 인자 넘기기 (`sys.argv`) : `-c` 뒤에 값을 더 붙이면 코드 안에서 `sys.argv` 로 받을 수 있다. 이때 `sys.argv[0]` 은 파일 경로가 아닌 `"-c"` 이다.
        - `ex, python3 -c "import sys; print(sys.argv)" foo bar` 

### conda env 신규 생성

> 개발 서버에 `python api` 서버가 있지 않아서 세팅이 필요했다. (파일 세팅, 환경 설정, systemd 설정, 서버 포트 방화벽 허용)

1. `source /data/mango/anaconda3/etc/profile.d/conda.sh` 로 conda 활성화.
2. `conda create -y -n implement_lora python=3.12` - env 생성. (프로젝트 마다 python 실행 환경 분리)
3. 패키지 설정

```plain
PIP=/data/mango/anaconda3/envs/implement_lora/bin/pip
PIP=/data/mango/anaconda3/envs/implement_lora/bin/pip
$PIP install fastapi uvicorn python-dotenv httpx openai pydantic numpy \
             opencv-python-headless mediapipe pillow ultralytics
```

> `requirements.txt` 그대로 `pip install -r` 하면 `opencv-python` (GUI판) 이 설치돼서 `import cv2` 에서 터질 수도 있음. `(그럼 원래 그냥 pip install -r 해도 됐던 것?)`

4. 검증 (cd 후 실행. `main.py` 즉, root 경로에서 확인해야됨)

```plain
PY=/세팅한 python env 경로/
$PY --version # 3.12.16
$PY -c "import fastapi, httpx, cv2, numpy, openai, mediapipe, ultralytics; print('deps OK')"
cd /파이썬 소스코드 경로 && $PY -c "from main import app; print('app import OK')"
```

### 소스 반영 (scp 또는 ftp 프로그램에서 프로젝트 파일 전송)

- 작업된 `comfyui.service` 소스. `main.py, comfyuiservice.py, videoservice.py` (프론트에서 요청 시 설정한 워크플로우를 토대로 요청하는 comfyui python 서버 파일)
- `/comfyui_api/workflows-api/video` 경로에 연구한 영상 만들기 워크플로우 파일 추가

### `systemd` 등록 + 권한

1. 소유권 : root로 복사한 파일을 mango로 (안 하면 기동 시 PermissionError 발생함) - `에러관련 내용 권한 내용 확인해보기`

```plain
sudo chown -R mango:mango /프로젝트경로
# 로그 디렉토리 권한 (없으면 stdout fallback 경고)
sudo mkdir -p /var/log/python && sudo chown mango:mango /var/log/python
```

2. systemd 추가 작업

```plain
sudo tee /etc/systemd/system/implement-lora.service > /dev/null << 'EOF'
[Unit]
Description=AI Proxy Server (Implement_lora)
After=network.target

[Service]
WorkingDirectory=/프로젝트경로
User=mango
Group=mango
Environment=PATH=/data/mango/anaconda3/envs/implement_lora/bin:/usr/local/bin:/usebin:/bin
ExexStart=/data/mango/anaconda3/envs/implement_lora/bin/python main.py --port 4001
Restart-on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now implement-lora
sudo systemctl status implement-lora --no-pager
journalctl -u implement-lora -n 60 --no-pager
```

- `User=mango` 인데 파일이 root 소유이면 `PermissionError: 'temp'` (mkdir 실패)로 기동 실패. `chown -R mango` 하며 해결된다. (다음 자동 재시작에 적용)
- `/var/log/python` 에 권한이 없으면 "Log directory unavailable -> stdout" 경로 발생.

### 세팅된 서버 재시작

1. comfyui_api 재시작 (소스 변경으로 인해)

```plain
sudo systemctl restart comfyui_api
journalctl -u comfyui_api -n 40 --no-pager # import 에러 없는지 확인
```

### 방화벽 (외부 접속)

> Reverse Proxy 세팅 전 프론트에서 리눅스 서버의 ip 주소 + 포트번호로 직접 요청.
> 그런데 개발 서버에 4001 포트 개방이 안 되어져 있어서 실패했었음

```plain
sudo firewall-cmd --permanent --add-port=4001/tcp
sudo firewall-cmd --reload
sudo firewall-cmd --list-ports | grep 4001
```

**라우트 검증**

```plain
curl -s http://localhost:4001/openapi.json | python3 -c "import sys,json; d=json.load(sys.stdin); [print(('OK ' if p in d['paths'] else 'MISSING ')+p) for p in ['/api/comfy/minimax-director','/api/comfy/minimax-ref2v','/api/comfy/minimax-first-last','/api/generate-prompt-minimax']]"
curl -s http://localhost:8000/openapi.json | python3 -c "import sys,json; d=json.load(sys.stdin); [print(('OK ' if p in d['paths'] else 'MISSING ')+p) for p in ['/minimax-director/','/minimax-ref2v/','/minimax-first-last/']]"
```

**리눅스 개발 서버 안에서 생성 검증**

```plain
# REF2V 텍스트(이미지 0장)
curl -s -X POST http://localhost:4001/api/comfy/minimax-ref2v -H "Content-Type: application/json" \
  -d '{"prompt":"A cat walking in a sunny garden","images":[],"width":1024,"height":576,"duration":5}' | head -c 60
# → {"video":"data:video/mp4;base64,AAAA...ftypisom...  ✅ 성공
```

### 추가 개념

**Conda 환경**

> 왜 프로젝트마다 파이썬 실행 환경을 분리하는가?

**curl**

>

**Linux 소유권과 권한**

> root 작업했는데 다른 계정으로 소유권 변경 해야되는지
