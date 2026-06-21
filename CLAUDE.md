# Arabic-to-Chinese

Real-time Arabic (Iraqi dialect) speech-to-Chinese translator web app; active single-file static tool, deployed for personal use with AirPods.

## Stack

- Vanilla HTML/CSS/JS in ONE file — no framework, no build step, no package manager, no dependencies.
- Browser APIs: Web Speech API (recognition `ar-IQ`, fallback `ar`), SpeechSynthesis TTS (`zh-CN`), Web Audio API (background keep-alive), Screen Wake Lock.
- External services: MyMemory translation API (free, keyless, 1000 req/day) at `https://api.mymemory.translated.net/get`; Google Fonts (Noto Sans Arabic, Noto Sans SC, Poppins).

## Structure

- `index.html` — the ENTIRE app (1484 lines / 56 KB): inline CSS (~lines 18-770), inline JS (~lines 772-1484). Entry point and only source file.
  - `CONFIG` object @ line 776: languages, API URL, daily limit (`maxDailyTranslations: 1000`).
  - Speech recognition setup ~line 934; auto-restart logic ~line 1010 (500ms delay).
  - `translateInterim()` @ line 1064 (live preview), `translateText()` @ line 1089 (final + TTS, 2s-backoff retry).
  - History item built with `innerHTML` @ line 1157 (capped at 50 items).
- `README.md` — feature/usage docs.
- `LICENSE` — MIT.

## Commands

- Run: open `index.html` directly in Chrome/Edge, or `python3 -m http.server 8000` in the repo root. Mic/Web Speech API need HTTPS or localhost.
- No install, no build, no tests exist.
- Remote: `https://github.com/eyad6789/Arabic-To-Chinese.git`.

## Conventions & Gotchas

- All edits go into `index.html` — keep CSS/JS inline; do not split into separate files without being asked.
- Chrome/Edge only: `webkitSpeechRecognition` is required; Firefox/Safari unsupported by design.
- MyMemory API is keyless — there are NO env vars or secrets anywhere in this project.
- 100ms debounce on interim translation; recognition auto-restarts (500ms delay).
- `<html lang="en">` at the top; Arabic content uses `.arabic-text` class with `direction: rtl` (no `lang="ar"`/`lang="zh-CN"` on content blocks).
- Daily limit `maxDailyTranslations: 1000` is tracked client-side only.
- No `.gitignore` exists (nothing generated, so currently harmless).

## Do NOT read (large/irrelevant; also denied in .claude/settings.json)

- `.git/` — repo internals.
- There are no other heavy dirs; the whole project is 3 tracked files.
