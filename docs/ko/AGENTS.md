# 휴대폰에서 첫 답장 받기

나가기 전에 휴대폰에서 보낸 메시지가 원하는 프로젝트에 도착하는지 확인해 보세요. 컴퓨터 한 대면 됩니다. 역할이나 워크플로를 설정할 필요가 없습니다.

[SailorBridge](README.md) · [휴대폰에 설치](install-the-app.md) · [문제가 생기면](troubleshooting.md)

[English](../../AGENTS.md) · [简体中文](../zh-CN/AGENTS.md) · [日本語](../ja/AGENTS.md) · [한국어](AGENTS.md) · [Deutsch](../de/AGENTS.md) · [Français](../fr/AGENTS.md) · [Español](../es/AGENTS.md) · [Português (BR)](../pt-BR/AGENTS.md) · [Bahasa Indonesia](../id/AGENTS.md) · [हिन्दी](../hi/AGENTS.md)

## 머신 연결

1. 직접 관리하는 Mac이나 Linux 컴퓨터에 Git을 설치하세요. [가입할 때](https://app.sailorbridge.com/register?utm_source=github&utm_campaign=phone-control-guide) 사용 가능한 무료 숫자 선장 ID를 고르세요. 나가기 전에 휴대폰에서도 같은 ID로 로그인하세요.
2. 컴퓨터에서 [페어링 페이지](https://app.sailorbridge.com/hosts/pairing)를 열고 설치 명령을 복사해 터미널에서 실행하세요. 표시된 8자 코드를 페이지에 입력하고 **페어링**을 누르세요.
3. 이름과 운영 체제, 안내문을 확인하세요. 도우미는 `sail` 실행 사용자의 권한으로 파일을 변경할 수 있습니다. 동의하면 **머신 승인**을 누르세요. 클라이언트가 연결되면 **머신**에서 **온라인** 상태를 확인하세요.

컴퓨터가 잠들지 않게 하고 네트워크 연결과 `sail` 실행 상태를 유지하세요.

## 프로젝트 시작

**프로젝트 시작**을 누르고 이 컴퓨터에서 한 가지 방법을 고르세요.

- 활성 패널에서 Codex, Claude Code, Antigravity CLI, OpenCode 또는 GitHub Copilot CLI가 실행 중인 tmux 창을 고르세요. SailorBridge에서 모델을 새로 선택하거나 할당량을 조회하지 않습니다. 새로 시작하려면 프로젝트 폴더에서 `tmux new -s shop`을 실행하고 그 안에서 OpenCode 같은 도구를 시작한 뒤 목록을 새로 고치세요.
  활성 패널과 폴더를 확인하세요. tmux와 도우미는 계속 실행해 두세요.
- 직접 연결하려면 컴퓨터에서 로그인해 둔 Claude Code, Codex 또는 Antigravity CLI(AGY) 계정의 **폴더에서 시작**을 선택하세요. 최근 폴더를 고르거나 해당 폴더에서 `pwd`로 확인한 전체 경로를 입력하세요.

## 첫 답장 받기

프로젝트 이름을 확인하고 **채팅 시작**을 누르세요. 휴대폰의 **채팅**에서 프로젝트를 열고 평소처럼 메시지를 보내세요.

> 지금 어느 컴퓨터의 어떤 폴더에 있어? 아무것도 바꾸지 마.

답장의 컴퓨터 이름을 **머신** 목록과 대조하고 경로가 원하는 폴더에서 실행한 `pwd` 결과와 같은지 확인하세요. 다르면 작업을 맡기기 전에 수신자와 폴더를 다시 확인하세요.

tmux 창을 선택했다면 첫 답장이 연결됐다는 표시입니다. 답이 없으면 **실시간 터미널**에서 권한 요청을 확인하고 이해한 작업만 승인하세요.

## 문제가 생기면

코드가 만료되면 `sail login`을 실행하세요. 오프라인이면 컴퓨터에서 `sail host status`로 연결을 확인하세요.

[머신](machines.md) · [채팅 · tmux](chat.md) · [문제 해결](troubleshooting.md)
