<div align="center">

# Ringo SketchUp MCP

**English** · [中文](README.zh-CN.md)

**Bring AI into SketchUp: inspect models, build geometry, edit safely, and verify visually.**

A local stdio MCP bridge connecting desktop SketchUp with MCP agents — generic, safe, and undoable.

[![CI](https://github.com/Ringophilia/Ringo-Sketchup-MCP/actions/workflows/check.yml/badge.svg)](https://github.com/Ringophilia/Ringo-Sketchup-MCP/actions/workflows/check.yml)
[![Version](https://img.shields.io/badge/version-2.0.0-2f81f7)](CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Node](https://img.shields.io/badge/node-22%20%7C%2024-5fa04e?logo=node.js&logoColor=white)](https://nodejs.org/)
[![SketchUp](https://img.shields.io/badge/SketchUp-Desktop-005f9e)](docs/compatibility.md)
[![MCP](https://img.shields.io/badge/MCP-stdio-8a63d2)](https://modelcontextprotocol.io/)

[Quick Start](#-quick-start) · [Connect Your Agent](#-connect-your-agent) · [Tools](#-tools-prompts--resources) · [Multi-Instance](#-driving-multiple-sketchup-instances) · [Security](#-security--runtime-boundaries) · [FAQ](#-faq)

</div>

---

![Ringo SketchUp MCP Demo](docs/assets/demo.gif)

> 💬 *"Check the active SketchUp model first. Build a 1200 × 600 × 30 mm tabletop at Z = 720 mm, add four 40 × 40 mm legs with clear names, then frame the camera and show me the view."*
>
> From one prompt, the agent calls `model_get_info` → `entity_create_box` ×5 → `camera_set` → `view_capture`, builds the table in SketchUp, and brings the rendered PNG back into the chat.

## ✨ Highlights

<table>
<tr>
<td width="50%" valign="top">

### 🧩 Generic Typed Tools
37 typed tools covering queries, geometry creation, transforms, materials, tags, cameras, scenes, snapshots, and export. Tables, buildings, and mechanical parts share one API — no model-specific server hacks.

</td>
<td width="50%" valign="top">

### 👀 Visual Verification
`view_capture` requires no file path and returns a PNG directly as MCP image content so the agent can inspect and refine its own work.

</td>
</tr>
<tr>
<td valign="top">

### ↩️ Everything Is Undoable
Every write executes inside a readable SketchUp Undo transaction (`MCP: Create Box`, etc.). `batch_run` groups up to 100 steps into one atomic undo operation with step-level progress streaming, rolling back completely if any step fails.

</td>
<td valign="top">

### 🎯 Reference & Context Guards
`persistent_id`, full instance paths, model session IDs, and `active_path` guards protect every edit. Ambiguous shared-component IDs and locked ancestors are rejected before mutating.

</td>
</tr>
<tr>
<td valign="top">

### 🔒 Secure by Default
Listens only on `127.0.0.1` and authenticates every request with a random token. Arbitrary Ruby execution is disabled by default; logs never record tokens, parameters, or code.

</td>
<td valign="top">

### 🪟 Multi-Instance Isolation
Assign each SketchUp window its own profile (port, token, config file, and generated MCP server name) so multiple projects can be driven by AI simultaneously without interfering with each other.

</td>
</tr>
</table>

## 🏗 Architecture

```mermaid
flowchart LR
    A["🤖 MCP Agent<br/>ChatGPT · Codex · Claude<br/>Cursor · VS Code"]
    B["⚙️ Node.js MCP Server<br/>Zod Validation · Model Guard<br/>Images · Prompts · Resources"]
    C["💎 SketchUp Ruby Extension<br/>Time-Budgeted UI Queue<br/>Undo · Progress · Refs"]
    D[("🏠 SketchUp Model")]
    A -- "stdio · MCP" --> B
    B -- "TCP 127.0.0.1<br/>JSON-RPC + token" --> C
    C --> D
```

- **Node layer**: Implements standard MCP over stdio, validates parameters with Zod v4, tracks the active model session, streams progress notifications, converts captures into MCP images, and exposes Prompts and Resources.
- **Ruby layer**: Runs inside desktop SketchUp using non-blocking loopback I/O, drains queued tasks on a 30 ms UI tick budget, and wraps every write in an Undo transaction.
- Both layers communicate over authenticated loopback JSON-RPC; major protocol versions evolve independently while minor differences are negotiated via capabilities.

## 📋 Requirements

| Component | Requirement |
|---|---|
| SketchUp | Desktop edition, 2021+ recommended (Web / iPad editions are not supported) |
| OS | Windows ✅ verified live on SketchUp 26.2.243<br/>macOS 🧪 shared Ruby implementation, path tests & CI; **physical macOS host acceptance pending** |
| Node.js | [22 or 24 LTS](https://nodejs.org/) |
| MCP Client | Any stdio MCP client |

## 🚀 Quick Start

**1. Prepare SketchUp & Node.js**: Install desktop SketchUp and Node.js 22/24, and **launch SketchUp once** so its user Plugins directory is created.

**2. One-step setup (via `npx` once published, or from a local clone)**

```sh
# Option A: zero-clone setup (available once published to npm)
npx @ringo/sketchup-mcp setup

# Option B: clone and install locally
git clone https://github.com/Ringophilia/Ringo-Sketchup-MCP.git
cd Ringo-Sketchup-MCP
npm run setup
```

> On Windows you can also double-click `setup.cmd`; on macOS run `sh setup.command`.

The installer installs dependencies, builds the server (when running from source), backs up any previous extension files, installs the Ruby extension, and generates credential-free client configuration snippets. Arbitrary Ruby execution remains **off** by default — normal modeling and image capture do not need it.

**3. Restart SketchUp, connect your agent, and run doctor**

```sh
npx @ringo/sketchup-mcp doctor   # or: npm run doctor
```

`doctor` checks the build, configuration, extension files, live bridge connection, and version match, suggesting next steps if anything fails.

**4. Send your first prompt**

> Using sketchup MCP, call `model_get_info` to check the current model, then call `view_capture` to inspect the viewport.

If you see a screenshot back in the chat, everything is ready 🎉. See the [Prompt Library](docs/prompts.md) and [Usage Guide](docs/usage.md) for more examples.

## 🔌 Connect Your Agent

`npm run setup` (or `npm run config:agents`) generates configuration snippets under `.agent-config/` (source checkout) or your persistent config directory (`npx` mode). Snippets use **absolute paths** (spaces and Unicode characters are supported) and **contain no tokens**.

| Generated File | Supported Clients |
|---|---|
| `codex.toml` | ChatGPT Desktop, Codex CLI, Codex IDE extension |
| `mcp.json` | Claude Desktop, Claude Code, Cursor, and other `mcpServers` clients |
| `vscode.json` | VS Code / GitHub Copilot |

<details>
<summary><b>Example snippet (mcp.json)</b></summary>

```json
{
  "mcpServers": {
    "sketchup": {
      "command": "npx",
      "args": ["-y", "@ringo/sketchup-mcp"],
      "env": {
        "SKETCHUP_MCP_CONFIG": "/absolute/path/to/RingoSketchUpMCP/config.json"
      }
    }
  }
}
```

Or when running from a local source build:

```json
{
  "mcpServers": {
    "sketchup": {
      "command": "/absolute/path/to/node",
      "args": ["/absolute/path/to/Ringo-Sketchup-MCP/dist/mcp-server.js"]
    }
  }
}
```

</details>

See [docs/agents.md](docs/agents.md) for client-specific import instructions and desktop vs. cloud agent boundaries.

> **Listing tools ≠ connected to SketchUp.** The Node server has handshaken with SketchUp only when `bridge_status` succeeds.

## 🧰 Tools, Prompts & Resources

| Category | Capabilities |
|---|---|
| 🩺 Status & Model | `bridge_status` · `model_get_info` · `model_stats` |
| 🔍 Query & Selection | `entity_list` · `entity_inspect` · `selection_get` · `selection_set` |
| 🧱 Geometry | `entity_create_box` · `entity_create_cylinder` · `entity_create_mesh` · `entity_extrude` |
| ✏️ Editing | `entity_transform` · `entity_update` · `entity_delete` · `entity_duplicate` · `entity_group` · `entity_make_unique` |
| 🎨 Materials & Tags | `entity_set_material` · `materials_list` · `materials_set` · `tags_list` · `tags_set` |
| 🎥 Camera & Scenes | `camera_get` · `camera_set` · `scenes_list` · `scenes_set` |
| 🔁 Transactions & Diff | `batch_run` · `model_undo` · `model_redo` · `model_snapshot` · `model_diff` |
| 🖼 Views & Files | `view_capture` · `view_export` · `model_save` · `model_export` · `scene_clear` |
| 🧪 Advanced API | `sketchup_run_ruby` (disabled by default; isolated per-call evaluation context) |
| 💡 Prompt & Resources | Prompt `sketchup-modeling-workflow` · Resources `sketchup://model/info`, `sketchup://materials` |

Every tool declares a readable `title` and `outputSchema`, returning `structuredContent` (data, warnings, task ID, execution duration, and queue duration on success; explicit error codes on failure). `view_export` also returns image content when the exported image is 4 MiB or smaller.

<details>
<summary><b>📐 Model Operation Conventions (for Agents and Developers)</b></summary>

<br/>

- **Read before writing**: Call `model_get_info` (or read `sketchup://model/info`) before the first mutation. The server remembers the model session and automatically fills in `model_id` for subsequent writes; re-read after switching models. Context-dependent operations such as create, select, and group also check `active_path`.
- **Units**: Inputs and outputs default to millimeters. `entity_create_cylinder` accepts unit-aware `radius` / `height` (`radius_mm` / `height_mm` are kept as deprecated millimeter aliases and cannot be mixed with the new fields). Creation and incremental transforms use parent coordinates; returned `transform` is a column-major world matrix with translation in the requested unit. `matrix` replaces the local transform — do not pass a world matrix directly.
- **Nesting & shared components**: Nested entities use full `path` references; `parent: {path: [...]}` targets a container for creation. Shared components can have multiple paths for the same ID, in which case an explicit path is required. Editing a shared definition affects all instances; to edit one instance independently, call `entity_make_unique` on the ancestor first, then re-query.
- **Batches**: `batch_run` reuses single-tool validation and defaults. All steps run in one Undo transaction and roll back completely if any step fails.
- **Large-model pagination & limits**: `entity_list` returns after collecting one page; `total_exact: false` means `total` is only a lower bound, so keep paging with `next_offset`. Pass `include_total: true` when an exact total is needed; `truncated: true` is returned if scan limits or the ~500 ms traversal budget is hit. `selection_get`, `materials_list`, and `tags_list` also support `limit` / `offset` pagination with `next_offset`; `model_diff` bounds each category by `limit` (default 500) and reports `counts` and `truncated`.
- **Overwrite protection**: Saving and exporting do not overwrite existing files by default; pass `overwrite: true` explicitly when needed.

See the [Usage Guide](docs/usage.md) for more examples.

</details>

## 🪟 Driving Multiple SketchUp Instances

Each profile gets its own port, token, config file, and MCP server name so two SketchUp windows never fight over port `9876`.

```sh
npm run setup -- --profile project-a --name "Project A" --port 9876
npm run setup -- --profile project-b --name "Project B" --port 9877
```

1. Merge the generated server entries from `.agent-config/project-a/` and `.agent-config/project-b/` into your MCP client configuration (`sketchup-project-a` and `sketchup-project-b`).
2. In each SketchUp window, open **Extensions → Ringo SketchUp MCP → Select Profile** (persisted in SketchUp preferences across restarts), or enable **Auto-Select Free Profile on Conflict** in the same menu to pick a free profile automatically and show the active port/instance in the status bar.
3. Have your LLM call `bridge_status` on the target server before editing to verify `data.instance.profile_id` and `profile_name`.

> A profile ID is simply your own routing label. `model_id`, entity paths, and snapshots are not interchangeable across servers, and the bridge never guesses the target from whichever window is in the foreground. Duplicate ports are rejected during setup.

## 🔒 Security & Runtime Boundaries

| Aspect | Design |
|---|---|
| Network | Listens only on `127.0.0.1`; the internal TCP port is not an HTTP endpoint |
| Authentication | Handshake and every request verify a random token (at least 32 characters); client configs never include tokens |
| Resource Limits | Max 16 clients, 128 queued jobs, 4 MiB per frame |
| Queue Guards | Expired or cancelled tasks are skipped; tasks are rejected if the model or edit context changes while queued; cancellations are isolated per client |
| Ruby Execution | Disabled by default; when enabled, runs with local user permissions and **should only be exposed to trusted local clients** |
| Logging | Never logs tokens, full parameters, or Ruby code |

> ⚠️ **A timeout does not guarantee the operation did not run.** The bridge never replays writes after a disconnect. If a timeout occurs, inspect recent tasks in `bridge_status` and check the active model before retrying. Running Ruby scripts cannot be forcibly aborted safely — avoid submitting scripts that may loop infinitely.

Snapshots record container and root entity metadata only (up to 10,000 items, keeping the latest 10 snapshots) without per-vertex geometry diffing.

## ⚙️ Configuration

| Platform | Default Config File |
|---|---|
| Windows | `%APPDATA%/RingoSketchUpMCP/config.json` |
| macOS | `~/Library/Application Support/RingoSketchUpMCP/config.json` |
| Custom | Set via the `SKETCHUP_MCP_CONFIG` environment variable |

Override settings with environment variables: `SKETCHUP_PORT`, `SKETCHUP_TOKEN`, `SKETCHUP_TIMEOUT_MS`, `SKETCHUP_ENABLE_RUBY_EVAL`. The Node request timeout can also be set via `timeout_ms` in the config file (in milliseconds, range 100–600000, default 60000); environment variables take precedence.

> Mac apps launched from Finder usually do not inherit shell environment variables — using the default config file is recommended.

<details>
<summary><b>More Setup, Upgrade & Repair Options</b></summary>

```sh
npm run setup -- --year 2026                 # Target a specific SketchUp version (defaults to latest)
npm run setup -- --plugins "/custom/Plugins" # Custom Plugins directory
npm run setup -- --dry-run                   # Preview setup plan without modifying files
npm run setup -- --enable-ruby               # Enable full Ruby API (requires SketchUp restart)
```

- Upgrades back up the entire previous extension (loader and implementation directory) and roll back automatically if installation fails. Backups are stored under `backups/` in your config directory and printed when setup finishes.
- After moving the repository or upgrading Node, re-run `npm run config:agents` and update your client configuration.
- Existing dev setups can also run steps individually: `npm ci` → `npm run build` → `npm run install:extension` → `npm run config:agents`.

```sh
npm run doctor                       # Full diagnostic check
npm run doctor -- --json             # Machine-readable output
npm run doctor -- --offline          # Checks installed files only (does not prove live connection)
npm run doctor -- --profile project-a
```

Users who installed an RBZ manually through Extension Manager do not have an install receipt; pass `--plugins PATH` to specify where `doctor` should inspect.

</details>

## ❓ FAQ

| Symptom | Resolution |
|---|---|
| First mutation asks to read the model | Call `model_get_info` to confirm the title and path before continuing |
| `-32007` Model or edit context changed | Re-read `model_get_info` and re-confirm the target |
| `-32008` Stale or ambiguous reference | Query full paths with `entity_list` instead of guessing IDs |
| `-32003` Timeout or cancelled | Check `bridge_status` and the actual model; execution outcome may be unknown |
| `-32005` Result or query too large | Narrow the parent `path`, reduce `max_depth`, or lower image resolution |
| Tools listed, but SketchUp not connected | Open a desktop model, confirm the extension is enabled, and run `npm run doctor` |
| `doctor` reports version mismatch | Run `npm run setup`, then restart SketchUp |
| `doctor` reports authentication failure | Ensure both sides use the same config directory, keep the original token, and restart both |

For the full troubleshooting table, see [Usage Guide · Common Errors](docs/usage.md#常见错误).

## 🧪 Development & Verification

```sh
npm run check            # tsc --noEmit + Biome lint + tsc build + Node tests
npm run lint             # TypeScript type-check + Biome lint check
npm run format           # Format bin/src/test/scripts with Biome
npm run test:coverage    # Node tests with coverage report
npm run check:ruby       # Ruby syntax check (supports RUBY env override)
npm run test:ruby        # Ruby contract tests (minitest; COVERAGE=1 for SimpleCov)
npm run package:rbz      # Package release/ringo-sketchup-mcp-<version>.rbz + .sha256
```

<details>
<summary><b>Live SketchUp Regression Scripts (require running SketchUp and a disposable test model)</b></summary>

```sh
npm run test:live          # General modeling operations
npm run test:references    # Nesting, shared components, locks, edit context switches
npm run test:performance   # 5,000-instance large model benchmark
node scripts/security-test.mjs
```

These scripts require the root edit context and Ruby evaluation enabled. They create and clean up QA entities, though they will affect Undo history and the model's dirty state.

</details>

CI covers **Windows / macOS / Linux × Node 22 / 24** and **Ruby 2.7 / 3.2 / 3.3** syntax and behavioral tests, without running the graphical SketchUp host. The RBZ extension works on both Windows and macOS; the Node server is still required.

## 📚 Documentation

| Document | Contents |
|---|---|
| [Prompt Library](docs/prompts.md) | Copy-pasteable bilingual modeling, batch, pagination, and multi-instance prompts |
| [Usage Guide](docs/usage.md) | Modeling examples, coordinates & nesting, batching, large-model queries, error handling |
| [Agent Setup](docs/agents.md) | Client configuration guides & desktop vs. cloud boundaries |
| [Compatibility](docs/compatibility.md) | Protocol negotiation, capability fallbacks, macOS notes |
| [Validation Notes](docs/validation.md) | First-hand test & live SketchUp regression evidence |
| [Publishing & Signing](docs/publishing.md) | npm publishing, tag releases, Trimble RBZ signing |
| [Improvement Plan](docs/improvement-plan.md) | Known findings and roadmap status |
| [Changelog](CHANGELOG.md) | Release history |

## 🤝 Contributing

Issues, documentation improvements, and Pull Requests are welcome — please read the [Contributing Guide](CONTRIBUTING.md) first. If you discover a security issue, report it privately via [Security Policy](SECURITY.md) rather than opening a public issue.

Project principles: **keep tools generic**; **loopback-only transport**; **mandatory authentication**; **explicit opt-in for Ruby evaluation**.

## 📄 License

[MIT License](LICENSE): free for personal and commercial use; preserve the license and copyright notice when redistributing.

<div align="center">
<sub>Made with ☕ for designers who'd rather describe than click.</sub>
</div>
