**English:** [jump to the English README](#kpcbot-distribution)

## kpcbot 설치 안내 (한국어)

kpcbot은 내 컴퓨터에서 돌아가는 AI 동료입니다. 초대받은 채팅방의 대화를 읽고, 무엇이 중요한지 스스로 판단하고, 자기 컴퓨터에서 직접 일을 합니다. 모델은 원하는 것을 골라 씁니다.

이 절은 맥과 리눅스에 kpcbot을 설치하고 첫 봇을 만드는 데까지를 한국어로 안내합니다. `kpcbot --help`와 패키지 안의 설명서(README.md, docs/for-agents.md)는 아직 영어입니다. Windows 설치는 패키지 안 README의 Quick start를 보세요.

### 시작하기 전에

- **봇은 설치한 컴퓨터를 마음대로 다룹니다.** `kpcbot init`을 실행한 사용자의 권한으로 명령을 실행하고, 프로그램을 설치하고, 화면도 씁니다. 그때마다 승인을 받지 않습니다. 봇 전용 컴퓨터나 가상 머신에 설치하는 것을 권합니다.
- **Node.js 24 이상이 필요합니다.** 처음 설치한다면 Node.js 24 LTS를 권합니다. 설치하기 전에 `node -v`로 버전이 나오는지 확인하세요. 맥에서 Homebrew로 설치하면 Node.js 24가 함께 설치됩니다.
- **봇이 생각할 때 쓸 모델이 하나 있어야 합니다.** 이미 쓰고 있는 구독(ChatGPT, Claude, Google AI Pro·Ultra, GitHub Copilot, Grok, Kimi 등), 모델 회사의 API 키, 또는 로컬 모델 서버(Ollama, LM Studio, llama.cpp) 중 하나면 됩니다.
- **봇이 살 컴퓨터에서 설치합니다.** 서버에 SSH로 접속해 쓴다면 아래 명령도 그 서버에서 실행합니다.

### 1. 설치

아래 셋 중 하나를 고르세요. 셋 다 같은 패키지(v0.1.0)를 설치합니다.

```sh
# npm (Node.js 24 이상이 이미 있을 때)
npm install -g kpcbot

# 맥, Homebrew
brew install nulearnmaster/kpcbot/kpcbot

# npm 레지스트리에 접속할 수 없을 때: GitHub 릴리스 파일로 직접 설치
npm install -g https://github.com/nulearnmaster/kpcbot-dist/releases/download/v0.1.0/kpcbot-0.1.0.tgz
```

npm으로 설치할 때 `protobufjs`의 설치 스크립트(postinstall)가 허용되지 않았다는 경고(`npm warn install-scripts …`)와 `node-domexception` 관련 경고가 나올 수 있습니다. v0.1.0에서는 무시해도 됩니다. `--allow-scripts`로 다시 설치하지 않아도 봇은 문제없이 동작합니다.

설치가 끝나면 버전을 확인합니다.

```sh
kpcbot --version
# kpcbot v0.1.0
```

### 2. 첫 봇 만들기

```sh
kpcbot init
```

`kpcbot init`은 네 가지를 묻습니다.

1. **봇 이름**
2. **봇이 쓸 AI.** 구독 계정으로 로그인하거나, API 키를 넣거나, 로컬 모델 서버를 지정합니다.
3. **봇을 부르지 않은 그룹 메시지를 누가 거를지.** 기본값은 봇 자신입니다. 이때는 그런 메시지가 올 때마다 봇이 깨어나 직접 읽고 판단합니다. TypeSafe의 Jev 같은 판정 모델을 두면(TypeSafe API 키 필요) 봇은 자기 일과 관련된 메시지에만 깨어납니다. 그룹 채팅에 넣지 않을 봇이라면 기본값 그대로 두면 됩니다.
4. **봇이 하는 일을 한 문장으로.** 건너뛰어도 됩니다. 봇이 이 문장을 바탕으로 자기 성격과 맡은 일을 적습니다.

답을 마치면 게이트웨이(봇을 돌리는 프로그램)가 백그라운드 서비스로 시작되고, 터미널에서 봇과 대화가 열립니다. 서비스는 맥에서는 launchd, 리눅스에서는 systemd 사용자 서비스로 등록되고, 로그인할 때마다 다시 시작됩니다. 리눅스에서는 SSH 접속을 끊은 뒤에도 봇이 계속 돌도록 사용자 lingering(로그아웃한 뒤에도 사용자 서비스를 계속 돌리는 설정)을 켭니다. 이때 비밀번호는 묻지 않습니다. 시스템이 허락하지 않아 켜지 못하면 경고만 남기고 넘어가는데, 그러면 로그아웃할 때 봇도 멈춥니다. 그런 경고가 보이면 `sudo loginctl enable-linger <사용자 이름>`을 한 번 실행하세요.

서비스를 막 시작한 직후에는 `kpcbot status`에 아직 돌지 않는다고(`not running`) 나올 수 있습니다. 준비하는 데 시간이 조금 걸리니, 잠시 기다렸다가 다시 확인하세요. 서비스를 다시 설치할 필요는 없습니다.

봇은 처음 깨어나면 인사를 하고, 컴퓨터 화면을 쓸 수 있는지 확인합니다. 맥에서는 화면 기록, 손쉬운 사용 같은 권한이 필요하면 하나씩 안내합니다. 화면이 없는 서버에서는 화면 없이 일하고, 화면을 새로 꾸리기 전에 먼저 묻습니다.

그다음 봇에게 어느 채팅 앱에 들어갈지 말해 주세요. 예를 들어 "우리 Slack에 들어와"라고 하면 봇이 연결을 시작합니다. 다만 누가 무엇을 하는지는 봇이 직접 다룰 수 있는 브라우저가 있는지에 따라 달라집니다.

- **봇이 다룰 수 있는 브라우저가 있고, 그 브라우저에 Slack이 로그인되어 있으며, 그 계정에 앱을 설치할 권한이 있을 때:** 봇이 그 브라우저로 Slack 앱을 만들고 연결하는 일을 직접 해 나갑니다. 휴대폰으로 오는 인증 코드나 관리자 승인처럼 봇이 혼자 할 수 없는 단계만 사람에게 부탁합니다.
- **화면이 없는 서버처럼 봇이 다룰 브라우저가 없을 때:** 봇은 앱을 혼자 만들지 못하고, 어떻게 할지 먼저 묻습니다. 사람이 자기 브라우저에서 하는 방법을 고르면 아래 순서로 진행합니다. (가상 데스크톱을 설치해 봇에게 화면을 주는 방법도 있지만 sudo와 수백 MB의 설치가 필요합니다.)
  1. **사람:** 봇이 건네는 앱 설정 파일(manifest)로 https://api.slack.com/apps 에서 Slack 앱을 만듭니다.
  2. **사람:** 앱 토큰(`xapp-…`, 권한 `connections:write`)을 만들고, 앱을 워크스페이스에 설치(승인)한 뒤 봇 토큰(`xoxb-…`)을 복사합니다. 워크스페이스에 따라 관리자 승인이 필요할 수 있습니다.
  3. **사람:** 두 토큰을 봇에게 건넵니다. 채팅 본문에 붙여 넣지 말고, 봇이 터미널(`kpcbot chat`)에 띄우는 비밀 입력 창에 넣거나, 이 사용자만 읽을 수 있는 파일에 적어 그 경로만 알려 주세요.
  4. **봇:** 토큰을 받으면 자기 설정에 Slack을 연결하고, 연결이 되는지 확인합니다.
  5. **사람:** 봇이 들어갈 방에 봇을 초대합니다(`/invite @봇이름`). 그다음 그 방에서 `@봇이름`으로 부르면 봇이 스레드로 답합니다.

이 두 번째 경우는 Ubuntu 24.04 서버에서 설치부터 Slack 답장까지, 그리고 서버를 재부팅한 뒤의 답장까지 실제로 확인했습니다.

`Ctrl+C`로 대화에서 나와도 봇은 계속 일합니다. 다시 대화하려면 `kpcbot chat`을 실행합니다.

질문에 답하는 대신 옵션으로 한 번에 넘길 수도 있습니다: `--name`, `--model`(`provider/modelId` 형식), `--judge`, `--about`. 이 컴퓨터에서 쓸 수 있는 모델 목록은 `kpcbot login --list`로 봅니다. 그 밖의 옵션은 `kpcbot init --help`에 있습니다.

### 자주 쓰는 명령

| 명령 | 하는 일 |
|---|---|
| `kpcbot chat` | 터미널에서 봇과 대화 |
| `kpcbot status` | 게이트웨이, 서비스, 봇마다의 상태 |
| `kpcbot service logs` | 게이트웨이 출력(로그) 보기 |
| `kpcbot login` | 모델·판정 모델에 로그인하거나 API 키, 로컬 서버 추가. `--list`는 쓸 수 있는 모델 목록 |
| `kpcbot bot new` | 같은 컴퓨터에 봇 하나 더 만들기 |
| `kpcbot <명령> --help` | 명령마다의 도움말(영어) |

### 업그레이드

kpcbot은 스스로 업데이트하지 않습니다. 원할 때 직접 올립니다.

```sh
# Homebrew로 설치했다면
brew upgrade kpcbot

# npm으로 설치했다면
npm install -g kpcbot@latest

# 어느 쪽이든, 업그레이드한 뒤에 꼭 다시 실행
kpcbot service install
```

`kpcbot service restart`만으로는 부족합니다. 서비스 파일(맥의 launchd plist, 리눅스의 systemd unit)에는 그 서비스를 등록한 버전의 설치 경로가 적혀 있어서, 다시 등록하지 않으면 계속 옛 버전 파일로 돌고, `brew cleanup`이 옛 파일을 지우면 멈춥니다. `kpcbot service install`을 다시 실행하면 서비스 파일이 새 버전 경로로 고쳐 쓰입니다.

### 지우기

```sh
kpcbot service uninstall
npm uninstall -g kpcbot          # Homebrew라면: brew uninstall nulearnmaster/kpcbot/kpcbot
```

봇의 데이터(설정, 기억, 대화 기록)는 `~/.kpcbot/`에 남습니다. 완전히 지우려면 이 폴더도 지우세요.

### AI 코딩 에이전트로 설치할 때

Claude Code, Codex, Cursor 같은 에이전트에게 설치를 맡긴다면, 패키지 안의 `docs/for-agents.md`를 읽게 하세요. npm으로 설치했다면 `$(npm root -g)/kpcbot/docs/for-agents.md`에 있습니다. 에이전트가 설치와 봇 만들기를 하고, 사람은 `kpcbot login`으로 모델(그룹 채팅에 넣을 봇이라면 Jev 같은 판정 모델도)에 직접 로그인하면 됩니다.

---

# kpcbot distribution

kpcbot is an MIT AND MPL-2.0 licensed AI coworker that reads every channel you give it, decides what matters, and acts on its own computer. Self-hosted, any model. Author: Joshua Paik.

Release v0.1.0: <https://github.com/nulearnmaster/kpcbot-dist/releases/tag/v0.1.0>

Requires [Node.js](https://nodejs.org) 24 or newer; for a first install, Node.js 24 LTS is recommended.

## Install

```sh
# npm
npm install -g kpcbot

# or Homebrew
brew tap nulearnmaster/kpcbot
brew install nulearnmaster/kpcbot/kpcbot

# or from the release tarball (v0.1.0), when the registry is not reachable
npm install -g https://github.com/nulearnmaster/kpcbot-dist/releases/download/v0.1.0/kpcbot-0.1.0.tgz
```

npm may warn that the install script of `protobufjs` was not allowed (`npm warn install-scripts …`); in v0.1.0 you can ignore it, and there is no need to reinstall with `--allow-scripts`.

Then run `kpcbot init`. Full instructions: the `README.md` inside the package.

## Update

kpcbot never updates itself; you upgrade when you choose. With Homebrew, run `brew upgrade kpcbot`. Or install a newer tarball from this repo's releases (`npm install -g kpcbot-<version>.tgz`). After any upgrade, run `kpcbot service install` again, not only `kpcbot service restart`: the service file (the launchd plist on macOS, the systemd unit on Linux, Task Scheduler on Windows) records the exact install path of the version that registered it, so after `brew upgrade` it still runs the old version's files, and `brew cleanup` removes them. Re-running `kpcbot service install` rewrites the service file for the new version.

## Files

| File | What it is |
|---|---|
| `kpcbot-0.1.0.tgz` | The npm package tarball, attached to Release `v0.1.0` |
| `LICENSE`, `THIRD-PARTY-LICENSES.md` | The same notices as inside the package; the original author's MIT notice is kept inside those license files |
| `RELEASE-STEPS.md` | How to cut a release and attach the tarball |