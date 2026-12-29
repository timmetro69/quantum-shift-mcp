<div align="center">

# Quantum Shift MCP Server

Live post-quantum cryptography deadlines, vendor readiness, explainers, checklist, glossary, weekly briefings, migration plans, dated updates, search, and vendor questionnaires for AI assistants.

[![Live Endpoint](https://img.shields.io/badge/Live_Endpoint-mcp.readquantumshift.com%2Fmcp-0D9488?style=for-the-badge)](https://mcp.readquantumshift.com/mcp)
[![Official MCP Registry](https://img.shields.io/badge/Official_MCP_Registry-com.readquantumshift%2Fquantum--shift--mcp-4F46E5?style=for-the-badge)](https://www.readquantumshift.com/for-agents/)
[![Version](https://img.shields.io/badge/Version-1.6.1-blue?style=for-the-badge)](https://mcp.readquantumshift.com/mcp)
[![Tools](https://img.shields.io/badge/Tools-10_Read--Only-teal?style=for-the-badge)](https://www.readquantumshift.com/for-agents/)
[![Auth](https://img.shields.io/badge/Auth-Zero_Auth-brightgreen?style=for-the-badge)](https://mcp.readquantumshift.com/mcp)
[![Access](https://img.shields.io/badge/Access-Read--Only-green?style=for-the-badge)](https://mcp.readquantumshift.com/mcp)
[![Transport](https://img.shields.io/badge/Transport-Streamable_HTTP-purple?style=for-the-badge)](https://mcp.readquantumshift.com/mcp)
[![Data](https://img.shields.io/badge/Data-Weekly_Verified-orange?style=for-the-badge)](https://www.readquantumshift.com/for-agents/)
[![License](https://img.shields.io/badge/License-MIT-lightgrey?style=for-the-badge)](LICENSE)

</div>

## Overview

Quantum Shift MCP Server is a free, open, read-only MCP server for engineering leaders, security teams, and AI assistants. It provides verified post-quantum cryptography deadlines, vendor readiness, plain-English explainers, the enterprise migration checklist, definitions, weekly briefings, tailored migration plans, dated updates, cross-corpus search, and vendor procurement questionnaires. Server version 1.6.1 exposes 10 read-only tools. It is backed by the public research published at [ReadQuantumShift.com](https://www.readquantumshift.com/), so an assistant can answer planning questions from a current, cited source. No API key, account, or login is required.

## Quick Start

### Claude Code

```bash
claude mcp add --transport http quantum-shift https://mcp.readquantumshift.com/mcp
```

### Claude Desktop

Open **Connectors**, choose **Add custom connector**, and enter:

```text
https://mcp.readquantumshift.com/mcp
```

### Cursor

Add this to `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "quantum-shift": {
      "url": "https://mcp.readquantumshift.com/mcp"
    }
  }
}
```

### OpenAI Codex

```bash
codex mcp add quantum-shift --url https://mcp.readquantumshift.com/mcp
```

### Any Streamable HTTP MCP Client

Use this endpoint. No API key or login is required.

```text
https://mcp.readquantumshift.com/mcp
```

## Available Tools

| Tool | What it does |
| --- | --- |
| `get_pqc_deadlines` | Look up published post-quantum migration deadlines, NIST standards transitions, and government mandates, with optional filters by body or vendor, jurisdiction, year, and binding type. |
| `get_vendor_pqc_status` | Check verified, primary-source post-quantum readiness for enterprise suppliers, cloud providers, and browsers. |
| `get_glossary_term` | Get short glossary definitions of post-quantum cryptography terms and acronyms such as ML-KEM, ML-DSA, HNDL, and CBOM. |
| `get_latest_briefing` | Retrieve the latest weekly Quantum Shift briefing for CISOs and CTOs, including title, dates, URLs, and full markdown content. |
| `get_pqc_explainer` | Retrieve in-depth plain-English post-quantum topic guides with key takeaways and primary sources. Give `slug` for one explainer or `topic` for a keyword search. |
| `get_pqc_checklist` | Retrieve the 14-step Enterprise Post-Quantum Migration Checklist across 6 phases, plus the three start-here steps. Give `phase` to select one phase. |
| `build_pqc_plan` | Build a tailored enterprise post-quantum migration plan from optional `jurisdictions` and `vendors` lists, with applicable deadlines, vendor records, and priority checklist phases. |
| `get_pqc_changes` | Retrieve a dated, primary-source feed of verified deadline additions, government roadmap updates, and vendor status updates, filterable by `since` and `category`. |
| `search_pqc_reference` | Run a ranked search across the deadlines, vendors, checklist, explainers, glossary, and weekly briefing datasets in one call. |
| `get_vendor_questionnaire` | Generate a targeted CISO and procurement questionnaire for a named vendor, grounded in that vendor's verified post-quantum record. |

## Example Prompts (CTOs & CISOs)

Copy any of these into your assistant after the server is connected.

```text
What verified government post-quantum mandates land in 2027, and which deadlines should a security team plan around first?
```

```text
Compare post-quantum readiness across the major cloud vendors. Where are they ready, and where are the gaps?
```

```text
Summarize this week's Quantum Shift post-quantum briefing, and place it next to the NIST ML-KEM and ML-DSA timeline.
```

```text
Give me the plain-English explainer on harvest now, decrypt later, including the one-line answer, key takeaways, and primary sources.
```

```text
Walk me through the Enterprise Post-Quantum Migration Checklist, starting with the start-here priorities.
```

```text
Build a post-quantum migration plan for a US and EU organization that uses AWS, Microsoft, and Cloudflare.
```

```text
What verified post-quantum deadline or vendor updates landed since 2026-12-21?
```

```text
Search the Quantum Shift reference for ML-KEM and harvest now, decrypt later.
```

```text
Generate a vendor procurement questionnaire for AWS based on its verified post-quantum record.
```

## Resources & Policies

- [Quantum Shift](https://www.readquantumshift.com/)
- [Agent & MCP Documentation](https://www.readquantumshift.com/for-agents/)
- [Privacy Policy](https://www.readquantumshift.com/privacy/)

---

<div align="center">

**Quantum Shift** by **JGLZ Ventures LLC**

JGLZ Studios | [ReadQuantumShift.com](https://www.readquantumshift.com/)

[MIT License](LICENSE)

</div>
