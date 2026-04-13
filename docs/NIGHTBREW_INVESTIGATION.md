# NightBrew — Screenpipe Codebase Investigation Report

> Date: 2026-04-13
> Purpose: Technical investigation to inform NightBrew pipe architecture — a nightly batch job distilling daily screen activity into a structured digest via Claude API.

---

## 1. Search API Specification

### Endpoint

`GET /search` — registered in `crates/screenpipe-engine/src/server.rs:495`

Handler: `crates/screenpipe-engine/src/routes/search.rs:163-434`

### Query Parameters

| Parameter | Type | Default | Notes |
|-----------|------|---------|-------|
| `q` | string? | null | Full-text search via FTS5 |
| `limit` | u32 | 20 | Results per page |
| `offset` | u32 | 0 | Pagination offset |
| `content_type` | enum | `all` | `all`, `ocr`, `audio`, `accessibility`, `input`, `memory` |
| `start_time` | DateTime? | null | ISO 8601 or relative (`16h ago`, `2d ago`, `now`) |
| `end_time` | DateTime? | null | Same format as start_time |
| `app_name` | string? | null | Partial match (LIKE) |
| `window_name` | string? | null | Partial match (LIKE) |
| `frame_name` | string? | null | Partial match (LIKE) |
| `include_frames` | bool | false | Base64 PNG in response |
| `min_length` | usize? | null | Min text length (chars) |
| `max_length` | usize? | null | Max text length (chars) |
| `speaker_ids` | Vec<i64>? | null | Comma-separated |
| `speaker_name` | string? | null | Case-insensitive partial match |
| `focused` | bool? | null | Window focus state (forces content_type=OCR) |
| `browser_url` | string? | null | Partial match (forces content_type=OCR) |
| `max_content_length` | usize? | null | Middle-truncation strategy |
| `device_name` | string? | null | Partial match |
| `machine_id` | string? | null | UUID for multi-device |

Time format parsing: `crates/screenpipe-engine/src/routes/time.rs:10-84`

### Response Format

Defined in `crates/screenpipe-engine/src/routes/content.rs:32-138`

```json
{
  "data": [ContentItem...],
  "pagination": { "limit": 20, "offset": 0, "total": 450 },
  "cloud": null
}
```

**ContentItem variants** (tagged union with `type` field):

**OCR** (`content.rs:57-72`):
```json
{
  "type": "OCR",
  "content": {
    "frame_id": 12345, "text": "...", "timestamp": "2024-01-15T10:30:45Z",
    "file_path": "...", "offset_index": 100, "app_name": "Google Chrome",
    "window_name": "Gmail - Inbox", "tags": [], "frame": null,
    "frame_name": "screenshot_001", "browser_url": "https://mail.google.com",
    "focused": true, "device_name": "MacBook Pro"
  }
}
```

**Audio** (`content.rs:74-87`):
```json
{
  "type": "Audio",
  "content": {
    "chunk_id": 789, "transcription": "...", "timestamp": "...",
    "file_path": "...", "offset_index": 50, "tags": [],
    "device_name": "MacBook Pro", "device_type": "Input",
    "speaker": { "id": 1, "name": "Alice", "metadata": "{}" },
    "start_time": 45.5, "end_time": 52.3
  }
}
```

**Input** (`content.rs:104-124`): Keyboard/mouse/clipboard events with `event_type`, `text_content`, `key_code`, `element_role`, `element_name`.

**UI** (`content.rs:89-101`): Accessibility tree text (deprecated).

**Memory** (`content.rs:45-55`): Persistent facts with `importance`, `source`, `tags`.

### Data Volume Estimate

- OCR: 1-5 KB/frame. At 1 FPS = ~86,400 frames/day = **86-430 MB text/day**
- Audio: 0.5-2 KB/chunk (10-30s segments)
- **A full 8-hour day likely exceeds Claude's 200K context window.** Chunking or summarization required.
- Recommendation: Use `max_content_length` truncation + `limit` pagination, or pre-aggregate via `/activity-summary`.

### Performance Notes

- 30-second query timeout (`search.rs:199`)
- Cache: 1000 results, 60s TTL (`server.rs:448`)
- Heavy OCR searches limited to 2 concurrent (`db.rs:709`)
- Screenpipe's own app data auto-filtered from results (`search.rs:254-268`)

### Filtering Capabilities

- `app_name` / `window_name`: Partial match via SQL LIKE (OCR, Accessibility, Input)
- `browser_url` / `focused`: OCR only
- `speaker_ids` / `speaker_name`: Audio only
- Audio **cannot** be filtered by app_name/window_name
- `content_type=all` runs OCR + Audio + Accessibility in parallel, merges by timestamp

---

## 2. Pipe System Architecture

### Manifest Format (pipe.md)

Location: `~/.screenpipe/pipes/<pipe-name>/pipe.md`

Config struct: `crates/screenpipe-core/src/pipes/mod.rs:69-150`

Format: YAML front-matter + Markdown body (body = the pipe's LLM instruction/prompt).

```yaml
---
schedule: "every day at 9am"   # or "manual", "daily", "every 30m", cron
enabled: true
agent: pi                      # default runtime
model: claude-haiku-4-5        # or "auto"
provider: screenpipe           # screenpipe|openai|anthropic|ollama
preset: my-preset              # AI preset from store.bin
timeout: 300                   # seconds (default 5min)
connections: [slack, gmail]    # required integrations
permissions: reader            # reader|writer|admin
trigger:
  events: [meeting_ended]
  custom: ["when I finish a meeting"]
title: "My Pipe"
description: "..."
icon: "📋"
---

[Markdown prompt body — becomes the pipe's instruction to the LLM agent]
```

### Schedule Types

Parsing: `crates/screenpipe-core/src/pipes/mod.rs:3844-3980`

| Format | Example | Notes |
|--------|---------|-------|
| Interval | `every 30m`, `every 2h`, `daily`, `weekly` | |
| Human-readable | `every day at 9am`, `every monday at 6pm` | Auto-converts local→UTC |
| Cron (5-7 field) | `0 */2 * * *` | Auto-padded to 7 fields |
| Manual | `manual` | Requires API call or UI trigger |

### Runtime Environment

- **Engine**: Pi Coding Agent (`@mariozechner/pi-coding-agent@0.60.0`) — runs via Bun
- **Executor**: `crates/screenpipe-core/src/agents/pi.rs:1-520`
- **Process isolation**: Subprocess with PID tracking (`~/.screenpipe/pipes/<name>/.pid`)
- **Skills available**: `screenpipe-api` (13+ endpoints) and `screenpipe-cli` (pipe management)
- **Extensions**: orphan-guard.ts, context-pruning.ts, screenpipe-permissions.ts
- **Env vars**: `SCREENPIPE_PIPE_PERMISSIONS` (JSON), `SCREENPIPE_API_TOKEN`

### Pipe Lifecycle

1. **Install**: `POST /pipes/install` — from URL, local path, or store slug
2. **Schedule**: Background scheduler tick every ~30-60s evaluates cron/interval
3. **Execute**: Spawn Pi agent subprocess with pipe prompt + system context
4. **Log**: Record to `pipe_executions` table (stdout, stderr, exit_code, duration_ms)
5. **Stop**: `POST /pipes/<name>/stop` — SIGTERM via PID

### IPC: How Pipes Call Screenpipe

**HTTP REST to localhost**: `http://localhost:3030` (configurable port)

Key endpoints available to pipes:
- `GET /search` — full-text search
- `GET /activity-summary` — high-level app/window/text summary
- `GET /elements` — lightweight UI element search
- `GET /frames/{id}` — screenshot PNG
- `POST /raw_sql` — direct SQLite access (requires LIMIT)
- `GET /connections/{id}` — integration credentials
- `GET /meetings` — meeting data
- `GET /memories` / `POST /memories` — persistent knowledge store
- `POST http://localhost:11435/notify` — desktop notifications (Tauri sidecar, port 11435)

### Pipe Store & Distribution

Registry: `https://screenpi.pe/api/pipes/store`

Code: `crates/screenpipe-engine/src/routes/pipe_store.rs:1-520`

- `POST /pipes/store/publish` — publish (auth required)
- `POST /pipes/store/install` — install by slug
- Updates preserve user's enabled/schedule/preset settings

---

## 3. Accessibility-First Text Extraction

### macOS AX Integration

Code: `crates/screenpipe-a11y/src/platform/macos.rs:20-112`

- Uses `cidre` crate (native macOS Accessibility API bindings)
- `ax::UiElement::sys_wide()` → `focused_app()` → recursive tree walk
- All AX queries serialized via mutex (concurrent calls cause SIGABRT)
- Permissions: `ax::is_process_trusted_with_prompt(true)`

### Data Structure: AccessibilityTreeNode

Defined in `crates/screenpipe-a11y/src/tree/mod.rs:38-98`:

```
role, text, depth, bounds (normalized 0-1), automation_id, class_name,
value, help_text, url, placeholder, role_description, subrole,
is_enabled, is_focused, is_selected, is_expanded, is_password, children[]
```

### OCR Fallback Logic

Decision: `crates/screenpipe-engine/src/paired_capture.rs:110-249`

OCR runs when:
1. **App prefers OCR**: Terminal emulators (wezterm, alacritty, kitty, hyper, warp)
2. **No accessibility text**: tree_snapshot is None or empty
3. **Thin a11y content**: Tree returned text but mostly UI chrome

### Thin Detection Heuristic (`paired_capture.rs:429-526`)

- **Known canvas apps** by title: Google Docs/Sheets/Slides, Figma, Excalidraw, Miro, Canva, tldraw
- **Known canvas apps** by URL: docs.google.com, figma.com, etc.
- **Meeting/video apps**: Zoom, Teams, Slack, WebEx, Discord, Google Meet, etc. (20+ apps)
- **Content density**: Total text < 100 chars OR content ratio < 30% → thin

### Text Source Field

Database column `frames.text_source` (migration: `20260220000000_event_driven_capture.sql:9-30`):
- `"accessibility"` — a11y tree used
- `"ocr"` — fallback OCR
- `"hybrid"` — both ran (thin a11y supplemented by OCR)

### Coverage Gaps

- Canvas-rendered apps (Google Docs, Figma, Miro) — a11y only captures chrome
- Terminal emulators — raw buffer without formatting
- Meeting apps — main content is GPU-rendered video
- Games, WebGL, custom rendering frameworks
- Linux AT-SPI2 requires explicit enablement

---

## 4. Privacy & Filtering

### Deny-Apps / Deny-Windows

Config: `crates/screenpipe-config/src/recording.rs:127-133`

```rust
ignored_windows: Vec<String>,      // Window titles to exclude
included_windows: Vec<String>,     // Whitelist (empty = capture all)
ignored_urls: Vec<String>,
ignore_incognito_windows: bool,
pause_on_drm_content: bool,
```

- **Matching**: Case-insensitive substring (NOT regex, NOT exact match)
- **Applied at**: CAPTURE TIME — frames rejected before DB insertion
- URL filtering: Domain-level matching with subdomain support
- Built-in ignores: "loginwindow", "logonui" (lock screen)

Implementation: `crates/screenpipe-screen/src/capture_screenshot_by_window.rs:222-382`

### PII Removal

Code: `crates/screenpipe-core/src/pii_removal.rs`

- **Method**: 27 regex patterns via `RegexSet` (fast-path DFA, slow-path individual replacement)
- **Applied at**: CAPTURE TIME — redacted before DB insertion, PII never stored
- **Redaction format**: `[CREDIT_CARD]`, `[SSN]`, `[EMAIL]`, etc.

**Entity types**: Credit cards, SSN, email, phone, IP addresses, JWT tokens, SSH/RSA/PGP private keys, DB connection strings, API keys (Stripe, Supabase, Slack, Discord, GitLab, NPM, AWS, Azure, GCP, GitHub, OpenAI, Anthropic), IBAN, seed phrases, 2FA backup codes, passwords.

### Data Storage

- **Database**: SQLite at `~/.screenpipe/data/screenpipe.db`
- **Core tables**: `frames`, `ocr_text`, `accessibility_data`, `audio_chunks`, `audio_transcriptions`, `ui_events`, `elements`, `speaker`, `memories`
- **Full-text search**: FTS5 index on `frames.full_text` (consolidated a11y + OCR text)
- **Snapshots**: JPEG on disk (max 1920px default)
- **WAL mode**, NORMAL sync, incremental vacuum

### Data Retention

Code: `crates/screenpipe-engine/src/retention.rs`

- **Disabled by default** — data kept indefinitely
- API: `POST /retention/configure`, `GET /retention/status`, `POST /retention/run`
- Batch deletion by time range (1-hour batches), orphan cleanup, disk reclamation
- Background loop every 5 minutes when enabled

---

## 5. Existing Digest/Summary Pipes (Prior Art)

### Existing Pipes

All in `crates/screenpipe-core/assets/pipes/`:

| Pipe | Schedule | Purpose |
|------|----------|---------|
| **day-recap** | manual | Daily accomplishments, key moments, unfinished work |
| **meeting-summary** | manual | Meeting takeaways & action items |
| **ai-prompt-journal** | every 1h | Capture prompts sent to AI tools |
| **ai-habits** | manual | AI tool usage pattern analysis |
| **standup-update** | manual | Yesterday/Today/Blockers format |
| **time-breakdown** | manual | App usage analytics & productivity score |
| **video-export** | manual | Export video clips |

### Community Patterns

**Data querying** (best → fallback):
1. `/activity-summary` — high-level overview (fastest for digests)
2. `/search` with filters — targeted full-text search
3. `/elements` — UI structure queries
4. `POST /raw_sql` — direct SQL for complex aggregations

**API key management**: Via `connections` system (`~/.screenpipe/connections.json`). 40+ integrations supported. Pipes declare `connections: [slack]` in manifest; credentials fetched at runtime via `GET /connections/<id>`.

**Notifications**: Desktop via `POST http://localhost:11435/notify` (supports markdown, action buttons, deeplinks). External via connection credentials (Slack webhook, email, etc.).

**Deduplication**: Group identical text by first 80 chars + window_name; check existing output files before appending.

---

## 6. NightBrew Architecture Implications

### Critical Findings

1. **Data volume requires chunking**: A full 8-hour day at 1 FPS produces 86-430 MB of text. This far exceeds Claude's 200K context window (~150K words). Strategy:
   - Use `/activity-summary` for the high-level overview
   - Use `/search` with `max_content_length` truncation for detailed sections
   - Process in time-windowed chunks (e.g., 1-hour blocks)
   - Use `content_type=ocr` and `content_type=audio` separately

2. **Scheduling is native**: `schedule: every day at 9am` works out of the box with automatic local→UTC conversion.

3. **No custom code needed**: Pipes are markdown prompts executed by the Pi agent. NightBrew is a `pipe.md` file, not a codebase.

4. **Notification delivery**: Desktop notifications + Slack/email via connections system.

5. **Privacy-safe by default**: PII removal at capture time means the digest never sees raw PII. Deny-lists prevent capture of sensitive apps entirely.

6. **Existing patterns to follow**: `day-recap` pipe is the closest prior art. Copy its query strategy and output format.

### Recommended Query Strategy for NightBrew

```
1. GET /activity-summary?start_time=16h+ago&end_time=now
   → App usage overview, top windows, key texts

2. GET /search?content_type=ocr&start_time=16h+ago&end_time=now&limit=100&max_content_length=500
   → Screen text samples (truncated)

3. GET /search?content_type=audio&start_time=16h+ago&end_time=now&limit=50
   → Meeting/conversation transcripts

4. GET /memories?start_time=16h+ago&end_time=now
   → High-signal facts/decisions captured during the day
```

### Gaps & Concerns

- **No built-in email delivery**: Would need Slack webhook or external email API via connections
- **Query timeout (30s)**: Large time ranges with no filters may timeout. Always provide time bounds.
- **Audio lacks app filtering**: Cannot filter audio by app_name — all audio in time range is returned
- **Pi agent model limits**: Default timeout 5min; set `timeout: 600` for complex digests
- **FTS5 query sanitization**: Complex search queries may be altered by the sanitizer
