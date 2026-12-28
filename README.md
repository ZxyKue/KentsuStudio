# Kentsu Studio

**Kentsu Studio** is an all-in-one extraction, localization, and patch-building suite for Visual Novels, designed for speed, context accuracy, and a clean, professional workflow.

## Download

Get the latest standalone Windows build from the Releases tab:

- **[Download KentsuStudio.exe (Latest Release)](https://github.com/ZxyKue/KentsuStudio/releases/latest)**

> **Note:** No Python installation or external dependencies are required. Simply download `KentsuStudio.exe` and run it. Built-in auto-updates keep you on the latest version automatically.

> **Windows SmartScreen:** Kentsu Studio is a standalone executable without a paid commercial code-signing certificate, so Windows may show a "Windows protected your PC" warning the first time you run it. Click **More info → Run anyway** to continue.

---

## Supported Languages

- **App interface:** English and Portuguese (Brazil).
- **Generated patch installers:** English, Portuguese (Brazil), Spanish, French, German, Italian, Russian, Japanese, and Korean.
- **Translation targets:** 36 built-in languages, plus any custom language you type in.

---

## What's New in v1.1.0

- **Real-Time MCP Status Checker:** See which AI client is connected and its last activity, in the sidebar and in **Settings → MCP**.
- **1-Click MCP Auto-Installer:** Set up or remove the MCP server in **Claude Code**, **Claude Desktop**, **OpenAI Codex CLI**, **Cursor**, **Windsurf**, **Google Antigravity**, and **Gemini CLI**.
- **AgentRouter & TokenRouter:** Two new gateways in the **AI Translation** tab, with model lookup for your account.
- **Obfuscated Kirikiri/KAG Scripts:** `.ks` and `.scn` text files with the engine's native obfuscation are decoded automatically.
- **Easier API Key Setup:** Direct links to create a key (including **Google AI Studio** for Gemini) and a **Test connection** button for every provider.
- **Credits:** New button next to the app name with the creator, testers, and contributors.

See the [v1.1.0 release notes](https://github.com/ZxyKue/KentsuStudio/releases/tag/v1.1.0) for the full list, including fixes.

---

## Key Features

### Smart Multi-Engine Extraction
- Native support for **Ren'Py** (including custom `.rpa` and `.rpyc` archives), **RPG Maker**, **Kirikiri** (including natively obfuscated `.ks` scripts), and **Artemis**.
- Automatic source language detection based on actual script content, separating dialogues, menus, and UI strings.

### AI & MCP-Assisted Translation
- **AI Providers:** Built-in support for **DeepSeek**, **Google Gemini**, **AgentRouter**, and **TokenRouter** with temperature controls, custom style prompts, and upfront cost estimation.
- **Sliding Context Window:** Feeds previous dialogue lines from the current scene to preserve gender agreement, character voice, and continuity across batches.
- **Model Lookup:** Fetch the models available to your account, with live pricing for AgentRouter and TokenRouter.
- **Free Translators:** Zero-API-key translation providers with automatic tag and glossary protection, plus a built-in connection test.
- **Built-in MCP Server:** Compatible with **Claude Code**, **OpenAI Codex CLI**, **Cursor**, **Windsurf**, **Google Antigravity**, **Gemini CLI**, and other Model Context Protocol clients—allowing your favorite AI assistant to read, review, and translate projects directly with granular permission controls.
- **1-Click MCP Setup & Live Status:** Install or remove the server from **Settings → MCP** (other MCP servers are preserved and a `.kentsu.bak` backup is kept), see connected clients in real time, and test the bridge with one click.

### Editor, Review & Quality Audit
- **Editor & Live Preview:** Real-time dialogue box line-wrapping preview and fast keyboard shortcuts.
- **Glossary & Translation Memory:** Batch import for character names, terms, and gender notes to ensure consistency across the entire script.
- **Full Quality Audit:** Automated checks for broken tags, residual CJK characters, untranslated or truncated lines, and UI button text overflow.
- **Graphic Assets Inspector:** Built-in viewer and extractor for `GUI` assets with spoiler protection warnings.

### Visual Patch Installer Builder
- Create custom standalone patch installers featuring 4 HUD layouts, full color customization, static or animated wallpapers (GIF/video), background music (BGM), YouTube trailer previews, and social/credit links.

### Experience & Customization
- Interface available in **English** and **Portuguese (Brazil)**.
- Support for translating projects into any target language.
- **Noir Dark**, **Editorial Light**, and **System Auto** themes synced with Windows.
- Optional **Discord Rich Presence** integration with privacy controls.

---

## Quick Start

1. Launch **`KentsuStudio.exe`** and select your preferred interface language on first run.
2. In the **Projects** tab, click **New Project**, select the game's root folder, confirm the detected source language, and click **Extract Texts**.
3. Add character names and gender notes in the **Glossary & TM** tab.
4. Translate dialogues in the **AI Translation** tab (or install the MCP server in your AI client via **Settings → MCP**, then restart that client).
5. Review lines in **Editor & Preview**, run the audit in **Export & Build**, and generate your final patch or custom installer.

---

## Future Updates (Roadmap)

- **Team Collaboration:** Dedicated support for manual team translation workflows alongside AI-assisted localization.
- **More Engines:** Expanded compatibility for additional visual novel and narrative game engines.
- **More Languages:** Support for additional app interface languages beyond English and Portuguese (Brazil).
- **More Features:** Ongoing workflow improvements, automation, and polish.
