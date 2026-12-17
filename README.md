# WebMCP and 25 AI Crawler robots.txt Readiness Reference Dataset (2026)

Open CC BY 4.0 reference taxonomy cataloging the 25 AI crawler user-agent tokens checked in `robots.txt` audits, 5 WAF bot-challenge vendor gates, and 12 WebMCP and browser-agent readiness checks used by [LLM Monster](https://llmmonster.com/agent-check/).

## Live tools and canonical sources

- Live free WebMCP and AI Agent Readiness Check (no login required): https://llmmonster.com/agent-check/
- Live audit methodology and 25-crawler guest list: https://llmmonster.com/what-it-checks/
- State of AI Recommendations Index (10,128 answers across 43,696 citations): https://llmmonster.com/ai-visibility/
- White-label brand visibility preview for SEO and PR agencies: https://llmmonster.com/agencies/try-your-brand/
- Free Google Search Console Generative AI ZIP Viewer: https://llmmonster.com/tools/gsc-ai-report/

## Why crawler class matters in robots.txt

Blocking a crawler without checking its functional class frequently breaks live AI citations by mistake. This dataset separates all 25 active AI crawlers into 4 distinct policy buckets:

1. **Search bots (6):** `OAI-SearchBot`, `Claude-SearchBot`, `PerplexityBot`, `DuckAssistBot`, `TavilyBot`, `YouBot`. These index pages so AI search engines can quote and link to them in answers.
2. **User fetchers (6):** `ChatGPT-User`, `Claude-User`, `Perplexity-User`, `Gemini-Deep-Research`, `Google-Agent`, `Claude-Web`. These fetch a live URL when a person asks an assistant about it.
3. **Search and training combined (3):** `Amazonbot`, `DeepSeekBot`, `FacebookBot`. One token performs both indexing and training, so blocking it removes answer retrieval as well.
4. **Training bots (10):** `GPTBot`, `ClaudeBot`, `Google-Extended`, `Applebot-Extended`, `CCBot`, `Bytespider`, `Meta-ExternalAgent`, `cohere-ai`, `AI2Bot`, `anthropic-ai`. These collect training corpora and can be allowed or disallowed independently of search answers.

## Files included

- `ai_crawlers_robots_txt_25_bots_2026.csv`: All 25 AI crawler user-agent tokens, operators, 4 policy classes, 7-bot instant agent probe flag, and visibility guidance.
- `waf_bot_challenge_vendors_2026.csv`: The 5 major WAF vendors probed for edge challenges that block AI fetchers even when `robots.txt` allows them (Cloudflare, PerimeterX, DataDome, Akamai, AWS WAF).
- `webmcp_agent_readiness_checklist_2026.csv`: 12 concrete readiness checks covering `navigator.modelContext`, JSON schema declarations, `readOnlyHint`, drop-in read-only `webmcp.js` generation, Markdown survival ratio, `<main>`/`<nav>` landmarks, ARIA labels, Schema.org JSON-LD, `/llms.txt`, and `Last-Modified` headers.
- `reference_audit_pillars_wskpf_2026.csv`: Published 7-pillar reference breakdown from the 187-page public sample audit of `wskpf.com` (overall grade 81.0 B+, AI Readiness 65.6 C+ at 25% weight, 25/25 AI crawlers allowed, 16/22 AI technical checks passed).
- `webmcp_ai_crawler_reference_2026.json`: Complete machine-readable JSON bundle of all 4 tables.
- `CITATION.cff`, `zenodo_metadata.json`, `SHA256SUMS.txt`, and `LICENSE` (CC BY 4.0).

## Quick usage example (Python)

```python
import csv

with open("ai_crawlers_robots_txt_25_bots_2026.csv", newline="") as f:
    rows = list(csv.DictReader(f))

search_and_fetch = [
    r["user_agent_token"]
    for r in rows
    if r["crawler_class"] in ("search_bot", "user_fetcher")
]
print("Allow for live AI citations:", ", ".join(search_and_fetch))
```

## License and citation

Released under Creative Commons Attribution 4.0 International (CC BY 4.0). Please attribute **Amos Weiskopf / LLM Monster** with a link to `https://llmmonster.com/agent-check/`.
