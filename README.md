# Kentsu Studio

**Kentsu Studio** is an all-in-one extraction, localization, and patch-building suite for Visual Novels, designed for speed, context accuracy, and a clean, professional workflow.

## Download

Get the latest standalone Windows build from the Releases tab:

- **[Download KentsuStudio.exe (Latest Release)]([https://github.com](https://github.com/ZxyKue/KentsuStudio/releases/tag/v1.0.0))**

> **Note:** No Python installation or external dependencies are required. Simply download `KentsuStudio.exe` and run it. Built-in auto-updates keep you on the latest version automatically.

---

## Key Features

### Smart Multi-Engine Extraction
- Native support for **Ren'Py** (including custom `.rpa` and `.rpyc` archives), **RPG Maker**, **Kirikiri**, and **Artemis**.
- Automatic source language detection based on actual script content, separating dialogues, menus, and UI strings.

### AI & MCP-Assisted Translation
- **AI Providers:** Built-in support for **DeepSeek** and **Google Gemini** with temperature controls, custom style prompts, and upfront cost estimation.
- **Sliding Context Window:** Feeds previous dialogue lines from the current scene to preserve gender agreement, character voice, and continuity across batches.
- **Free Translators:** Zero-API-key translation providers with automatic tag and glossary protection.
- **Built-in MCP Server:** Compatible with **Claude Code**, **OpenAI Codex CLI**, **Cursor**, **Windsurf**, and other Model Context Protocol clients—allowing your favorite AI assistant to read, review, and translate projects directly with granular permission controls.

### Editor, Review & Quality Audit
- **Editor & Live Preview:** Real-time dialogue box line-wrapping preview and fast keyboard shortcuts.
- **Glossary & Translation Memory:** Batch import for character names, terms, and gender notes to ensure consistency across the entire script.
- **Full Quality Audit:** Automated checks for broken tags, residual CJK characters, untranslated or truncated lines, and UI button text overflow.
- **Graphic Assets Inspector:** Built-in viewer and extractor for `GUI` assets with spoiler protection warnings.

### Visual Patch Installer Builder
- Create custom standalone patch installers featuring 4 HUD layouts, full color customization, static or animated wallpapers (GIF/video), background music (BGM), YouTube trailer previews, and social/credit links.

### Experience & Customization
- Interface available in **English** and **Português (Brasil)**.
- Support for translating projects into any target language.
- **Noir Dark**, **Editorial Light**, and **System Auto** themes synced with Windows.
- Optional **Discord Rich Presence** integration with privacy controls.

---

## Quick Start

1. Launch **`KentsuStudio.exe`** and select your preferred interface language on first run.
2. In the **Projects** tab, click **New Project**, select the game's root folder, confirm the detected source language, and click **Extract Texts**.
3. Add character names and gender notes in the **Glossary & TM** tab.
4. Translate dialogues in the **AI Translation** tab (or connect your AI client via **Settings → MCP**).
5. Review lines in **Editor & Preview**, run the audit in **Export & Build**, and generate your final patch or custom installer.

---

## Future Updates (Roadmap)

- **Team Collaboration:** Dedicated support for manual team translation workflows alongside AI-assisted localization.
- **More Engines:** Expanded compatibility for additional visual novel and narrative game engines.
- **More Features:** Ongoing workflow improvements, automation, and polish.
