<div align="center">

# Quantum Shift MCP Server

Live post-quantum cryptography deadlines, vendor readiness, explainers, checklist, glossary, and weekly briefings for AI assistants.

[![Live Endpoint](https://img.shields.io/badge/Live_Endpoint-mcp.readquantumshift.com%2Fmcp-0D9488?style=for-the-badge)](https://mcp.readquantumshift.com/mcp)
[![Official MCP Registry](https://img.shields.io/badge/Official_MCP_Registry-com.readquantumshift%2Fquantum--shift--mcp-4F46E5?style=for-the-badge)](https://www.readquantumshift.com/for-agents/)
[![Version](https://img.shields.io/badge/Version-1.5.0-blue?style=for-the-badge)](https://mcp.readquantumshift.com/mcp)
[![Tools](https://img.shields.io/badge/Tools-6_Read--Only-teal?style=for-the-badge)](https://www.readquantumshift.com/for-agents/)
[![Auth](https://img.shields.io/badge/Auth-Zero_Auth-brightgreen?style=for-the-badge)](https://mcp.readquantumshift.com/mcp)
[![Access](https://img.shields.io/badge/Access-Read--Only-green?style=for-the-badge)](https://mcp.readquantumshift.com/mcp)
[![Transport](https://img.shields.io/badge/Transport-Streamable_HTTP-purple?style=for-the-badge)](https://mcp.readquantumshift.com/mcp)
[![Data](https://img.shields.io/badge/Data-Weekly_Verified-orange?style=for-the-badge)](https://www.readquantumshift.com/for-agents/)
[![License](https://img.shields.io/badge/License-MIT-lightgrey?style=for-the-badge)](LICENSE)

</div>

## Overview

Quantum Shift MCP Server gives engineering leaders, security teams, and AI assistants a free, read-only reference for verified post-quantum cryptography deadlines, vendor readiness, plain-English explainers, the enterprise migration checklist, definitions, and weekly briefings. Server version 1.5.0 exposes 6 read-only tools. It is backed by the public research published at [ReadQuantumShift.com](https://www.readquantumshift.com/), so an assistant can answer planning questions from a current, cited source. No API key, account, or login is required.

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
| `get_pqc_deadlines` | Look up verified government mandates, regulatory timelines, and industry post-quantum migration milestones. |
| `get_vendor_pqc_status` | Check post-quantum readiness across major cloud, browser, and infrastructure vendors. |
| `get_glossary_term` | Get plain-English definitions of post-quantum cryptography standards, algorithms, and concepts. |
| `get_latest_briefing` | Retrieve the latest weekly post-quantum intelligence briefing from Quantum Shift. |
| `get_pqc_explainer` | Retrieve structured plain-English post-quantum explainers (10 live guides) with one-line answers, key takeaways, and primary sources. |
| `get_pqc_checklist` | Retrieve the phased Enterprise Post-Quantum Migration Checklist (6 phases, 14 steps, plus start-here priorities). |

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
