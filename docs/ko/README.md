# SailorBridge — 휴대폰으로 AI 팀 이끌기

**더 많은 AI, 더 큰 자유.**

Codex가 코드를 고치고 Claude Code가 문제를 발견했습니다. 그때마다 검토 의견을 직접 복사해서 전달하시나요?

**AI 에이전트에게 팀 관리를 맡기세요.** AI 팀장이 작업을 배정하고 다른 에이전트에게 검토를 요청합니다. 휴대폰으로 진행 상황을 보고 필요한 결정을 내리세요.

[로그인 없이 직접 해 보기](https://www.sailorbridge.com/?lang=ko&utm_source=github&utm_campaign=multi-agent-readme#coding) · [내 컴퓨터에서 첫 답장 받기](AGENTS.md) · [무료 템플릿(영어)](../../playbooks/README.md) · [실전 가이드(영어)](https://www.sailorbridge.com/guides.html?utm_source=github&utm_medium=referral&utm_campaign=multi-agent-readme)

[English](../../README.md) · [简体中文](../zh-CN/README.md) · [日本語](../ja/README.md) · [한국어](README.md) · [Deutsch](../de/README.md) · [Français](../fr/README.md) · [Español](../es/README.md) · [Português (BR)](../pt-BR/README.md) · [Bahasa Indonesia](../id/README.md) · [हिन्दी](../hi/README.md)

## AI 팀 데모 세 가지 체험하기

- [**코딩**](https://www.sailorbridge.com/?lang=ko&utm_source=github&utm_campaign=multi-agent-readme#coding) 로그인 테스트 하나가 실패했어요. 배포 전에 수정과 재검사를 요청하세요. **P** → **수정 후 재테스트** → **T**
- [**영화 제작**](https://www.sailorbridge.com/?lang=ko&utm_source=github&utm_campaign=multi-agent-readme#film) 예고편이 8초 길어요. 팀이 영상을 줄이고 자막을 맞춘 뒤 Codex Desktop 미리보기에서 YouTube 게시 초안을 준비합니다.
- [**주식 분석**](https://www.sailorbridge.com/?lang=ko&utm_source=github&utm_campaign=multi-agent-readme#investing) 매출은 늘었지만 현금 흐름은 줄었어요. 분석을 비교하고 더 지켜볼지 모의 주문을 검토할지 결정하세요.

세 데모는 모두 브라우저에서 실행하는 시뮬레이션입니다. 실제 코드 배포, 영상 게시, 주식 주문은 없습니다.

<p align="center"><a href="https://www.sailorbridge.com/?lang=ko&utm_source=github&utm_campaign=multi-agent-readme#coding"><img src="../images/gh-progress-ko.png" alt="Linux의 Codex가 로그인 테스트 19/20 통과와 만료된 링크 문제를 보고하고 수정 후 재테스트를 제안하는 모의 채팅" width="316" /></a></p>

## 퇴근길에도 이어서 할 수 있는 일

[채팅으로 진행 상황을 물어보세요](chat.md). **실시간 터미널**에서는 출력을 읽고 창에 직접 키 입력을 보낼 수 있습니다. [휴대폰으로 답하고 AI 키보드 설정하기 · 28초 · 영어](https://www.sailorbridge.com/landing/demo/away-preview.mp4)

Mac의 Codex에게 변경 사항을 묻고 같은 채팅에서 `@`로 Linux 서버의 Claude Code 창을 선택해 실패한 사례를 확인해 달라고 하세요. [컴퓨터 추가하기](teams.md) · [여러 컴퓨터에 작업 요청하기 · 28초 · 영어](https://www.sailorbridge.com/landing/demo/together-preview.mp4)

일을 맡기기 전에 [구독 중인 계정의 할당량을 확인하세요](engine-accounts-and-pacing.md). 지원되는 헤드리스 계정은 잔량과 초기화 시점을 확인하고 쓸 만큼 남겨 둘 수 있습니다. 계정 간 할당량 합산이나 이전은 불가능합니다. [헤드리스 계정 할당량 보기 · 28초 · 영어](https://www.sailorbridge.com/landing/demo/quota-preview.mp4)

## 컴퓨터 한 대로 시작하기

[가입하기](https://app.sailorbridge.com/register?utm_source=github&utm_campaign=multi-agent-readme) · [휴대폰에 설치](install-the-app.md) · [문제가 생기면](troubleshooting.md)

1. Mac이나 Linux 컴퓨터에서 [페어링 페이지](https://app.sailorbridge.com/hosts/pairing)의 명령을 실행하세요. 코드를 입력하고 컴퓨터를 확인한 후 승인하세요.
2. **프로젝트 시작**을 누르세요.
   - 활성 패널에서 Codex, Claude Code, Antigravity CLI, OpenCode 또는 GitHub Copilot CLI가 실행 중인 tmux 창을 고르세요. SailorBridge에서 모델을 새로 선택하거나 할당량을 조회하지 않습니다.
   - 이 컴퓨터에 이미 로그인한 Claude Code, Codex 또는 Antigravity CLI(AGY) 계정으로 **폴더에서 시작**을 선택해도 됩니다.
3. **채팅 시작**을 누르고 휴대폰에서 같은 계정으로 **채팅**을 여세요. 역할을 정하지 않고도 컴퓨터와 폴더를 물어볼 수 있습니다.

컴퓨터가 잠들지 않게 하고 네트워크 연결과 `sail` 실행 상태를 유지하세요.

이 저장소에서 SailorBridge 사용 안내와 지원을 받을 수 있습니다.

- [연결 확인하기](machines.md) · [명령어 찾기](commands.md) · [모바일 데모 보기](https://www.sailorbridge.com/?lang=ko&utm_source=github&utm_campaign=multi-agent-readme#videos)
- [결정 사항 기억시키기](team-memory.md) · [질문 예약하기](flows-and-scheduled-events.md)
- [독립 검토 요청하기](roles-and-rules.md) · [작업 결과 확인하기](jobs.md)
- [계정 보호하기](account-and-security.md) · [요금제와 청구 내역 보기](plans-and-billing.md) · [공식 설치 페이지](https://www.sailorbridge.com/install?utm_source=github&utm_campaign=phone-control-readme)

[요금](https://www.sailorbridge.com/?utm_source=github&utm_campaign=multi-agent-readme#pricing) · [서비스 약관](https://www.sailorbridge.com/terms.html) · [개인 정보 보호 정책](https://www.sailorbridge.com/privacy.html) · [환불 정책](https://www.sailorbridge.com/refund.html)

[보안 문제 비공개 신고](../../SECURITY.md) · [계정 및 결제 비공개 문의](https://www.sailorbridge.com/contact)
