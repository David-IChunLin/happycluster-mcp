# HappyCluster Architecture Jobs MCP (`happycluster-jobs-mcp`)

[![HappyCluster MCP connector](https://glama.ai/mcp/connectors/io.github.David-IChunLin/happycluster-jobs/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.David-IChunLin/happycluster-jobs)

> **Try it live in your browser (zero install):** [mcptry.com Playground](https://mcptry.com/servers/io.github.David-IChunLin/happycluster-jobs) · [Glama Connector](https://glama.ai/mcp/connectors/io.github.David-IChunLin/happycluster-jobs)

Free, zero-API-key **Model Context Protocol (MCP)** remote server connecting Claude, Cursor, ChatGPT, and custom AI agents directly to **live architecture, interior design, and BIM job openings** grounded in **4,000+ built studio portfolios** and **49,000+ salary benchmarks** on [HappyCluster](https://www.happycluster.xyz/developers).

- **Remote Endpoint:** `https://www.happycluster.xyz/api/mcp`
- **Transport:** Stateless Streamable HTTP (`POST` JSON-RPC 2.0, MCP `2025-03-26`)
- **Authentication:** None required (`$0` / read-only)
- **Rate Limit:** `30` requests/minute per IP (`16 KB` body limit, max `3`-item batch)
- **Interactive Docs:** [https://www.happycluster.xyz/developers](https://www.happycluster.xyz/developers)

---

## Quick Setup (30 Seconds)

### Claude Code
```bash
claude mcp add --transport http happycluster-jobs https://www.happycluster.xyz/api/mcp
```

### Claude Desktop (`claude_desktop_config.json`)
```json
{
  "mcpServers": {
    "happycluster-jobs": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://www.happycluster.xyz/api/mcp"]
    }
  }
}
```

### Cursor (`.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "happycluster-jobs": {
      "url": "https://www.happycluster.xyz/api/mcp"
    }
  }
}
```

### ChatGPT / Claude.ai Connectors
Add `https://www.happycluster.xyz/api/mcp` directly under **Settings → Connectors** (no API key or OAuth required).

### Test via `curl`
```bash
curl -X POST https://www.happycluster.xyz/api/mcp \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/call",
    "params": {
      "name": "search_jobs",
      "arguments": { "city": "new-york", "style": "mass-timber", "limit": 5 }
    }
  }'
```

---

## Tool: `search_jobs`

All arguments are optional and combine with logical **AND**.

| Parameter | Type | Examples / Purpose |
|---|---|---|
| `city` | `string` | Metro slug: `new-york`, `london`, `los-angeles`, `san-francisco`, `boston`, `seattle`, `washington-dc`, `miami`, `chicago`, `shanghai`, `beijing` |
| `studio` | `string` | Filter to a studio name or canonical slug (e.g. `cookfox`, `handel-architects-2`) |
| `style` | `string` | Studio built visual style: `mass-timber`, `minimalist-concrete`, `adaptive-reuse`, `brick-masonry`, `curtain-wall-glazing`, `courtyard-pavilions`, `stone-tectonics`, `hospitality-interiors`, `residential-extensions`, `cultural-civic` |
| `role` | `string` | Discipline slug: `architectural-designer`, `project-architect`, `interior-architect`, `project-manager`, `bim-computational`, `director-leadership` |
| `tool` | `string` | CAD / BIM / computational stack: `revit`, `autocad`, `rhino`, `grasshopper`, `archicad`, `vectorworks`, `sketchup`, `enscape` |
| `remote` | `boolean` | `true` for remote or hybrid roles |
| `salaryOnly` | `boolean` | `true` to return only roles disclosing salary bands |
| `minSalary` | `number` | Minimum annual pay floor in listing currency |
| `q` | `string` | Free-text keywords (studio, role title, city, skills) |
| `limit` | `number` | Result count `1–20` (default `10`) |

### Resources & Prompts Exposed
- `hc://jobs-catalog` — live supported city, software tool, studio style, and role slugs
- `hc://usage-guide` — query examples, rate limits, and citation rules
- `find-architecture-jobs` & `studio-hiring-shortlist` — ready-to-run prompt templates

---

## Example Prompts to Try

- *"Use HappyCluster to find New York mass-timber studios hiring right now with disclosed pay."*
- *"Check if COOKFOX has any open architecture roles and how their pay compares to NYC median."*
- *"Show London studios hiring Revit or Grasshopper architects with portfolio links."*
- *"Find remote architecture roles paying at least 90000."*

Every hit cites canonical HappyCluster links (`studioUrl` at `/firms/{slug}`, `roleUrl` at `/jobs/role/{slug}`), salary comparisons against local medians, and direct outbound `applyUrl` links. Full third-party job ad descriptions are never republished.

---

## HappyCluster Ecosystem

- **MCP Guide & Interactive Docs:** https://www.happycluster.xyz/developers
- **Live Architecture Jobs Storefront:** https://www.happycluster.xyz/jobs
- **Jobs Portfolio Matcher (rank hiring studios by your photos):** https://www.happycluster.xyz/brain/jobs
- **Messy (private visual memory for AI agents):** https://www.happycluster.xyz/products/brain
- **Architecture Studio Directory (4,000+ studios):** https://www.happycluster.xyz/firms
- **49,000+ Hiring & Salary Benchmark Briefing:** https://www.happycluster.xyz/data
- **Open Benchmark Dataset (CC-BY 4.0 CSVs):** https://github.com/David-IChunLin/happycluster-architecture-hiring-data · https://www.happycluster.xyz/data#open-dataset

## License

MIT
