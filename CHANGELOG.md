# Changelog

All notable changes to LiveCATure. Newest first.

## 3.3.0 - 2026-12-09

Safety measures for the "My Account" engines (Claude Code, Codex CLI and Gemini CLI sign-in). Local AI and API key engines are unchanged.

- Live translation (Start) is disabled while a My Account engine is selected, with the reason shown. Switching to a My Account engine while live translation is running stops it and shows the same notice.
- Quick translate, retranslate and one-shot translate have a 3-second cooldown on My Account engines; a request during the cooldown shows the time left.
- My Account engines are now an experimental option, off by default, and hidden from the engine list and first-run setup until turned on under Settings > Engine.
- Connecting a My Account engine shows an account-risk warning every time and needs the checkbox ticked before Connect is enabled. Existing users of these engines are asked once on the next start; declining switches the engine to Local AI.
- README: account-risk and no-live-translation notes added to the engine tables.

## 3.2.2 - 2026-11-30

- Character dictionary: characters can be imported from VNDB (vndb.org) through its official API. Paste a VNDB visual novel or character link in "Import from address", or search by title; title search now tries VNDB first and Wikipedia second.
- Spoiler-marked text and traits on VNDB are left out of the import.

## 3.2.1 - 2026-11-29

- Fixed the app window freezing ("Not responding"): the window is no longer driven from a background thread, the backdrop is no longer re-positioned on every frame, and the desktop snapshot is skipped for the Solid style.
- The classic main window is never shown any more. If the app window closes unexpectedly it restarts by itself; the "Use the new screens" switch is gone.

## 3.2.0 - 2026-11-29

- Visual novel preset: the speaker's name is read apart from the dialogue and shown on its own line above it, in the accent color.
- Bold and italic text on screen is carried over to the translation. Turn it off under Settings > Text > "Follow bold and italic".
- The leftover `LiveCATure.exe.old` from an update is now removed reliably (the app keeps retrying for two minutes after start instead of trying once).
- History, copy and the log file always get plain text without style marks.

## 3.1.3 - 2026-11-29

- The progress screen is back in the new window: it shows while a new version downloads and while the first-run setup installs the local engine and model, with a cancel button for the install.

## 3.1.2 - 2026-11-29

- All nine Settings tiles now fit on one screen without scrolling.
- README shows the main screen and Settings.

## 3.1.1 - 2026-11-29

- Fixed the Engine and Glossary tiles in Settings not opening.

## 3.1.0 - 2026-11-29

- The whole app window is now drawn with web technology, not only Settings: the main screen, Settings and the first-run setup share one window with the same Glass / Acrylic / Solid look and the three themes.
- Main screen: three large buttons (Quick translate, Start/Stop, Select region), target language, copy, the latest result and recent translations as bubbles. Click a bubble to copy it.
- First-run setup starts with language, theme and window style. The window itself changes as you pick, and "Use this look" confirms it.
- Theme, window style and UI language now apply as soon as you save, without a restart.
- A small splash shows while the window loads. If the new window cannot start, the classic window opens instead.
- Still classic windows for now: one-click install and sign-in for engines, connection test, work profiles and the character dictionary, the result popup and the region box.

## 3.0.2 - 2026-11-29

- When the new settings screen cannot open, the status line now says why, and the full error goes to error.log.
- Scroll bars are hidden everywhere; the mouse wheel still scrolls.

## 3.0.1 - 2026-11-29

- The new settings screen now reads the screen at its real resolution, so the Glass and Acrylic backdrop lines up on displays scaled above 100%.
- Values the settings page sends back are checked more strictly before they are saved.
- build.bat bundles the new settings screen as well.

## 3.0.0 - 2026-11-29

- New settings screen drawn with web technology (WebView2): a grid of nine tiles, three per row. Pressing a tile makes it grow into its page; back shrinks it again. If the new screen cannot open, the classic settings window opens instead, and it can be turned off under App.
- Themes: Perfect dark, Dark and Light, in Discord-style colors. The rest of the app follows the theme after a restart.
- Window styles: Glass (liquid refraction), Acrylic (blur) and Solid.
- Opacity is set separately for each theme.
- First run now asks for language, theme and window style in one dialog.
- One-click install, connection test, sign-in and the character dictionary still live in the classic settings window, opened from the Engine and Glossary tiles.
- The build now checks that the new screen's components are bundled before a release is published.

## 2.3.2 - 2026-11-29

- Fixed choppy settings animations: sections now open and close instantly instead of animating their height, and the settings and setup windows no longer fade. Those effects forced the whole window to be redrawn many times per second.
- The settings and setup windows are no longer semi-transparent layers, which makes everything inside them respond faster.

## 2.3.1 - 2026-11-29

- Text section: added bold, letter spacing and line spacing, with a live preview. They apply to the result popup, the overlay, the main window and history bubbles.
- Copying a result still gives the plain text, without the spacing characters.

## 2.3.0 - 2026-11-29

- Settings is a true accordion: opening one section closes the others.
- Sections open and close with a smooth height animation, the view scrolls to the opened section, headers fade on hover, and switching to the glossary or character page fades in.
- Font settings (font, size, preview) moved out of Basic into their own Text section.

## 2.2.1 - 2026-11-29

- Import from address: for Fandom and other MediaWiki sites the app now asks the wiki's own API for the pages in its Characters category instead of loading the web page, which those sites refuse (HTTP 403).
- New "Import from copied text": copy a character page in your browser (Ctrl+A, Ctrl+C) and the AI fills the character list from the clipboard. Works for sites that block the app.
- A blocked site now shows what to do next instead of a raw error.

## 2.2.0 - 2026-11-29

- Settings is now one screen with no tabs: Basic is open, and Engine, Hotkeys & app, Advanced and Features are collapsible sections that expand in place. The window scrolls when several are open.
- The Engine section header shows the current engine and model at a glance.
- The glossary and the character editor still open as pages from Basic.
- Scrolling the settings screen no longer changes a drop-down that happens to be under the pointer.

## 2.1.0 - 2026-11-29

- Settings: fewer tab switches. The Basic tab now also holds the instruction preset, extra instructions and, when Work profiles is on, the profile selector. The glossary and the character editor open as pages from Basic, with a back button.
- Character dictionary: separate fields for age, gender, species, looks, personality, speech and notes, all used in the translation prompt. Old character notes are kept under notes.
- Character list restyled as a card with rounded, highlighted rows and a count.
- Find characters by work title: looks the work up on Wikipedia (Korean, Japanese, English) and lets the AI fill in the character list. Import from address does the same for any page you paste, such as a Fandom wiki.
- "Fill with AI" fills the fields from your rough notes.
- Saving a character whose name changed asks whether to overwrite or save as a new character.
- Hint: an empty translated name shows the original name as is.
- Profile dialogs now use the app's own dark dialogs.

## 2.0.0 - 2026-11-29

- Interface language: English or Korean. Asked once on first run, before setup; changeable in Settings > Features (applies after restart).
- Setup now starts with "What will you translate?" (General, Visual novel, Other) and applies the matching instruction preset right away.
- Work profiles (optional tab): each work keeps its own preset, extra instructions, glossary, region, style, languages and character dictionary. Pick a profile and save to switch everything at once.
- Character dictionary: per-character original name, translated name and a voice sheet. Jot down rough notes and "Tidy with AI" turns them into a sheet; lines are then translated in that character's voice when the speaker is visible. Name pairs are added to the glossary automatically.
- Features tab in Settings: turn optional tabs on or off. Choosing the Visual novel preset offers to turn on Work profiles, once.
- Terms of Use added (TERMS.md), linked from setup and from Settings > Hotkeys & app.
- Result cache now also keys on the character dictionary.

## 1.9.0 - 2026-11-29

- Per-model tuning for local AI: Qwen3-VL and Gemma 3 now get their own sampling settings and image preparation (Gemma images are fitted to its fixed 896 x 896 input without distortion; Qwen image size scales with the model size).
- Automatic hybrid for Gemma models: an installed Qwen model reads the text and Gemma writes the translation. Can be turned off in Advanced.
- Result cache: a screen or text that was already translated with the same settings is shown instantly, for every engine. The retranslate button bypasses the cache.
- The local model is loaded while you are still dragging the region (quick translate) or pressing Start, so the first translation does not wait for the model to load.
- Recent history is shown as rounded bubbles. Click a bubble to copy it.
- Review fix: the history list is rebuilt only when it changes, not on every streamed chunk.

## 1.8.1 - 2026-11-29

- Visual novel preset rewritten for localization-quality output: lines should sound like real people talking, with free translation of intent and subtext, and idioms, jokes and wordplay replaced by expressions that land the same way in the target language. Distinct, consistent character voices.

## 1.8.0 - 2026-11-29

- The preset glossary block now follows the target language automatically: it is added when the target becomes Korean and removed when it becomes another language, whether the language is changed in Settings or in the main window. Edits inside the block are kept as long as the block stays.

## 1.7.9 - 2026-11-29

- Instruction presets in Settings > Glossary & instructions: General, Visual novel, Game (UI/RPG), Film & TV subtitles, Novel, Manga, Chat & streams, Documents & technical.
- Each preset adds content-specific translation instructions; your own extra instructions are appended to it.
- Picking a preset fills the glossary with matching default terms (Korean target only) in a marked block. Your own glossary lines are kept.

## 1.7.8 - 2026-11-29

- After a self-update, LiveCATure asks Windows to refresh its icon cache so a changed app icon shows up without a restart.

## 1.7.7 - 2026-11-29

- Quick translate: the previously set region box is hidden while the quick-translate result is on screen, and comes back when the result is closed.
- Starting live translation closes a leftover quick-translate result.

## 1.7.6 - 2026-11-29

- Added this changelog. Release notes on GitHub are now generated from it, in English.
- README: added a "What's new" section that links here.

## 1.7.5 - 2026-11-29

- Main window now has a maximum size (1180 x 800, scaled with display scaling).
- Fixed: the acrylic backdrop was recomputed on every streamed text chunk during live translation. It is now refreshed at most every 0.6 s.
- Fixed: a heavy window-style check ran on every resize event of the main window.
- Fixed: double-clicking the retranslate button closed the result popup when "click to close" was off.

## 1.7.4 - 2026-11-29

- Main window can no longer be maximized (button, title-bar double-click and Win+Up).

## 1.7.3 - 2026-11-29

- Acrylic result popup: the screen behind the popup is blurred, tinted and grained. Recomputed when the popup is moved.
- The result popup is now drawn on a single canvas.
- Requests the Windows 11 acrylic backdrop for title bars.
- New setting: Advanced > Screen > acrylic effect on/off.

## 1.7.2 - 2026-11-29

- Onboarding and Settings > Engine now explain each engine type: the setup flow and how usage is consumed (local AI, your own account, API key).
- Smooth transitions: windows fade in, the result popup slides out from the region and fades out on close.
- The region frame pulses when a translation starts and the popup border glows when the result arrives.
- Onboarding step indicator is now a connected, animated line.
- New setting: Advanced > Screen > animations on/off.

## 1.7.1 - 2026-11-29

- New app icon.

## 1.7.0 - 2026-11-29

- One result window style: the "separate window" output mode now uses the same borderless popup as quick translate (source line and retranslate button included).
- Result popup, overlay and region frame are re-raised to the top every 2 s so they stay above borderless-fullscreen games. Exclusive fullscreen is not supported by Windows.
- Removed the "separate window always on top" setting (always on).

## 1.6.9 - 2026-11-29

- Retranslate button at the bottom right of the result popup: translates the same region again.
- New app icon.

## 1.6.8 - 2026-11-29

- Drag inside the region box to move it. Plain clicks are passed through to the program underneath. Can be turned off in Advanced.
- Click the region tab to hide the box for the current translation only.
- Line breaks are recognized: separate lines, speakers and list items stay on their own lines. New setting to keep the screen's line breaks exactly.
- Timing and token details under the result are hidden by default. Turn on Advanced > debug info to see them.
- The help line under the result can be turned off.
- Fixed: Settings crashed when an API-key engine was selected (regression in 1.6.6).

## 1.6.7 - 2026-11-29

- Settings reorganized by how often things are used: Basic, Engine, Glossary & instructions, Hotkeys & app, Advanced (6 tabs to 5).
- Settings reopens on the last tab used, Ctrl+Tab switches tabs, and engine problems open the Engine tab directly.

## 1.6.6 - 2026-11-29

- Local models switched to the non-thinking `-instruct` variants. The previous default spent its whole output budget on reasoning, returning empty results after about 17 s.
- Existing settings are migrated to the new model names automatically.
- Clear error message when a model only "thinks" and never answers.

## 1.6.5 - 2026-11-29

- New setting: close the result popup by click or by double-click.

## 1.6.4 - 2026-11-29

- Faster local translation: streamed output, smaller context, plain-text mode when the source text is not shown.
- Better recognition of small regions: short strips are upscaled and padded before being sent to the model.
- When no text is found, the popup shows the image that was sent to the model.

## 1.6.3 - 2026-11-29

- Region frame: a faint border shows the translation region and can be resized by dragging its edges.
- The Region button always re-selects the region.
- OpenAI API models updated, each with a one-line strength and an estimated cost per call.
- Handles empty translations instead of showing a blank result.

## 1.6.2 - 2026-11-29

- Faster local translation.
- The result popup can be dragged.
- Wider language selectors.
- New setting: include LiveCATure windows in screen capture and recordings.

## 1.6.1 - 2026-11-29

- Removed read-aloud and source pronunciation.

## 1.6.0 - 2026-11-28

- LiveCATure downloads and manages the local AI engine itself. No separate installer; only the needed components are fetched.
- One-click install of engine and model, with a blurred blocking overlay and a progress bar.
- First-run onboarding in three steps, tray icon, model recommendation based on the graphics card.

## 1.5.0 - 2026-11-28

- First upload: screen-region translator for Windows.
- Engines: local AI, your own Claude / ChatGPT / Gemini account, or an API key.
- Quick translate hotkey, live mode, glossary, region presets, translation log, customizable hotkeys, window follow, two-stage translation, rate limit.
- Self-update on launch from GitHub Releases.
