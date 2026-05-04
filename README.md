# Changelog

All notable changes to Chatslator will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [1.1.0] — 2026-03-13

### Added
- Romanization (romaji) support for Japanese and other non-Latin scripts via Google Translate `dt=rm` parameter
- Language detection result (`detectedLang`) returned from background worker alongside translation
- `pendingTranslations` Set to prevent duplicate in-flight translation requests for the same message text
- `all_frames: true` content script injection for YouTube's `/live_chat` and `/live_chat_replay` iframes
- Platform toggle buttons in popup (YouTube / Twitch) — each can be independently enabled/disabled
- Session stats panel (translated / skipped / unique languages) in popup
- `onlyForeign` display option — hides same-language translations to reduce noise
- `highlight` display option — adds purple background to translated message elements

### Fixed
- YouTube Live chat iframe not being observed (was only injecting into the parent page)
- MutationObserver occasionally missing messages when chat container loads after initial DOM ready
- Twitch chat messages nested in wrapper `div` not being picked up by the observer

### Changed
- Background service worker now handles both `TRANSLATE` and `UPDATE_STATS` message types
- Stats are stored separately under `chatslatorStats` key in `chrome.storage.sync`
- Default settings on install: translation disabled, source `auto`, target `en`

---

## [1.0.0] — Initial Release

### Added
- Core translation pipeline: content script → background service worker → Google Translate API
- YouTube Live chat support (main page)
- Twitch chat support
- Popup UI with master toggle, source/target language selectors
- `showOriginal` option
- `showFlag` option with 20 language emoji flags
- In-memory translation cache per content script session
- MV3 manifest with `chrome.storage.sync` settings persistence
