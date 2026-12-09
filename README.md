<p align="center">
  <img src="logo.png" width="148" alt="LiveCATure">
</p>

<h1 align="center">LiveCATure</h1>

<p align="center">
  Drag a box on your screen. Read it in your language.
</p>

<p align="center">
  <a href="https://github.com/Easuly/LCE_LiveCATure-releases/releases/latest"><img src="https://img.shields.io/github/v/release/Easuly/LCE_LiveCATure-releases?label=download&color=8ab4ff&style=flat-square" alt="Download"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011-2b2f3a?style=flat-square" alt="Windows 10 / 11">
</p>

<p align="center">
  <img src="screens/main.png" width="49%" alt="Main screen: quick translate, start/stop, region, and recent translations">
  <img src="screens/settings.png" width="49%" alt="Settings: nine tiles, three per row">
</p>

<p align="center"><sub>Main screen and Settings (Dark theme, Acrylic style). Rendered from the app's own UI with sample text.</sub></p>

---

## In short

LiveCATure is a small Windows app that translates whatever text is inside a region of your screen: game dialogue, subtitles, chat, documents.

- **One click**: press the hotkey, drag a box, the translation appears next to it.
- **Live mode**: keep watching a region and translate again whenever the text changes.
- **Your choice of engine**: a local AI model that runs on your PC, your own Claude / ChatGPT / Gemini account, or an API key.
  - **My Account engines are experimental and off by default**: they may violate each service's terms and can get your account restricted or suspended, and they do not support live translation.
- **No installer**: a single `.exe` that updates itself on launch.

**[Download the latest LiveCATure.exe](https://github.com/Easuly/LCE_LiveCATure-releases/releases/latest)**

By using LiveCATure you agree to the [Terms of Use](TERMS.md). The interface is available in English and Korean.

---

<!-- whatsnew:start -->
## What's new

### 3.3.0 - 2026-12-09

Safety measures for the "My Account" engines (Claude Code, Codex CLI and Gemini CLI sign-in). Local AI and API key engines are unchanged.

- Live translation (Start) is disabled while a My Account engine is selected, with the reason shown. Switching to a My Account engine while live translation is running stops it and shows the same notice.
- Quick translate, retranslate and one-shot translate have a 3-second cooldown on My Account engines; a request during the cooldown shows the time left.
- My Account engines are now an experimental option, off by default, and hidden from the engine list and first-run setup until turned on under Settings > Engine.
- Connecting a My Account engine shows an account-risk warning every time and needs the checkbox ticked before Connect is enabled. Existing users of these engines are asked once on the next start; declining switches the engine to Local AI.
- README: account-risk and no-live-translation notes added to the engine tables.

### 3.2.2 - 2026-11-30

- Character dictionary: characters can be imported from VNDB (vndb.org) through its official API. Paste a VNDB visual novel or character link in "Import from address", or search by title; title search now tries VNDB first and Wikipedia second.
- Spoiler-marked text and traits on VNDB are left out of the import.

### 3.2.1 - 2026-11-29

- Fixed the app window freezing ("Not responding"): the window is no longer driven from a background thread, the backdrop is no longer re-positioned on every frame, and the desktop snapshot is skipped for the Solid style.
- The classic main window is never shown any more. If the app window closes unexpectedly it restarts by itself; the "Use the new screens" switch is gone.

Full history: [CHANGELOG.md](CHANGELOG.md)
<!-- whatsnew:end -->

---

## 내려받기

**[LiveCATure.exe 최신 버전](https://github.com/Easuly/LCE_LiveCATure-releases/releases/latest)** 을 받아 더블클릭하면 됩니다.

- 설치 과정이 없습니다. 파일 하나입니다.
- 켤 때마다 새 버전을 확인하고 스스로 업데이트합니다.
- 처음 실행할 때 Windows가 "PC 보호" 경고를 띄우면 **추가 정보 → 실행**을 누르세요.

## 무엇을 하나요

화면의 한 영역을 지정하면, 그 안의 글자를 읽어 원하는 언어로 번역합니다.
게임 대사, 영상 자막, 채팅, 문서처럼 복사할 수 없는 글자에 씁니다.
영어, 일본어, 중국어, 러시아어 등 여러 언어를 읽습니다.

## 쓰는 법

1. `Ctrl + Shift + Space`를 누릅니다.
2. 번역할 곳을 마우스로 드래그합니다.
3. 바로 옆에 번역이 뜹니다.

계속 바뀌는 글자(자막, 대사)는 **▶ 시작**을 누르면 영역을 지켜보다가 글자가 바뀔 때마다 다시 번역합니다.

## 번역 엔진

셋 중에 고릅니다. 처음 실행하면 3단계 안내가 나옵니다.

| 종류 | 설명 |
|---|---|
| 로컬 AI | PC에서 직접 돌아갑니다. 무료이고 화면이 밖으로 나가지 않습니다. 앱이 필요한 엔진과 모델을 직접 받습니다 (⚡ 원클릭 설치). 그래픽카드가 좋을수록 빠릅니다. |
| 내 계정 (실험적) | 쓰고 있는 Claude, ChatGPT, Gemini 구독을 연결합니다. **각 서비스 약관에 어긋날 수 있어 계정이 제한·정지될 위험이 있고, 실시간 번역은 지원하지 않습니다** (기본 꺼짐). |
| API 키 | Anthropic, OpenAI, Google의 API 키를 넣습니다. 모델별 1회 예상 비용을 보여 줍니다. |

## 기능

- **영역 상자**: 번역할 곳을 희미한 테두리로 표시합니다. 테두리를 끌면 크기, 안쪽을 끌면 위치가 바뀝니다.
- **결과 표시**: 빠른 번역은 말풍선으로, 계속 번역은 메인 창·별도 창·영역 위 겹침 중에서 골라 봅니다.
- **다시 번역**: 결과 오른쪽 아래 ↻ 버튼으로 같은 영역을 바로 다시 번역합니다.
- **번역 스타일**: 자연스럽게, 직역 등. 성인 등급 영화·게임용 무삭제 스타일도 있습니다.
- **용어집**: `원문 = 번역`으로 적어 두면 이름과 고유명사를 항상 같게 옮깁니다.
- **프리셋**: 자주 쓰는 영역을 저장해 두고 불러옵니다.
- **창 따라가기**: 프로그램 창을 옮겨도 영역이 따라갑니다.
- **단축키**: 게임 중에도 동작하고, 원하는 키로 바꿀 수 있습니다.
- **지시 프리셋**: 일반, 비주얼 노벨, 게임, 영화·드라마 자막, 소설, 만화, 채팅, 문서. 고르면 맞는 번역 지시와 기본 용어가 적용됩니다.
- **작품 프로필 · 인물 사전**: 작품마다 용어, 영역, 설정을 따로 저장하고 한 번에 전환합니다. 인물의 성격과 말투를 대충 적으면 AI가 정리해 주고, 그 인물의 대사를 그 말투로 번역합니다.
- **화면 언어**: 한국어, English.
- **트레이 상주**: 창을 닫아도 시계 옆에 남아 단축키로 바로 번역합니다.
- **번역 기록**: 날짜별 텍스트 파일로 저장할 수 있습니다.

## 알아둘 점

- Windows 10 / 11용입니다.
- 게임은 **테두리 없는 창 모드(전체 창 모드)**로 두세요. 독점 전체화면에서는 번역 창이 게임 위에 보이지 않습니다.
- 로컬 AI 모델은 약 2~8GB를 내려받습니다. 그래픽 메모리 6GB 이상을 권장합니다.
- 내 계정·API 엔진을 쓰면 영역의 화면이 해당 서비스로 전송됩니다.
- 번역 품질과 속도는 고른 엔진과 모델에 따라 다릅니다.
- 사용하면 [이용약관](TERMS.md)에 동의한 것으로 봅니다. 번역하는 내용과 그 이용에 대한 책임은 사용자에게 있습니다.
