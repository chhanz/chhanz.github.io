---
layout: post
title: "[Linux] probeling - 소형 Linux 장비를 위한 상태 모니터링 도구"
description: "uptime 모니터링 도구"
author: chhanz
date: 2026-12-06
tags: [linux, container, github]
categories: [linux]
---

## probeling - 소형 Linux 장비를 위한 상태 모니터링 도구

![probeling](/assets/images/post/2026-12-06-probeling/0.svg)

[이전 포스팅](/linux/2026/11/12/openstick-uz801-debian/)에서 Debian을 설치한 UZ801 동글에 AdGuard Home을 올려서 사용하고 있습니다.   
이 장비가 살아 있는지, DNS가 정상적으로 응답하는지 모니터링을 하고 싶었는데, 메모리가 317MB이고 저장소가 eMMC인 장비에 올리기에는 기존 모니터링 도구들은 무겁거나 디스크 쓰기가 많았습니다.   
또한 바이너리 하나로 서버와 에이전트를 통합 관리할 수 있고, 머신 등록 절차가 편리했으면 좋겠다는 생각이 들어 직접 제작을 하게 되었습니다.

이렇게 만든 상태 모니터링 도구를 `probeling` 이라는 이름으로 GitHub에 공개하였습니다.   
이번 포스팅에서는 probeling 소개와 함께 서버 구성, 머신 추가, 텔레그램 알림 연동 방법에 대해 기록하도록 하겠습니다.

### probeling 이란?

probeling은 라즈베리파이 같은 SBC나 IoT 기기처럼 리소스가 작은 Linux 장비를 위한 상태 모니터링 도구입니다. Go로 작성된 단일 바이너리이며, 같은 바이너리가 서버로도, 에이전트로도 동작합니다.

- 서버: 대시보드를 보여주고, 에이전트의 보고를 받고, 알림을 전송합니다.
- 에이전트: 자신의 상태와 검사 결과를 서버로 보고(push)합니다. 포트를 열지 않고 디스크에 아무것도 쓰지 않습니다.

에이전트가 서버로 보고하는 push 방식으로 동작하기 때문에 NAT 뒤에 있는 장비도 그대로 연결할 수 있고, 플래시 저장소의 수명에도 영향을 주지 않습니다.

주요 기능은 아래와 같습니다.

- 검사(Checks): HTTP, TCP 포트, DNS, systemd unit
- 머신(Machines): 메모리, 디스크, Load, 온도, Uptime
- Push 모니터: 백업과 같은 스크립트가 성공했을 때 URL을 호출하고, 일정 시간 호출이 없으면 down 으로 판단
- 알림: Telegram, Webhook(JSON)
- 대시보드: JavaScript 없이 동작, Light/Dark 테마, 리버스 프록시의 서브 패스 지원
- 빌드: `linux/amd64`, `linux/arm64`, 컨테이너 이미지(`ghcr.io/chhanz/probeling`)

![probeling 대시보드](/assets/images/post/2026-12-06-probeling/1.png)

위와 같이 머신별 상태와 검사 결과, 최근 장애 이력을 한 화면에서 확인 할 수 있습니다.

### 테스트 환경

- 서버: Podman 컨테이너, nginx 리버스 프록시(HTTPS)
- 에이전트: UZ801 (Debian 13, Kernel 6.6.0-msm8916, aarch64, RAM 317MB)
- probeling: v0.1.2

### 서버 구성

저의 경우 서버는 컨테이너로 구성하였고, 이미 사용 중인 nginx 뒤에 `/monitor/` 서브 패스로 연결하였습니다.

먼저 데이터 디렉토리를 만들고 `server.yml` 을 작성합니다. 컨테이너는 root가 아닌 65534 사용자로 실행되므로 디렉토리 소유자를 맞춰 주어야 합니다.

```
$ sudo mkdir -p /srv/probeling && sudo chown 65534:65534 /srv/probeling
$ cat /srv/probeling/server.yml
https_proxy: true
```

`https_proxy: true` 는 TLS를 앞단 프록시가 처리한다는 의미입니다. 관리자 비밀번호는 HTTPS 환경에서만 설정이 가능하므로 프록시 뒤에 구성할 경우 필요한 설정입니다.

아래와 같이 컨테이너를 실행합니다. SELinux가 활성화된 Podman 환경에서는 볼륨에 `:Z` 옵션이 필요합니다.

```
$ sudo podman run -d --name probeling --restart unless-stopped \
    -p 8081:8081 -e TZ=Asia/Seoul \
    -v /srv/probeling:/data:Z ghcr.io/chhanz/probeling:latest
$ sudo podman logs probeling
[2026-12-07 01:16:59 KST] config: /data/server.yml
[2026-12-07 01:16:59 KST] no alert channel is set: problems show on the dashboard only
[2026-12-07 01:16:59 KST] dashboard and API listening on :8081
```

위와 같이 데이터 디렉토리의 `server.yml` 을 읽고 8081 포트로 기동된 것을 확인 할 수 있습니다.

다음 nginx의 HTTPS server 블록에 아래와 같이 location을 추가합니다. 전체 예제는 저장소의 `examples/nginx-probeling.conf` 에 있습니다.

```
location /monitor/ {
    proxy_pass http://127.0.0.1:8081/;
    proxy_http_version 1.1;
    proxy_set_header Host $http_host;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Prefix /monitor;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
}
```

이어서 관리자 비밀번호를 설정하고 컨테이너를 재시작합니다. 비밀번호를 설정하면 대시보드에 로그인 페이지가 생기고, 웹에서 머신을 추가할 수 있게 됩니다.

```
$ sudo podman exec -ti probeling /probeling passwd
$ sudo podman restart probeling
```

### 머신 추가

아래와 같이 서버에서 `enroll` 명령으로 에이전트 연결 명령을 생성합니다. 로그인 후 대시보드 하단의 "Add a machine" 에서도 동일한 명령을 만들 수 있습니다.

```
$ sudo podman exec probeling /probeling enroll test -url https://example.com/monitor
Run this on test:

  PROBELING_TOKEN=<토큰> probeling agent -server https://example.com/monitor -name test

Or with Docker:

  docker run -d --name probeling-agent --restart unless-stopped --network host -e PROBELING_TOKEN=<토큰> ghcr.io/chhanz/probeling agent -server https://example.com/monitor -name test

Or install it there as a systemd service in one step:

  curl -fsSL https://raw.githubusercontent.com/chhanz/probeling/main/install.sh | sudo PROBELING_TOKEN=<토큰> sh -s -- agent --systemd --server https://example.com/monitor --name test
```

위와 같이 직접 실행, Docker, systemd 서비스 설치의 3가지 방법이 출력됩니다. 토큰은 머신 이름과 서버의 secret 으로 만들어지기 때문에, 같은 이름으로 다시 요청하면 같은 토큰이 출력됩니다.

출력된 명령 중 하나를 대상 장비에서 실행하면 수 초 내로 대시보드에 머신이 나타납니다.

UZ801에서 에이전트의 메모리 사용량을 확인해 보았습니다.

```
chhanz@uz801:~$ grep VmRSS /proc/$(pgrep -x probeling)/status
VmRSS:     13696 kB
```

위와 같이 약 13MB 정도의 메모리를 사용하는 것을 확인 할 수 있습니다.

### 검사 추가

검사는 서버의 `server.yml` 에 작성합니다. `checks` 는 서버가 직접 실행하는 검사이고, `agents` 아래에 머신 이름으로 작성한 검사는 해당 에이전트가 자신의 위치에서 실행합니다.

```
$ cat /srv/probeling/server.yml
https_proxy: true

checks:
  - {name: website, type: http, url: "https://example.com/", expect_status: [301]}

agents:
  test:
    checks:
      - {name: agh-dns, type: dns, server: "127.0.0.1:53", query: uz801, expect: "127.0.1.1"}
      - {name: router, type: tcp, host: "192.168.10.1:80"}
```

저의 경우 서버에서는 웹 사이트를, UZ801 에이전트에서는 AdGuard Home의 DNS 응답과 공유기 포트를 검사하도록 구성하였습니다. 에이전트가 검사를 실행하기 때문에 서버에서 접근할 수 없는 내부망의 대상도 검사가 가능합니다.

아래와 같이 설정 파일을 검증한 뒤 재시작합니다.

```
$ sudo podman exec probeling /probeling check -config /data/server.yml
ok: 3 checks, 1 agents with checks, 0 push monitors
$ sudo podman restart probeling
```

에이전트 쪽은 변경할 것이 없습니다. 에이전트는 다음 보고 시점에 서버로부터 검사 목록을 받아 실행합니다.

### 텔레그램 알림 연동

텔레그램에서 @BotFather 에게 `/newbot` 을 전송하여 봇을 생성하고 토큰을 발급 받습니다. chat ID는 @userinfobot 에게 메시지를 보내 확인하였습니다.   
봇은 먼저 대화를 시작한 사용자에게만 메시지를 보낼 수 있으므로, 생성한 봇과의 대화에서 `/start` 를 한 번 전송해 두어야 합니다.

발급 받은 값은 데이터 디렉토리의 `.secret` 파일에 아래와 같이 추가합니다.

```
$ sudo vi /srv/probeling/.secret
telegram_token=<봇 토큰>
telegram_chat_id=<chat ID>
```

컨테이너를 재시작하고 로그를 확인합니다.

```
$ sudo podman restart probeling
$ sudo podman logs --tail 3 probeling
[2026-12-07 01:17:12 KST] config: /data/server.yml
[2026-12-07 01:17:12 KST] alerts go to: telegram
[2026-12-07 01:17:12 KST] dashboard and API listening on :8081
```

위와 같이 `alerts go to: telegram` 이 출력되면 알림 설정이 적용된 것을 확인 할 수 있습니다.

테스트를 위해 UZ801의 에이전트를 일부러 중지해 보았습니다.

![텔레그램 알림](/assets/images/post/2026-12-06-probeling/2.png)

위와 같이 에이전트의 보고가 끊긴 뒤 텔레그램으로 DOWN 알림이 전송된 것을 확인 할 수 있습니다. 에이전트는 30초 주기로 보고하고, 3회 연속 보고가 없으면 down 으로 판단합니다.

### 업데이트

systemd 서비스로 설치한 장비는 서버, 에이전트 구분 없이 아래 명령으로 업데이트합니다. 설정과 토큰은 그대로 유지됩니다.

```
$ curl -fsSL https://raw.githubusercontent.com/chhanz/probeling/main/install.sh | sudo sh -s -- upgrade
```

컨테이너의 경우 새 이미지를 받아 다시 실행하면 됩니다.

### 정리

위와 같은 방법으로 작은 장비에서도 부담 없이 uptime 모니터링을 구성하는 것이 가능합니다.

- 서버는 컨테이너 또는 systemd 서비스로 구성
- `enroll` 로 만든 명령 한 줄로 머신 추가
- 검사는 서버의 `server.yml` 에서 관리
- 알림은 `.secret` 에 텔레그램 토큰과 chat ID 추가

아직 초기 버전(v0.1.x)이라 변경되는 부분이 있을 수 있습니다. 사용해 보시고 의견이나 개선점이 있다면 GitHub Issue로 남겨주시면 감사하겠습니다.

### 참고

- probeling GitHub: [https://github.com/chhanz/probeling](https://github.com/chhanz/probeling)
- probeling 설정 예제: [https://github.com/chhanz/probeling/tree/main/examples](https://github.com/chhanz/probeling/tree/main/examples)
- Telegram Bot API: [https://core.telegram.org/bots/api](https://core.telegram.org/bots/api)
