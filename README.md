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

---

## In short

LiveCATure is a small Windows app that translates whatever text is inside a region of your screen: game dialogue, subtitles, chat, documents.

- **One click**: press the hotkey, drag a box, the translation appears next to it.
- **Live mode**: keep watching a region and translate again whenever the text changes.
- **Your choice of engine**: a local AI model that runs on your PC, your own Claude / ChatGPT / Gemini account, or an API key.
- **No installer**: a single `.exe` that updates itself on launch.

**[Download the latest LiveCATure.exe](https://github.com/Easuly/LCE_LiveCATure-releases/releases/latest)**

By using LiveCATure you agree to the [Terms of Use](TERMS.md). The interface is available in English and Korean.

---

<!-- whatsnew:start -->
## What's new

### 2.1.0 - 2026-11-29

- Settings: fewer tab switches. The Basic tab now also holds the instruction preset, extra instructions and, when Work profiles is on, the profile selector. The glossary and the character editor open as pages from Basic, with a back button.
- Character dictionary: separate fields for age, gender, species, looks, personality, speech and notes, all used in the translation prompt. Old character notes are kept under notes.
- Character list restyled as a card with rounded, highlighted rows and a count.
- Find characters by work title: looks the work up on Wikipedia (Korean, Japanese, English) and lets the AI fill in the character list. Import from address does the same for any page you paste, such as a Fandom wiki.
- "Fill with AI" fills the fields from your rough notes.
- Saving a character whose name changed asks whether to overwrite or save as a new character.
- Hint: an empty translated name shows the original name as is.
- Profile dialogs now use the app's own dark dialogs.

### 2.0.0 - 2026-11-29

- Interface language: English or Korean. Asked once on first run, before setup; changeable in Settings > Features (applies after restart).
- Setup now starts with "What will you translate?" (General, Visual novel, Other) and applies the matching instruction preset right away.
- Work profiles (optional tab): each work keeps its own preset, extra instructions, glossary, region, style, languages and character dictionary. Pick a profile and save to switch everything at once.
- Character dictionary: per-character original name, translated name and a voice sheet. Jot down rough notes and "Tidy with AI" turns them into a sheet; lines are then translated in that character's voice when the speaker is visible. Name pairs are added to the glossary automatically.
- Features tab in Settings: turn optional tabs on or off. Choosing the Visual novel preset offers to turn on Work profiles, once.
- Terms of Use added (TERMS.md), linked from setup and from Settings > Hotkeys & app.
- Result cache now also keys on the character dictionary.

### 1.9.0 - 2026-11-29

- Per-model tuning for local AI: Qwen3-VL and Gemma 3 now get their own sampling settings and image preparation (Gemma images are fitted to its fixed 896 x 896 input without distortion; Qwen image size scales with the model size).
- Automatic hybrid for Gemma models: an installed Qwen model reads the text and Gemma writes the translation. Can be turned off in Advanced.
- Result cache: a screen or text that was already translated with the same settings is shown instantly, for every engine. The retranslate button bypasses the cache.
- The local model is loaded while you are still dragging the region (quick translate) or pressing Start, so the first translation does not wait for the model to load.
- Recent history is shown as rounded bubbles. Click a bubble to copy it.
- Review fix: the history list is rebuilt only when it changes, not on every streamed chunk.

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
| 내 계정 | 쓰고 있는 Claude, ChatGPT, Gemini 구독을 연결합니다. |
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
