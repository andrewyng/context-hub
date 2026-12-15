---
name: reader
description: "HTTP API and remote MCP server that returns a public web page, PDF or JavaScript app as clean markdown for LLMs and agents"
metadata:
  languages: "python,javascript"
  versions: "1.0.0"
  revision: 1
  updated-on: "2026-12-16"
  source: maintainer
  tags: "citrel,reader,url-to-markdown,web-reader,pdf,mcp,agents,llm"
---
# Citrel Reader API

Reads one public URL per call and returns its main text as markdown. Handles HTML, PDFs and JavaScript-rendered pages. Tables are kept.

Base URL: `https://reader.citrel.ai`

## When to use it

- You already have a URL and need the page text as markdown.

Do not use it for web search, whole-site crawls, forms, screenshots, or pages behind a login. Bot checks, logins, paywalls and robots.txt rules are reported as `blocked`. They are never bypassed.

## Read without a key

```bash
curl "https://reader.citrel.ai/r/https://example.com"
```

- The response body is markdown. It ends with a short footer after a `---` line (free reads left).
- Limit: 20 reads a day per network. A page that needs a browser counts as 2. A daily total for all users also applies.
- For JSON, send `Accept: application/json`.
- To pass options, use the query form and URL-encode the target: `/r?url=<encoded>&render=auto&offset=0&max_chars=100000`.
- HTTP 429 means the free reads are used up.

## Get an API key

```bash
curl -X POST https://reader.citrel.ai/v1/agent/signup
```

Returns `api_key`, `trial_units` and `claim_url`. The trial is 200 units, or 20 when the daily trial limit is reached. Store the key in an environment variable and reuse it. Do not sign up on every run, and never put the key in a URL.

## Read with a key

### Python

```python
import os
import requests

resp = requests.post(
    "https://reader.citrel.ai/v1/read",
    headers={"Authorization": f"Bearer {os.environ['CITREL_READER_KEY']}"},
    json={"url": "https://example.com", "render": "auto"},
    timeout=90,
)
data = resp.json()

if resp.status_code == 402:
    raise RuntimeError(f"Out of credits: {data.get('claim_url')}")
if data.get("ok"):
    print(data["markdown"])
elif data.get("blocked"):
    print("Blocked:", data["blocked"]["reason"], data["blocked"]["next_step"])
else:
    print("Error:", data.get("error"))
```

### JavaScript

```javascript
const resp = await fetch("https://reader.citrel.ai/v1/read", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.CITREL_READER_KEY}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({ url: "https://example.com", render: "auto" }),
});
const data = await resp.json();

if (resp.status === 402) throw new Error(`Out of credits: ${data.claim_url}`);
if (data.ok) console.log(data.markdown);
else console.log(data.blocked ?? data.error);
```

**Always check `ok`.** A page that cannot be read still returns HTTP 200, with `ok: false`.

## Request parameters

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `url` | string | required | Public http(s) URL |
| `render` | string | `auto` | `auto` uses a browser only when needed; also `always`, `never` |
| `max_chars` | number | 100000 | Maximum characters returned (up to 500000) |
| `offset` | number | 0 | Start position, for long pages |
| `include_images` | boolean | false | Keep every image |
| `wait_ms` | number | automatic | Extra wait for late content, 0 to 10000; rendered reads only |

## Response fields

- `ok`, `url`, `finalUrl`, `status`, `title`, `markdown`
- `mode`: `plain`, `rendered`, `pdf` or `api`
- `units_charged`, `balance_units`
- `total_chars`, `next_offset`, `truncated`
- `blocked.reason`: `bot_check`, `login_required`, `paywall`, `rate_limited`, `robots_disallowed`
- `error.code`: for example `bad_url`, `http_404`, `empty_page`, `timeout`, `pdf_no_text`

## Long pages

If `next_offset` is not null, send it as `offset` with the same `url` and `render`. Further parts of the same page are free for 10 minutes.

## Empty pages

If `error.code` is `empty_page`, retry once with `"render": "always"` and `"wait_ms": 10000`.

## MCP

- Remote server (OAuth): `https://reader.citrel.ai/mcp`
- Local server: `npx -y web-to-markdown-mcp`

## Limits and price

- One read at a time per key. 60 reads a minute, or 20 before the first payment.
- Plain page, PDF or official API read: 1 unit. Rendered page: 2 units.
- Blocked and failed reads cost 0, up to 100 a day per key. After that they cost 1 unit each.
- $10 buys 10,000 units. There is no subscription. A human must pay: give them the `claim_url`.

## Links

- Docs: https://reader.citrel.ai/docs
- Full reference for agents: https://reader.citrel.ai/llms-full.txt
