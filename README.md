# Redol Blind Box Knowledge Base & Media MCP Server

[![Website](https://img.shields.io/badge/Docs-redol.ai%2Fmcp--server-F97316)](https://redol.ai/mcp-server)
[![Endpoint](https://img.shields.io/badge/MCP-Streamable%20HTTP-10B981)](https://redol.ai/mcp)
[![Redol MCP connector](https://glama.ai/mcp/connectors/io.github.zzxthy/redol-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.zzxthy/redol-mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-zzxthy-redol-mcp-fb36d6b2/badge.svg)](https://www.tensorblock.co/mcp/servers/github-zzxthy-redol-mcp-fb36d6b2)


Remote Streamable HTTP [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server hosted by **[Redol](https://redol.ai)**.

- **Flagship Free Tier (0 credits after free sign-in):** Query **66 collectible blind-box series / 664 figures** (POP MART Labubu, SKULLPANDA, CRYBABY, Hirono, Dimoo, Molly, Smiski, Sonny Angel, and more) with verified boxed/unboxed gram weights, 3D inside-box clearance physics, shake & pinch feel guides, secret chase odds, secondary resale price ranges (USD & CNY), and AI box-clue reverse identification.
- **Optional Pro Add-on (Unified Credits):** Inspect and clean AI SynthID & visible watermarks, hardcoded video captions, and animated GIF/WebP watermarks on the exact same MCP connection.

---

## Endpoint & Authentication

| Field | Value |
| --- | --- |
| **MCP Endpoint (Streamable HTTP)** | `https://redol.ai/mcp` |
| **Authentication** | API key (`x-api-key: rtk_...` or `Authorization: Bearer rtk_...`) |
| **Free API Key** | Sign in free at [redol.ai/user/api-keys](https://redol.ai/user/api-keys) |
| **Documentation** | [redol.ai/mcp-server](https://redol.ai/mcp-server) |
| **3D Blind Box Encyclopedia** | [redol.ai/blind-box-3d/catalog](https://redol.ai/blind-box-3d/catalog) |

> **Zero credits required for Blind Box Knowledge Base tools:** Any free signed-in Redol account can generate an API key and call all 5 `blind_box_*` tools + `get_quota` immediately (rate-limited at 30 requests/minute per key). Paid `media_*` cleanup tools require Redol Premium and an explicit media spending limit on the key.

---

## Quickstart

### Claude Code CLI

```bash
claude mcp add --transport http redol https://redol.ai/mcp --header "x-api-key: YOUR_API_KEY"
```

### VS Code / Cursor (`mcp.json`)

```json
{
  "servers": {
    "redol": {
      "type": "http",
      "url": "https://redol.ai/mcp",
      "headers": {
        "x-api-key": "${input:redol-api-key}"
      }
    }
  },
  "inputs": [
    {
      "id": "redol-api-key",
      "type": "promptString",
      "description": "Redol API key (free at https://redol.ai/user/api-keys)",
      "password": true
    }
  ]
}
```

### Claude Desktop / Standard MCP Clients

```json
{
  "mcpServers": {
    "redol": {
      "url": "https://redol.ai/mcp",
      "headers": {
        "x-api-key": "YOUR_API_KEY"
      }
    }
  }
}
```

---

## Tools Reference

### Free Blind Box Knowledge Base Tools (`0 credits` · Read-only)

| Tool | Description |
| --- | --- |
| `blind_box_list_series` | Browse and filter all 66 series by keyword, brand, franchise (`labubu`, `smiski`, `skullpanda`, `sonny-angel`, `hirono`, `crybaby`, `dimoo`, `molly`), packaging type, or weight availability. Supports `locale: "en" \| "zh"`. |
| `blind_box_get_series` | Fetch a series' complete picking sheet: box dimensions (mm), regular & secret lineup, pull odds, gram weights (sortable heaviest/lightest), shake overview, and FAQs. |
| `blind_box_search_figures` | Search across 664 figures in English or Chinese by character name, secret-only flag, boxed gram weight range (`minWeightG` / `maxWeightG`), or resale market tier. |
| `blind_box_get_figure` | Get one figure's full picking dossier: boxed/unboxed grams, 3D bounding box & clearance (mm), center of mass, vertical/lateral shake feel, pinch tips, pull odds, USD/CNY resale prices, and 3D viewer URL. |
| `blind_box_match_box_clues` | Reverse-identify likely figures inside a sealed box from scale weight (g), vertical/lateral shake play (`tight`/`medium`/`loose`), center of mass (`top`/`center`/`bottom`), and tactile notes using 3D geometry. |
| `get_quota` | Check your account plan, Blind Box Knowledge Base free-tier access, available credits, and optional 24-hour media spending limit. |

### Optional Pro Media Cleanup Tools (`media_*`)

Available when using a Redol Premium API key with media processing enabled:

- `media_prepare_upload` — Create a private temporary upload URL (free)
- `media_inspect` — Inspect dimensions, duration, subtitle tracks, and regions (free)
- `media_preview` — Generate a free animation or caption repair sample
- `media_quote` — Preview exact credit cost before running (free)
- `media_run` — Run AI SynthID / visible watermark / subtitle / GIF cleanup after quote approval
- `media_job` — Poll processing status
- `media_result` — Retrieve the temporary download link (settled once on first delivery)

---

## Example Prompts to Try

- *"Which POP MART Labubu series are in the Redol catalog, and what are their secret figures?"*
- *"My Labubu Lazy Yoga sealed box weighs 130.5g, has loose vertical shake, tight side-to-side fit, and feels bottom-heavy. Which figure is most likely inside?"*
- *"Compare the boxed weights and resale prices of every secret figure in Smiski Living and Sonny Angel Hippers Dreaming."*
- *"查一下泡泡玛特心动马卡龙隐藏款栗子可可的克重、摇盒手感和二手参考价。"*

---

## Related Redol Links

- **MCP Setup & Live Demo:** [https://redol.ai/mcp-server](https://redol.ai/mcp-server)
- **3D Blind Box Catalog (66 Series / 664 Figures):** [https://redol.ai/blind-box-3d/catalog](https://redol.ai/blind-box-3d/catalog)
- **3D Acoustic Shake Scanner:** [https://redol.ai/blind-box-3d](https://redol.ai/blind-box-3d)
- **AI SynthID Watermark Remover:** [https://redol.ai/synth-id-remover](https://redol.ai/synth-id-remover)
- **Video & GIF Watermark Remover:** [https://redol.ai/video-watermark-remover](https://redol.ai/video-watermark-remover) · [https://redol.ai/gif-watermark-remover](https://redol.ai/gif-watermark-remover)

## Disclaimer

Independent collector reference knowledge base, unaffiliated with POP MART, Dreams Inc., or any toy manufacturer. Community weights and 3D clearance figures are reference estimates with batch tolerance; please follow store rules and handle sealed boxes gently.

## License

Documentation and server manifests in this repository are licensed under the [MIT License](./LICENSE).
