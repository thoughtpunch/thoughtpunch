# Hi, I'm Dan Barrett (`@thoughtpunch`)

*People | Process | Technology: In that order* · [aligned.team](https://aligned.team)

---

## Featured Projects

### [**thoughtpunch/murmurs**](https://github.com/thoughtpunch/murmurs)

<p align="center">
  <a href="https://github.com/thoughtpunch/murmurs">
    <img src="https://raw.githubusercontent.com/thoughtpunch/murmurs/main/assets/header.png" alt="murmurs — Read, search, and export Apple Voice Memos and their on-device transcripts" width="100%" />
  </a>
</p>

Unofficial, read-only macOS Python library, CLI (`murmurs`), Agent Skill, slash commands, and **Model Context Protocol (MCP)** server connecting **Claude Code**, **OpenAI Codex**, and **Antigravity (AGY)** to your Apple Voice Memos and their built-in on-device transcripts *(independent community project; not affiliated with Apple Inc.)*.

- **Zero-Dependency Core + Pure Box-Seeking:** Python 3.10+ stdlib only; opens `CloudRecordings.db` via read-only SQLite Online Backup snapshots (excluding Recently Deleted by default), extracts `.m4a` (`tsrp`) and `.qta` (QuickTime `meta → keys/ilst/data`) transcripts without loading audio streams
- **SQLite FTS5 Search + Multi-Format Export:** Single-snapshot `0600`/`0700` local SQLite FTS5 cache for sub-millisecond search, plus incremental export & `show` in JSON, Markdown (YAML frontmatter), WebVTT (`.vtt`), and SubRip (`.srt`)
- **Full Read-Only MCP + Cross-Client Workflows:** 5 read-only annotated tools, `murmurs://status` resource, 4 native MCP prompts, 4 slash commands (`/voice-memos`, `/memo-summary`, `/memo-search`, `/memo-actions`), `murmurs doctor`, and 100% statement & branch test coverage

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

### [**thoughtpunch/solar-monitor**](https://github.com/thoughtpunch/solar-monitor)

<p align="center">
  <a href="https://github.com/thoughtpunch/solar-monitor">
    <img src="https://raw.githubusercontent.com/thoughtpunch/solar-monitor/main/docs/assets/header.png" alt="Solar Monitor — Universal Home Solar & Battery Intelligence for AI & MCP" width="100%" />
  </a>
</p>

Universal, AI-ready home solar & battery monitoring platform and **Model Context Protocol (MCP)** server connecting **Claude Code**, **OpenAI Codex**, and **Antigravity (AGY)** directly to home solar ecosystems.

- **Top 5 Solar Ecosystems + Simulator:** Sol-Ark, Enphase, SolarEdge, Tesla Powerwall, Fronius, and a zero-config Demo simulator
- **Full MCP Server:** 16 tools, 5 resources, 4 prompts, stdio & Streamable HTTP transports, dry-run-first safety + host opt-in control gate
- **Intelligence & Ops:** Weather-aware hourly-profile overnight battery depletion forecasting, what-if capacity simulations, historical outage postmortems, multi-channel alerts, and a local Vue 3 dashboard

---

## More Open-Source AI & MCP Projects

| Project | Description |
|---------|-------------|
| [**postscanmail**](https://github.com/thoughtpunch/postscanmail) | Unofficial CLI, local OCR archive, 5-destination storage, Draft 2020-12 JSON Schemas, SQLite FTS5 search & MCP server for PostScan Mail |
| [**solar-monitor**](https://github.com/thoughtpunch/solar-monitor) | Universal home solar & battery monitoring platform + MCP server (Sol-Ark, Enphase, SolarEdge, Tesla Powerwall, Fronius) |
| [**claudetube**](https://github.com/thoughtpunch/claudetube) | Timestamped transcripts and frames for your AI assistant |
| [**murmurs**](https://github.com/thoughtpunch/murmurs) | Unofficial read-only macOS library, CLI, SQLite FTS5 search, JSON/MD/VTT/SRT export, Agent Skill & MCP server for Apple Voice Memos |
| [**universal_contacts**](https://github.com/thoughtpunch/universal_contacts) | Cross-source contact de-duplication, merge, local SQLite CLI & MCP server |
