<div align="center">
  
  <a href="https://2captcha.com/">
    <img src="https://github.com/user-attachments/assets/5cdc25cd-8148-424b-8cef-9349720b1252" alt="2Captcha">
  </a>

<h1>2Captcha MCP: tools for AI agents, web scraping and browser automation</h1>

<p><strong>Web scraping with anti-bot bypass, marketplace parsing to structured JSON, and CAPTCHA solving for AI agents over the Model Context Protocol.</strong></p>
<p>Works with Claude, Cursor, coding agents, and any MCP-compatible client.</p>

<p>
  <strong>Free monthly allowance</strong> — once your 2Captcha account has had its first top-up,
  10,000 credits a month are on us, including up to 200 browser renders.
  <a href="#free-tier-whats-included">What's included</a>
</p>

<p>
  <a href="https://www.npmjs.com/package/@2captcha/mcp"><img alt="npm version" src="https://img.shields.io/npm/v/@2captcha/mcp?logo=npm&amp;color=cb3837"></a>
  <a href="https://www.npmjs.com/package/@2captcha/mcp"><img alt="npm downloads" src="https://img.shields.io/npm/dm/@2captcha/mcp?color=cb3837&amp;label=downloads"></a>
  <a href="https://github.com/2captcha/2captcha-mcp/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/2captcha/2captcha-mcp/actions/workflows/ci.yml/badge.svg"></a>
  <a href="https://registry.modelcontextprotocol.io"><img alt="MCP Registry" src="https://img.shields.io/badge/MCP_Registry-com.2captcha%2Fmcp-1f6feb"></a>
  <img alt="Node" src="https://img.shields.io/node/v/@2captcha/mcp">
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/npm/l/@2captcha/mcp?color=blue"></a>
</p>



<p>
  <a href="#free-tier-whats-included">Free Tier</a> •
  <a href="#quick-start">Quick Start</a> •
  <a href="#install">Install</a> •
  <a href="#tool-selection-groups">Tool Groups</a> •
  <a href="#tools-reference-40-tools">Tools</a> •
  <a href="#configuration">Configuration</a> •
  <a href="#troubleshooting">Troubleshooting</a>
</p>

<p><b>English</b> • <a href="README.ru.md">Русский</a></p>

</div>
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-2captcha-2captcha-mcp-bbdd22da/badge.svg)](https://www.tensorblock.co/mcp/servers/github-2captcha-2captcha-mcp-bbdd22da)



https://github.com/user-attachments/assets/884d89a8-3a73-495b-9649-dca282a70369

<sub>Codex desktop, same model and prompt, recorded one after the other · 3× speed</sub>



> [!IMPORTANT]
> The official 2Captcha MCP package is **`@2captcha/mcp`** (published under the [@2captcha](https://www.npmjs.com/org/2captcha) npm organization). The unscoped `2captcha-mcp` package on npm is **not affiliated with 2Captcha** — don't put your API key into it.

---

## Overview

The 2Captcha MCP server gives AI agents real-time access to web data that blocks ordinary HTTP clients. It exposes **40 tools** covering:

- **Web search** — ranked organic results (title, URL, snippet) for a query
- **Page scraping** — any URL as clean Markdown or raw HTML. Every request runs through a tiered anti-bot ladder: hidden JSON APIs, a TLS-impersonating HTTP client, rotating residential proxies, and a managed browser with CAPTCHA solving — escalating only as far as the page requires, so easy pages stay fast and cheap.
- **Marketplace parsing** — product pages and search listings as structured JSON (title, price, rating, seller, stock, offers). Deterministic tiers first (hidden marketplace APIs, JSON-LD, learned selectors); an LLM extraction pass only when they miss.
- **Structured extraction** — any URL or raw text plus your own JSON Schema in, matching JSON out.
- **Batch jobs** — run the scraping/parsing tools over many URLs as a background job: submit, poll, cancel.
- **CAPTCHA solving, including in *your* browser** — solve any type 2Captcha supports (reCAPTCHA, Turnstile, hCaptcha, DataDome, images, …). `detect_captcha` names the wall on a page you are already driving in Playwright MCP, browser-use or an extension — free, from HTML you paste in — and `solve_captcha_on_page` solves it and hands back the exact JavaScript or cookie to apply in **your own session**. Nothing has to move to our browser.
- **Browser logins** — opt-in. Sign in to a site whose login form is behind a CAPTCHA, in a managed browser, and save the session for later.

Two deployment options: the **hosted remote server** (one URL, no installation) or a **local instance** via `npx @2captcha/mcp`.

---

## Free tier: what's included

Every 2Captcha account that has had **at least one top-up** gets a monthly allowance on this
server:

- **10,000 credits per calendar month** (about $1.00 at list price), across scraping, search,
  marketplace parsing, structured extraction, batch jobs and the browser tools;
- of which **up to 200 browser renders** for the browser tools.

What a call costs depends on what it took: a page fetch is 12 credits (so ~830 free fetches a
month), a search 1.5 and a browser render 40. `get_account` shows what the allowance has absorbed
so far, and `include_meta: true` on the parsing tools reports the price of each call.

CAPTCHA solves are not part of the allowance — they are charged to your 2Captcha balance at the
normal 2Captcha price, exactly as they would be through the 2Captcha API.

`get_account` reports what is left, so an agent can plan around the limit instead of discovering it
halfway through a task:

```json
{"tenant": "2captcha:12345678",
 "free_tier": {"entitled": true,
               "allowance": {"window": "this calendar month", "resets_at": "2027-01-01T00:00:00+00:00",
                             "unit": "credits", "max_spend_usd": 10000.0, "remaining_spend_usd": 9982.0},
               "renders":   {"window": "this calendar month", "unit": "renders",
                             "max_spend_usd": 200.0, "remaining_spend_usd": 197.0},
               "exhausted_behaviour": "falls through to your 2captcha balance"}}
```

(The `*_spend_usd` field names are historical: in these two blocks they hold credits and renders,
as `unit` says.)

When the allowance runs out, calls are paid from your 2Captcha balance at the same rates, and a
call needs at least **$0.25** on the balance to start. Until an account qualifies, `get_account`
says so (`"entitled": false`) and every call is paid from the balance on the same terms.

---

## Quick Start

### Hosted server — no installation

Add the URL to your MCP client with an `Authorization` header:

```
URL:    https://mcp.2captcha.com/mcp
Header: Authorization: Bearer YOUR_API_TOKEN
```

Your token is your **2Captcha API key** ([account settings](https://2captcha.com/setting)) or the bearer token your server operator issued. Signing up is free; the [monthly allowance](#free-tier-whats-included) starts after your first top-up.

### Local server via npx

```json
{
  "mcpServers": {
    "2captcha": {
      "command": "npx",
      "args": ["@2captcha/mcp"],
      "env": {
        "API_TOKEN": "<your-api-token-here>"
      }
    }
  }
}
```

The local server mirrors the hosted tool surface over stdio — use it with clients that can't send auth headers or only launch local MCP servers.

---

## Install

Every client below needs the same two things: the command `npx @2captcha/mcp` with `API_TOKEN` in
its environment, or — where the client speaks HTTP — the hosted URL plus an
`Authorization: Bearer` header. Get a token at
[2captcha.com/setting](https://2captcha.com/setting); signing up is free, and the
[monthly allowance](#free-tier-whats-included) starts after your first top-up.

<details>
<summary><b>Claude Code</b></summary>

```bash
claude mcp add --transport http 2captcha https://mcp.2captcha.com/mcp \
  --header "Authorization: Bearer YOUR_API_TOKEN"
```

Or locally:

```bash
claude mcp add 2captcha -e API_TOKEN=YOUR_API_TOKEN -- npx @2captcha/mcp
```

</details>

<details>
<summary><b>Claude Desktop</b></summary>

**One click:** download `2captcha-mcp-<version>.mcpb` from the
[latest release](https://github.com/2captcha/2captcha-mcp/releases/latest) and open it. Claude
Desktop installs it as an extension and asks for your API token — no Node, no npx, no config file.

**Or by hand:** edit the config file (macOS `~/Library/Application Support/Claude/claude_desktop_config.json`, Windows `%APPDATA%\Claude\claude_desktop_config.json`) and restart the app:

```json
{
  "mcpServers": {
    "2captcha": {
      "command": "npx",
      "args": ["@2captcha/mcp"],
      "env": { "API_TOKEN": "YOUR_API_TOKEN" }
    }
  }
}
```

</details>

<details>
<summary><b>Cursor</b></summary>

Add to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "2captcha": {
      "command": "npx",
      "args": ["@2captcha/mcp"],
      "env": { "API_TOKEN": "YOUR_API_TOKEN" }
    }
  }
}
```

</details>

<details>
<summary><b>Codex CLI</b></summary>

```bash
codex mcp add 2captcha --env API_TOKEN=YOUR_API_TOKEN -- npx @2captcha/mcp
```

Or add it to `~/.codex/config.toml` by hand:

```toml
[mcp_servers.2captcha]
command = "npx"
args = ["@2captcha/mcp"]
env = { API_TOKEN = "YOUR_API_TOKEN" }
```

</details>

<details>
<summary><b>VS Code (GitHub Copilot)</b></summary>

Add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "2captcha": {
      "command": "npx",
      "args": ["@2captcha/mcp"],
      "env": { "API_TOKEN": "YOUR_API_TOKEN" }
    }
  }
}
```

</details>

<details>
<summary><b>MCP Inspector (explore the tools by hand)</b></summary>

```bash
API_TOKEN=YOUR_API_TOKEN npx @modelcontextprotocol/inspector npx @2captcha/mcp
```

Or connect the Inspector directly to `https://mcp.2captcha.com/mcp` (transport **Streamable HTTP**, header `Authorization: Bearer YOUR_API_TOKEN`).

</details>

<details>
<summary><b>Windsurf</b></summary>

Add to `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "2captcha": {
      "command": "npx",
      "args": ["@2captcha/mcp"],
      "env": { "API_TOKEN": "YOUR_API_TOKEN" }
    }
  }
}
```

</details>

<details>
<summary><b>Zed</b></summary>

Add to Zed's `settings.json` (`cmd`/`ctrl` + `,`):

```json
{
  "context_servers": {
    "2captcha": {
      "source": "custom",
      "command": "npx",
      "args": ["@2captcha/mcp"],
      "env": { "API_TOKEN": "YOUR_API_TOKEN" }
    }
  }
}
```

</details>

<details>
<summary><b>Warp</b></summary>

**Settings → AI → Manage MCP servers → + Add**, then paste:

```json
{
  "2captcha": {
    "command": "npx",
    "args": ["@2captcha/mcp"],
    "env": { "API_TOKEN": "YOUR_API_TOKEN" },
    "start_on_launch": true
  }
}
```

</details>

<details>
<summary><b>Gemini CLI</b></summary>

Add to `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "2captcha": {
      "command": "npx",
      "args": ["@2captcha/mcp"],
      "env": { "API_TOKEN": "YOUR_API_TOKEN" }
    }
  }
}
```

</details>

<details>
<summary><b>Kimi Code CLI</b></summary>

Add to `~/.kimi-code/mcp.json`, or `.kimi-code/mcp.json` for a single project:

```json
{
  "mcpServers": {
    "2captcha": {
      "command": "npx",
      "args": ["@2captcha/mcp"],
      "env": { "API_TOKEN": "YOUR_API_TOKEN" }
    }
  }
}
```

Or skip the local process — a `url` key instead of `command` makes it an HTTP server:

```json
{
  "mcpServers": {
    "2captcha": {
      "url": "https://mcp.2captcha.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_TOKEN" }
    }
  }
}
```

`/mcp-config` in the TUI edits the same file; `/mcp` shows connection status.

</details>

<details>
<summary><b>Qwen Code</b></summary>

```bash
qwen mcp add 2captcha -e API_TOKEN=YOUR_API_TOKEN npx @2captcha/mcp
```

Or hosted:

```bash
qwen mcp add --transport http 2captcha https://mcp.2captcha.com/mcp \
  --header "Authorization: Bearer YOUR_API_TOKEN"
```

Both write to `~/.qwen/settings.json` (`.qwen/settings.json` for project scope), which you can edit
by hand — note the HTTP field is `httpUrl`, not `url`:

```json
{
  "mcpServers": {
    "2captcha": {
      "command": "npx",
      "args": ["@2captcha/mcp"],
      "env": { "API_TOKEN": "YOUR_API_TOKEN" }
    }
  }
}
```

</details>

<details>
<summary><b>DeepSeek Harness (<code>dsh</code>)</b></summary>

`dsh` reaches MCP servers through the `@deepseek-ai/dsh-mcp-client` plugin — one entry per server in
`cordis.patch.yml`, or any file you pass to `--patch`:

```yaml
- id: mcp-2captcha
  name: '@deepseek-ai/dsh-mcp-client'
  config:
    serverName: 2captcha
    transport: stdio
    command: npx
    args: ['@2captcha/mcp']
    env:
      API_TOKEN: !!js process.env.API_TOKEN
```

Or against the hosted server:

```yaml
- id: mcp-2captcha
  name: '@deepseek-ai/dsh-mcp-client'
  config:
    serverName: 2captcha
    transport: streamable-http
    url: https://mcp.2captcha.com/mcp
    headers:
      Authorization: !!js '`Bearer ${process.env.API_TOKEN}`'
```

The agent then sees the tools as `mcp__2captcha__<tool>`.

</details>

<details>
<summary><b>GLM (Z.ai)</b></summary>

Two surfaces, two answers.

**Through a coding CLI.** The GLM Coding Plan exposes an Anthropic-shaped endpoint, so Claude Code
runs on GLM and keeps its own MCP config. Set `ANTHROPIC_BASE_URL` to
`https://api.z.ai/api/anthropic` and `ANTHROPIC_AUTH_TOKEN` to your Z.ai key in
`~/.claude/settings.json`, then install this server exactly as in the Claude Code block above.

**Through the API.** Z.ai's `chat/completions` calls remote MCP servers itself. There is no local
process in that path, so it needs the hosted URL:

```json
"tools": [
  {
    "type": "mcp",
    "mcp": {
      "server_label": "2captcha",
      "server_url": "https://mcp.2captcha.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_TOKEN" }
    }
  }
]
```

Streamable HTTP is the default transport, so `transport_type` can be left off. `allowed_tools`
trims what the model sees; so does `GROUPS` — see [Tool Selection](#tool-selection-groups).

</details>

<details>
<summary><b>MiniMax</b></summary>

MiniMax publishes MCP *servers* (speech, image, video) but no first-party MCP client, so there is no
MiniMax-specific file to edit for this server. Two routes that work today:

- Run a MiniMax model inside any client above that lets you pick the backend — Cline, Continue,
  Cursor and LM Studio all do — and install 2captcha there as usual.
- For hosts that accept a remote MCP URL directly, point them at `https://mcp.2captcha.com/mcp`
  with an `Authorization: Bearer YOUR_API_TOKEN` header.

</details>

<details>
<summary><b>Continue</b></summary>

Add to `~/.continue/config.yaml`:

```yaml
mcpServers:
  - name: 2captcha
    command: npx
    args:
      - "@2captcha/mcp"
    env:
      API_TOKEN: YOUR_API_TOKEN
```

</details>

<details>
<summary><b>LM Studio</b></summary>

**Program → Install → Edit mcp.json**:

```json
{
  "mcpServers": {
    "2captcha": {
      "command": "npx",
      "args": ["@2captcha/mcp"],
      "env": { "API_TOKEN": "YOUR_API_TOKEN" }
    }
  }
}
```

</details>

<details>
<summary><b>Cline / Roo Code</b></summary>

**MCP Servers → Configure → Edit** `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "2captcha": {
      "command": "npx",
      "args": ["@2captcha/mcp"],
      "env": { "API_TOKEN": "YOUR_API_TOKEN" },
      "disabled": false
    }
  }
}
```

</details>

<details>
<summary><b>Goose</b></summary>

```bash
goose session --with-extension "npx @2captcha/mcp"
```

Or add it permanently with `goose configure` → **Add Extension** → **Command-line Extension**,
command `npx @2captcha/mcp`, environment variable `API_TOKEN`.

</details>

<details>
<summary><b>n8n</b></summary>

Use the **MCP Client Tool** node against the hosted server — no local process to manage:

```
Endpoint:       https://mcp.2captcha.com/mcp
Transport:      HTTP Streamable
Authentication: Header Auth
Header name:    Authorization
Header value:   Bearer YOUR_API_TOKEN
```

Point it at the `parsing` tools for scraping workflows; see
[Tool Selection](#tool-selection-groups) for trimming the surface the agent sees.

</details>

<details>
<summary><b>Any other MCP client</b></summary>

The server is a plain stdio MCP server, so anything that can launch a command works:

```
command: npx
args:    ["@2captcha/mcp"]
env:     API_TOKEN=YOUR_API_TOKEN
```

Clients that speak Streamable HTTP can skip the process entirely and use
`https://mcp.2captcha.com/mcp` with an `Authorization: Bearer` header.

</details>

<details>
<summary><b>Docker</b></summary>

Published to GHCR on every release, for amd64 and arm64:

```bash
docker run --rm -i -e API_TOKEN=YOUR_API_TOKEN ghcr.io/2captcha/2captcha-mcp:latest
```

`-i` matters: the server speaks MCP over stdin/stdout. In a client config:

```json
{
  "mcpServers": {
    "2captcha": {
      "command": "docker",
      "args": ["run", "--rm", "-i", "-e", "API_TOKEN", "ghcr.io/2captcha/2captcha-mcp:latest"],
      "env": { "API_TOKEN": "YOUR_API_TOKEN" }
    }
  }
}
```

The image runs as the non-root `node` user and contains only the bundled
server — no package manager, no dependency tree.

</details>

### Try it

Ask your agent:

> Parse https://www.wildberries.ru/catalog/0/search.aspx?search=coffee as search results and list the five cheapest items.

> Scrape https://news.ycombinator.com and summarize the top stories.

> What's my 2Captcha balance?

---

## Tool Selection: Groups

By default the server exposes the **parsing, batch, and captcha** groups (17 tools). The browser groups are opt-in: they are the one part of the surface that costs a client real context every turn, and most tasks never touch it.

Measured cost of each group, as the tool definitions a client puts on every request (name +
description + JSON Schema, tiktoken `o200k_base` — regenerate with the service repo's
`benchmarks/scripts/tool_surface_tokens.py`):

| Group | Tools | Tokens |
|---|---:|---:|
| `parsing` | 7 | 3,936 |
| `batch` | 4 | 1,759 |
| `captcha` | 6 | 2,180 |
| **default (the three above)** | **17** | **7,875** |
| `browser` | 11 | +2,842 |
| `browser_full` | 23 | +5,201 |
| `all` | 40 | 13,076 |

| Group | Tools | What it's for |
|---|---|---|
| `parsing` | `scrape_page`, `search_web`, `discover_urls`, `discover_search_params`, `parse_marketplace`, `extract`, `get_account` | Search the web, scrape pages, discover a site's URLs and its search parameters, parse marketplaces, extract structured JSON |
| `batch` | `scrape_pages`, `parse_pages`, `get_job`, `cancel_job` | The parsing tools over many URLs as background jobs |
| `captcha` | `list_captcha_types`, `solve_captcha`, `detect_captcha`, `solve_captcha_on_page`, `captcha_report`, `captcha_balance` | Solve any CAPTCHA type 2Captcha supports — including one on a page in **your own** browser |
| `browser` | 11 `browser_*` tools | Sign in behind a CAPTCHA in a managed browser and save the session |
| `browser_full` | all 23 `browser_*` tools | The complete Playwright-style surface, when you actually want it here |
| `all` | everything the server advertises | No filtering — includes tools added server-side in the future |

**Why `captcha` is a default and `browser` is not.** `detect_captcha` and `solve_captcha_on_page`
work on HTML from whatever browser you are *already* driving, so they are useful to a client that
never opens ours — which is the common case. See [Driving your own
browser](#driving-your-own-browser-recommended).

### Configuration examples

```json
{
  "mcpServers": {
    "2captcha": {
      "command": "npx",
      "args": ["@2captcha/mcp"],
      "env": {
        "API_TOKEN": "YOUR_API_TOKEN",
        "GROUPS": "parsing,browser"
      }
    }
  }
}
```

Individual tools, no groups:

```json
"env": {
  "API_TOKEN": "YOUR_API_TOKEN",
  "TOOLS": "scrape_page,solve_captcha"
}
```

`GROUPS` and `TOOLS` combine (union). Tool availability is ultimately the server's decision — a group named here only filters what the server actually advertises.

---

## Tools Reference (40 Tools)

### Which tool to use

- **Looking for pages to scrape?** → `search_web` (query → ranked URLs)
- **Just need the page content?** → `scrape_page` (no LLM, cheapest)
- **Need a URL inventory before batching?** → `discover_urls` (robots.txt + sitemaps, no crawling)
- **Building a search URL for a site?** → `discover_search_params` (its real parameter names, not a guess)
- **Product or search page → JSON?** → `parse_marketplace` (deterministic tiers first, LLM fallback)
- **Your own schema from any page/text?** → `extract` (always one LLM call, or cache)
- **Many URLs?** → `scrape_pages` / `parse_pages` + `get_job`
- **Hit a CAPTCHA in your own browser?** → `detect_captcha` (free) then `solve_captcha_on_page`
- **A CAPTCHA token for your own automation?** → `list_captcha_types` then `solve_captcha`
- **Log in past a CAPTCHA and keep the session?** → `GROUPS=browser`, then `browser_navigate` → `browser_fill` → `browser_click` → `browser_save_session`

### Parsing

| Tool | Description | Costs money? |
|---|---|---|
| `scrape_page` | Fetch a page and return its readable content as markdown (or raw HTML with `clean=false`). Options: `render`, `keep_links`, `structured_data`, `country`, `max_chars`/`offset` windowing, per-call `freshness_seconds` caching. | proxy/browser only |
| `search_web` | Find URLs for a query: ranked organic results with title, url and snippet. Options: `count`, `country`, `engine`. | no LLM |
| `discover_urls` | List the URLs a site publishes in robots.txt and XML sitemaps — a reviewable inventory for `scrape_pages`/`parse_pages`, with `pattern`/`prefix` filters. Not a crawler. | no LLM |
| `discover_search_params` | A site's real URL search parameters, read off one page: the query parameters its own links use (with values known to work) plus any `<form>` controls. Use it instead of guessing a search URL. | no LLM |
| `parse_marketplace` | Product page (`target="product"`) or listing (`target="search_results"`) → structured JSON. Pass `schema` for your own shape, `include_offers` for Amazon Buy-Box data, `include_meta` for cost/provenance metadata. | LLM only when the deterministic tiers miss |
| `extract` | Any URL or raw text + your JSON Schema → extracted JSON. `instructions` steers the extraction. | always one LLM call (or cache) |
| `get_account` | Tenant identity, configured capabilities, session spend counters. | no |

### Batch jobs

| Tool | Description |
|---|---|
| `scrape_pages` / `parse_pages` | The tools above over many URLs; return a `job_id` immediately (or wait up to `wait_seconds`). |
| `get_job` | Poll status and collect per-item results. |
| `cancel_job` | Stop a running job (stops the spending). |

### Driving your own browser (recommended)

If you already have a browser — Playwright MCP, browser-use, a Chrome extension, your own
Playwright script — **keep it**, and use these two tools for the part that needs a solver account:

```
your browser hits a wall
  -> browser_get_html / page.content()      your session, your IP
  -> detect_captcha(url, html=...)          free: "recaptcha, sitekey 6Lc..., solvable"
  -> solve_captcha_on_page(url, html=...)   one solve
  -> run apply.javascript in your page      returns 'callback' / 'submit' / 'set'
```

`apply.javascript` is a complete expression with the token already inlined — it is the same
injector this service's own render tier uses — so it drops straight into `page.evaluate`, a
devtools console, or any run-JS tool. When the answer is a cookie instead (DataDome, AWS WAF) you
get the parsed cookie and the instruction to re-request rather than reload.

Two things worth knowing. Pass `html` from **your** browser, because anti-bot walls are raised per
client and our address sees a different page than yours. And for DataDome or CaptchaFox pass your
own `proxy` and `user_agent`: those answers are minted for the identity that solved them, so one
solved as us is refused in your session even though it is technically correct.

### Browser logins (`GROUPS=browser`, 11 tools)

The managed browser is not trying to out-Playwright Playwright. That surface is free and you
probably already have it, and this one holds **one live page per account**, so it is the wrong tool
for anything parallel. What it has that a plain browser does not is that it solves the CAPTCHA in
the login form, and it can keep the cookies afterwards — so the group is scoped to exactly that,
at **2,842 tokens instead of 5,201**:

| Category | Tools |
|---|---|
| Navigate & interact | `browser_navigate`, `browser_click`, `browser_fill`, `browser_type`, `browser_press_key` |
| Read | `browser_snapshot` (accessibility tree with element `ref`s), `browser_get_text`, `browser_get_html` |
| Sessions | `browser_save_session`, `browser_load_session`, `browser_list_sessions` |

Set `GROUPS=browser_full` for the complete 23-tool surface — adding history (`browser_go_back`,
`browser_go_forward`, `browser_reload`), `browser_scroll`, `browser_select_option`,
`browser_hover`, `browser_drag`, `browser_console_messages`, `browser_evaluate`,
`browser_snapshot_items`, `browser_screenshot` and `browser_save_as_pdf`.

### CAPTCHA

| Tool | Description | Costs money? |
|---|---|---|
| `list_captcha_types` | The catalogue of solvable types with their required parameters — call it before `solve_captcha` instead of guessing. | no |
| `solve_captcha` | Solve a CAPTCHA of any supported kind; returns the token/answer, a `captcha_id`, and the cost. | **yes — one solve per call** |
| `detect_captcha` | Identify the wall on a page — widget type, sitekey, whether a solvable task can be built from it, and the exact `solve_captcha` call to issue. Pass `html` from your own browser. Never solves. | no (free with `html`) |
| `solve_captcha_on_page` | Detect + solve in one step, and return an `apply` block: a self-contained JS expression to `evaluate`, or a cookie to add and a URL to re-request. | **yes — one solve per call** |
| `captcha_report` | Report a solution good/bad (bad reports refund). | no |
| `captcha_balance` | Current balance in USD. | no |

### Local

| Tool | Description |
|---|---|
| `session_stats` | Tool usage during this session (calls per tool, rate-limit window). Handled locally, free. |

---

## Configuration

### Environment variables

| Variable | Required | Default | Description |
|---|---|---|---|
| `API_TOKEN` | **yes** | — | Your 2Captcha API key, or the bearer token your server operator issued. The [monthly allowance](#free-tier-whats-included) starts after your account's first top-up |
| `GROUPS` | no | `parsing,batch,captcha` | Comma-separated tool groups (see above): `browser` adds the 11 login tools, `browser_full` all 23, `all` disables filtering |
| `TOOLS` | no | — | Comma-separated individual tool names to enable |
| `MCP_URL` | no | `https://mcp.2captcha.com/mcp` | The remote MCP endpoint — set it for a self-hosted server |
| `POLLING_TIMEOUT` | no | `600` | Per-tool-call timeout in seconds (renders, batch jobs and CAPTCHA solves can take minutes) |
| `RATE_LIMIT` | no | — | Client-side call limiter, e.g. `100/1h` or `50/30m` |
| `MAX_SPEND_USD` | no | — | Spend cap, measured from what each call reports it cost: `5` for the whole session, or `5/1h` for a rolling window |
| `MAX_CONCURRENCY` | no | — | Maximum tool calls in flight at once. Without it, an agent fanning out over a URL list opens one connection per URL |
| `CACHE_DIR` | no | OS cache dir | Where the offline tool-list cache is kept |

`MAX_SPEND_USD` is the one worth setting if you set only one. A call limit bounds the wrong quantity — a single `parse_pages` over 500 URLs costs more than a hundred `scrape_page` calls — so `RATE_LIMIT` protects you from a runaway loop while `MAX_SPEND_USD` protects you from a runaway bill. A call's cost is only known once the server answers, so the cap is checked against what has already been spent: it bounds the overshoot to one call rather than pretending to be exact.

### Command line

```bash
npx @2captcha/mcp --version
npx @2captcha/mcp --help      # every variable above, with its default
```

---

## What leaves your machine

Worth settling before this reaches a security review, because the honest answer is "more than a local tool, less than a browser extension".

**Where it goes.** One place: `MCP_URL` — `https://mcp.2captcha.com/mcp` unless you point it at your own server. No telemetry, no analytics, no third party. The bridge opens no listening port.

**What travels with a tool call.** That tool's arguments, forwarded verbatim and neither inspected nor logged by the bridge. For `scrape_page` that is a URL. For `detect_captcha` and `solve_captcha_on_page` it is **the page HTML you pass in** — and HTML taken from a signed-in session contains whatever that page contains. For `extract` it is your schema and any text you supply directly.

**Your API token** goes to `MCP_URL` as a bearer token and nowhere else. This package never writes it to disk.

**What the browser groups store.** `browser` and `browser_full` drive a browser *on the server*, and `browser_save_session` deliberately keeps that browser's cookies server-side so a later run can skip the login. That is the feature, and it is also the part to think hardest about: a saved session is a live credential for that site, held by us. `browser_list_sessions` shows what exists. **Both groups are opt-in and off by default.**

The page-side CAPTCHA tools — `detect_captcha` and `solve_captcha_on_page`, both on by default — exist partly to avoid this. They read HTML from *your* browser and hand back the JavaScript or cookie to apply in *your* session, so the session never moves.

**What stays on your machine.** One file: the offline tool-list cache — tool names and JSON schemas, keyed by endpoint, under `CACHE_DIR` (default `~/Library/Caches/2captcha-mcp` on macOS, `$XDG_CACHE_HOME/2captcha-mcp` on Linux, `%LOCALAPPDATA%\2captcha-mcp` on Windows). No arguments, no results, no credentials. Deleting it costs one round trip on the next start.

**Retention and removal.** Request data is retained server-side per the [2Captcha privacy policy](https://2captcha.com/privacy-policy). To drop a stored browser session, load it and clear it, or ask support@2captcha.com. To remove everything local, delete the cache directory; to invalidate access, rotate your key at [2captcha.com/setting](https://2captcha.com/setting).

---

## How it works

This package is a thin stdio bridge to the remote service: tool schemas are fetched live from the server and held for 60 seconds, so the package never drifts from the deployed tool surface, and new server-side tools appear automatically under `GROUPS=all`. Calls are forwarded verbatim — including `structuredContent`, images (screenshots), and tool errors — with automatic reconnection if the connection drops mid-session, and retries with exponential backoff on `429` and `5xx` responses, honouring `Retry-After`.

**It starts whether or not the network does.** The tool list is cached on disk, so a laptop that wakes on a dead Wi-Fi still registers a working server and repopulates its tools by notification once the connection comes back — instead of the client marking the server broken until you restart it by hand. The one failure it still refuses to start on is a rejected token, because that one will not fix itself.

Costs are metered server-side against your token: scraping spends proxy/browser resources, `solve_captcha` spends one solve per call, and the LLM extraction in `parse_marketplace`/`extract` bills your own LLM key when you have one vaulted (BYOK), the server default otherwise. Pass `include_meta: true` to the parsing tools to see exactly what a call spent — this service is the only one that reports the price of a call to the agent making it, rather than only in a dashboard afterwards.

The [free-tier allowance](#free-tier-whats-included) runs on that same meter, keyed to your account per calendar month — which is why `get_account` can tell you exactly how many credits and renders you have left.

---

## Troubleshooting

### "Cannot run without the API_TOKEN env"

Set `API_TOKEN` in the `env` block of your client config to your 2Captcha API key ([account
settings](https://2captcha.com/setting)). The free allowance is metered per account, so it needs
the credential.

### "Authentication to … failed"

The server rejected the token. Check for whitespace, and confirm which credential your deployment accepts (2Captcha API key vs. an operator-issued token).

### "2captcha balance is $X, below the $0.25 required to start a call"

The call was not covered by the [free allowance](#free-tier-whats-included) — either the account
has not had its first top-up yet (`get_account` shows `"entitled": false`), or this month's credits
or renders are spent — so it is paid from your balance, and the balance is under the minimum a
call needs to start. Top up at [2captcha.com](https://2captcha.com) and retry.

### "has used N of N calls allowed …"

On a self-hosted server with billing switched off there is no balance to fall through to, so a
spent allowance is a refusal until next month. The operator raises
`WEBPARSE_FREE_TIER_MAX_CREDITS` / `WEBPARSE_FREE_TIER_MAX_RENDERS`, or exempts the account.

### "is outside this server's allowance, which covers: …"

The operator narrowed the allowance to a subset of tools (`WEBPARSE_FREE_TIER_TOOLS`). That is a
server-wide restriction, not something a different credential lifts — ask them to widen it.
`get_account` lists the tools your account can reach.

### "spawn npx ENOENT"

Your MCP client can't find Node. Install [Node.js ≥ 18](https://nodejs.org) and make sure `npx` is on the PATH the client uses (on macOS GUI apps, use an absolute path to `npx`).

### Timeouts on hard sites

Pages that force the full ladder (managed browser + CAPTCHA solve) can take minutes. Raise `POLLING_TIMEOUT` (seconds), and prefer `scrape_pages`/`parse_pages` for many URLs so the waiting happens server-side.

### A tool I expect is missing

The default exposes `parsing,batch,captcha`. For a browser tool, set `GROUPS=browser` (the 11
login tools) or `GROUPS=browser_full` (all 23); `GROUPS=all` disables filtering entirely. If it is
still missing, the server itself has that tool set disabled — or the operator narrowed the
allowance to a subset of tools (`get_account` will say).

---

## License

MIT — © 2Captcha. See [LICENSE](./LICENSE).
