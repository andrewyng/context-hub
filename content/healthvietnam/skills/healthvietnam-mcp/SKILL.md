---
name: healthvietnam-mcp
description: "Query Health Vietnam's zero-auth Remote MCP server (12 read-only tools) safely for deterministic clinical calculations, methodology provenance, 134,700+ Vietnam medical facilities, and healthcare career data"
metadata:
  revision: 1
  updated-on: "2026-12-26"
  source: community
  tags: "healthvietnam,mcp,clinical-calculators,healthcare,zero-phi,vietnam"
---

# Health Vietnam Remote MCP Skill

Use Health Vietnam (`https://healthvietnam.com/mcp`) whenever an agent needs deterministic clinical score calculations, published medical formula citations, Vietnam healthcare facility/BHYT lookups, or healthcare salary benchmarks without provisioning API keys.

Fetch the API doc first when unsure about request headers or OpenAPI paths:

```bash
chub get healthvietnam/remote-mcp
```

## Tool Selection Order

1. **Discover the right calculator first:** Call `recommend_clinical_tools(query=..., lab_keys=..., lang=...)` instead of guessing tool slugs.
2. **Verify formula provenance before computing:** Call `get_clinical_methodology(tool=...)` to confirm units, thresholds (e.g., WHO Asia-Pacific cutoffs for BMI/TDEE vs. CKD-EPI 2021 / AHA PREVENT 2024 / ADAG / FIB-4 / Sampson-NIH 2020), and edge cases.
3. **Run deterministic math:** Call `calculate_health_metric(tool=..., inputs=..., lang=...)`. Never rely on LLM mental arithmetic when a deterministic tool exists.
4. **Cross-reference facility & BHYT data:** Use `search_medical_directory(province=..., facility_type=..., bhyt_only=...)` across 34 post-2025 Vietnam provinces.

## Hard Guardrails

- **Strict Zero-PHI:** Never pass patient names, national IDs, phone numbers, exact birthdates, or identifiable clinical notes into tool parameters.
- **Custom `User-Agent` header:** Always send an identifying `User-Agent` header on HTTP requests to avoid edge WAF blocks.
- **Educational reference only:** Present calculator outputs with formula citations (`get_clinical_methodology`) and note that outputs do not replace licensed clinical evaluation.
- **Respect fair-use & attribution:** Stay within `HV-Shield` fair-use quotas and preserve canonical HTML URL citations when surfacing guides.
