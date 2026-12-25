---
name: remote-mcp
description: "Zero-auth Remote Streamable HTTP MCP server and OpenAPI 3.1 REST endpoints for 60 deterministic clinical calculators, evidence-based health guides, 134,700+ Vietnam medical facilities, and healthcare career benchmarks"
metadata:
  languages: "javascript,python"
  versions: "1.3.0"
  revision: 1
  updated-on: "2026-12-26"
  source: community
  tags: "healthvietnam,mcp,remote-mcp,openapi,clinical-calculators,healthcare,vietnam,zero-phi"
---

# Health Vietnam Remote MCP & OpenAPI Reference

Health Vietnam provides a zero-auth Remote Streamable HTTP MCP server and read-only OpenAPI 3.1 REST endpoints covering deterministic clinical calculators (60/60 tools via MCP), localized public Methodology Centers, 52 health quizzes across 28 specialties, 134,700+ Vietnam medical & BHYT facilities, and healthcare labor/salary benchmarks.

- **Repository & SKILL.md catalog:** https://github.com/healthvietnam/healthvietnam.com
- **MCP Endpoint (Streamable HTTP):** `https://healthvietnam.com/mcp`
- **MCP Discovery Card:** `https://healthvietnam.com/.well-known/mcp.json`
- **OpenAPI 3.1 Specification:** `https://healthvietnam.com/openapi.json`
- **Terms & Licensing Portal:** https://healthvietnam.com/ai-agent#licensing

> **Medical & Privacy Disclaimer:** Educational and informational reference only — not medical advice or diagnosis. Enforces strict **Zero-PHI** (never submit patient names, IDs, or identifiable personal health records).

## Prerequisites & Rate Limits

- **No API key required** for fair-use research and individual agents (`HV-Shield`: 100 req/day per residential IP; 20 req/day on datacenter/VPN/proxy ASNs; commercial licensing available for bulk/enterprise usage).
- **Custom `User-Agent` required:** Edge WAF blocks bare scraper defaults (`curl/*`, `python-requests/*`, empty User-Agent). Always send an explicit application User-Agent header.
- **Citation requirement:** Responses include canonical URLs; non-commercial redistribution requires citing the canonical HTML URL.

## Quick Start: Remote MCP (`POST https://healthvietnam.com/mcp`)

### List available tools (Python)

```python
import json
import urllib.request

req = urllib.request.Request(
    "https://healthvietnam.com/mcp",
    data=json.dumps({
        "jsonrpc": "2.0",
        "id": 1,
        "method": "tools/list",
        "params": {},
    }).encode("utf-8"),
    headers={
        "User-Agent": "MyResearchAgent/1.0 (+https://example.org)",
        "Content-Type": "application/json",
        "Accept": "application/json, text/event-stream",
    },
    method="POST",
)

with urllib.request.urlopen(req, timeout=15) as resp:
    tools = json.loads(resp.read().decode("utf-8"))["result"]["tools"]
    for t in tools:
        print(t["name"], "-", t.get("description", "")[:80])
```

### Call a clinical calculator via MCP (JavaScript)

```javascript
const response = await fetch("https://healthvietnam.com/mcp", {
  method: "POST",
  headers: {
    "User-Agent": "MyResearchAgent/1.0 (+https://example.org)",
    "Content-Type": "application/json",
    "Accept": "application/json, text/event-stream",
  },
  body: JSON.stringify({
    jsonrpc: "2.0",
    id: 2,
    method: "tools/call",
    params: {
      name: "calculate_health_metric",
      arguments: {
        tool: "bmi-asiapacific",
        inputs: { weight_kg: 68, height_cm: 172 },
        lang: "en",
      },
    },
  }),
});

const data = await response.json();
console.log(data.result);
```

## Available MCP Tools (12 Read-Only Tools)

| Tool | Required Args | Purpose |
| --- | --- | --- |
| `search_medical_guides` | `query` | Search evidence-based medical guides (`lang`, `limit`) |
| `get_medical_knowledge_graph` | — | Inspect linked entities by `slug`, `topic`, `hub`, or `tool` |
| `search_medical_hubs` | — | Browse disease and clinical topic hubs (`query`, `kind`, `lang`, `limit`) |
| `list_health_topics` | — | List localized health topic taxonomy (`lang`) |
| `recommend_clinical_tools` | — | Match query or `lab_keys` to deterministic calculators |
| `calculate_health_metric` | `tool`, `inputs` | Run any of 60 clinical calculators (WHO Asia-Pacific BMI/TDEE, CKD-EPI 2021, AHA PREVENT 2024, ADAG, FIB-4/FLI, Sampson-NIH 2020) |
| `get_clinical_methodology` | — | Retrieve formula provenance and cutoffs for a `tool` |
| `get_health_quiz_methodology` | — | Retrieve methodology for 52 specialty quizzes across 28 specialties |
| `search_medical_directory` | — | Query 134,700+ Vietnam facilities (`province`, `facility_type`, `specialty`, `bhyt_only`, `international_only`) |
| `calculate_vn_salary_benefits` | `tool` | Run 10 statutory Vietnam 2026 healthcare salary/PIT/BHXH calculators |
| `search_healthcare_jobs` | — | Search healthcare labor/job postings across specialties & cities |
| `get_career_knowledge_graph` | `kind`, `slug` | Inspect career hubs and salary benchmarks |

## REST OpenAPI Endpoints (`/openapi.json`)

- `GET /.well-known/search?q=...&lang=en` — Markdown passage search
- `GET /api/search.json?q=...&lang=en` — Structured guide search
- `GET /api/suggest.json?q=...&lang=en` — Autocomplete suggestions
- `GET /api/tools/catalog.json?lang=en` — Full catalog of 60 clinical calculators
- `POST /api/tools/calculate` — Deterministic clinical calculation endpoint
- `GET /api/directory/search.json` & `GET /api/directory/bhyt.json` — Facility & BHYT lookups
- `POST /api/jobs/salary-calc` — Vietnam healthcare statutory salary/PIT calculator
