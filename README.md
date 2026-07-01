# ArtifactOS — MCP Server

**Save, version & share AI-generated HTML artifacts** (canvases, dashboards, mini-apps, reports) as shareable, versioned links — straight from your AI. So your work doesn't disappear when the chat closes.

🌐 **Product:** https://artifactos.studio
🔌 **Type:** Remote MCP server (Streamable HTTP) · works as a custom connector in Claude and any MCP client.

## Connect (Claude)

1. In ArtifactOS → **Settings → Developers**, copy your connector link.
2. In Claude → **Settings → Connectors → Add custom connector** → paste the link → **Add**.
3. Done — no config files.

Endpoint: `https://artifactos.studio/api/mcp` (header auth: `Authorization: Bearer aos_…`) or the paste-one-link URL `https://artifactos.studio/api/mcp/<key>`.

## Tools

| Tool | What it does |
|---|---|
| `list_artifacts` | List your saved artifacts |
| `get_artifact` | Open a saved artifact (HTML + version) |
| `find_in_artifact` | Search inside an artifact |
| `edit_artifact` | Byte-safe find-and-replace edits → publish a new version |
| `publish_version` | Publish a shareable, versioned link |
| `create_artifact` | Save & share a new artifact |

## Registry

Published to the [Official MCP Registry](https://registry.modelcontextprotocol.io) as `io.github.martindfarre/artifactos`. See [`server.json`](./server.json).

---

ArtifactOS is a hosted product; this repository is the public home for its MCP server metadata and docs.
