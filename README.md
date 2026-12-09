# Hi, I'm Dan Barrett (`@thoughtpunch`)

*People | Process | Technology: In that order* · [aligned.team](https://aligned.team)

---

## Featured Projects

### [**thoughtpunch/solar-monitor**](https://github.com/thoughtpunch/solar-monitor)

<p align="center">
  <a href="https://github.com/thoughtpunch/solar-monitor">
    <img src="https://raw.githubusercontent.com/thoughtpunch/solar-monitor/main/docs/assets/header.png" alt="Solar Monitor — Universal Home Solar & Battery Intelligence for AI & MCP" width="100%" />
  </a>
</p>

Universal, AI-native home solar & battery monitoring platform and **Model Context Protocol (MCP)** server connecting **Claude Code**, **OpenAI Codex**, and **Antigravity (AGY)** directly to cloud and local home solar ecosystems.

- **9 Built-In Adapters (Cloud + Direct Local Protocols):** Sol-Ark (MySolArk Cloud w/ auto-SN, BMS temp, MPPT strings & split-phase AC), Enphase, SolarEdge, Tesla Powerwall, Fronius, **SunSpec / Modbus TCP** (with Sol-Ark F1–F64 fault decoding), **Home Assistant**, **MQTT / SolarAssistant**, and a zero-config Demo simulator
- **Install Anywhere (`v0.4.0`):** [PyPI](https://pypi.org/project/solar-monitor/) (`pip install solar-monitor` / `uvx solar-monitor mcp`), Homebrew (`brew install thoughtpunch/tap/solar-monitor`), and multi-arch Docker (`ghcr.io/thoughtpunch/solar-monitor:latest`, `amd64` + `arm64` w/ SLSA provenance)
- **Full MCP Server:** 20 annotated tools, 6 resources, 6 prompts, 9 slash commands, stdio & Streamable HTTP transports (Claude Code, OpenAI Codex, Antigravity, Hermes Agent, Home Assistant native MCP Client), and two-layer dry-run-first inverter control safety (`SOLAR_ALLOW_CONTROL=1`)
- **Solar Intelligence & Ops:** Zero-key Open-Meteo irradiance forecasting, `evcc`-inspired EV/appliance surplus advisor, 24h TOU tariff optimizer, 0–100 automated system diagnostics, overnight battery depletion forecasting, outage postmortems, multi-channel alerts, and an animated SVG live power-flow dashboard

---

### [**thoughtpunch/murmurs**](https://github.com/thoughtpunch/murmurs)

<p align="center">
  <a href="https://github.com/thoughtpunch/murmurs">
    <img src="https://raw.githubusercontent.com/thoughtpunch/murmurs/main/assets/header.png" alt="murmurs — Read, search, and export Apple Voice Memos and their on-device transcripts" width="100%" />
  </a>
</p>

Unofficial, read-only macOS Python library, CLI (`murmurs`), Agent Skill, slash commands, and **Model Context Protocol (MCP)** server connecting **Claude Code**, **OpenAI Codex**, and **Antigravity (AGY)** to your Apple Voice Memos and their built-in on-device transcripts *(independent community project; not affiliated with Apple Inc.)*.

- **Zero-Dependency Core + Pure Box-Seeking:** Python 3.10+ stdlib only; opens `CloudRecordings.db` via read-only SQLite Online Backup snapshots (excluding Recently Deleted by default), extracts `.m4a` (`tsrp`) and `.qta` (QuickTime `meta → keys/ilst/data`) transcripts without loading audio streams
- **SQLite FTS5 Search + Multi-Format Export:** Single-snapshot `0600`/`0700` local SQLite FTS5 cache (`murmurs-index.sqlite`) for sub-millisecond search, plus incremental export & `show` in JSON, Markdown (YAML frontmatter), WebVTT (`.vtt`), and SubRip (`.srt`)
- **Full Read-Only MCP + Cross-Client Workflows:** 5 read-only annotated tools, `murmurs://status` resource, 4 native MCP prompts, 4 slash commands (`/voice-memos`, `/memo-summary`, `/memo-search`, `/memo-actions`), `murmurs doctor`, and 100% statement & branch test coverage

[PyPI (`v0.2.1`)](https://pypi.org/project/murmurs/) · [Homebrew Tap (`brew install thoughtpunch/tap/murmurs`)](https://github.com/thoughtpunch/homebrew-tap) · [Release Notes & Changelog](https://github.com/thoughtpunch/murmurs/blob/main/CHANGELOG.md) · Zero-clone MCP: `uvx --from "murmurs[mcp]" murmurs mcp`

---

### [**thoughtpunch/claudetube**](https://github.com/thoughtpunch/claudetube)

Ask your AI assistant what the presenter changed on screen. ClaudeTube gives it a timestamped transcript and the video frame to inspect. It works with online videos and local recordings, using the model in your MCP client or a provider you configure.

[Quick start](https://github.com/thoughtpunch/claudetube#quick-start) · [Provider setup](https://github.com/thoughtpunch/claudetube/blob/main/documentation/guides/providers.md)

---

### [**thoughtpunch/postscanmail**](https://github.com/thoughtpunch/postscanmail)

<p align="center">
  <a href="https://github.com/thoughtpunch/postscanmail">
    <img src="https://raw.githubusercontent.com/thoughtpunch/postscanmail/main/assets/header.png" alt="postscanmail — Physical mail to local OCR archive, CLI, and MCP server" width="100%" />
  </a>
</p>

Unofficial local-first virtual mailbox archiver, CLI (`psm`), and **Model Context Protocol (MCP)** server connecting **Claude Code**, **OpenAI Codex**, and **Antigravity (AGY)** to your PostScan Mail archive *(independent community project; not affiliated with PostScan Mail)*.

- **Local OCR + RAG Search:** 3-tier text extraction (`pdftotext` → Apple Vision → Tesseract), SQLite + FTS5 whole-item & page-level passage retrieval, plus multimodal scan/envelope page inspection
- **5 Configurable Storage Engines & JSON Schemas:** Store archives via `MAIL_STORAGE_PATH` across `local`/`file://`, `mnt://` (mount-verified NAS/SMB/NFS), `ftp`/`ftps://`, `webdav`/`webdavs://`, and `s3://`, with machine-verified Draft 2020-12 JSON Schemas for physical mail & addresses
- **Full MCP Server + Cross-Client Workflows:** 25 tools, 7 resources, 4 native prompts, slash commands (`.claude/commands/` & `.agents/skills/`), server-side destructive confirmation guards, and 100% offline test coverage

---

## More Open-Source AI & MCP Projects

| Project | Description |
|---------|-------------|
| [**solar-monitor**](https://github.com/thoughtpunch/solar-monitor) | Universal home solar & battery monitoring platform + MCP server (9 cloud & local Modbus/HA/MQTT adapters, 20 MCP tools, EV surplus, TOU & diagnostics) |
| [**postscanmail**](https://github.com/thoughtpunch/postscanmail) | Unofficial CLI, local OCR archive, 5-destination storage, Draft 2020-12 JSON Schemas, SQLite FTS5 search & MCP server for PostScan Mail |
| [**claudetube**](https://github.com/thoughtpunch/claudetube) | Timestamped transcripts and frames for your AI assistant |
| [**murmurs**](https://github.com/thoughtpunch/murmurs) | Unofficial read-only macOS library, CLI, SQLite FTS5 search, JSON/MD/VTT/SRT export, Agent Skill & MCP server for Apple Voice Memos ([PyPI](https://pypi.org/project/murmurs/) · [Homebrew](https://github.com/thoughtpunch/homebrew-tap)) |
| [**universal_contacts**](https://github.com/thoughtpunch/universal_contacts) | Cross-source contact de-duplication, merge, local SQLite CLI & MCP server |
