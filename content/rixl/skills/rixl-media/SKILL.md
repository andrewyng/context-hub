---
name: rixl-media
description: "Guide for integrating Rixl video, image, and feed APIs, hosted MCP server, and multi-language SDKs"
metadata:
  revision: 1
  updated-on: "2026-12-10"
  source: maintainer
  tags: "rixl,media,video,image,feeds,mcp,openapi"
---
# Rixl Media Integration Skill

Use this skill when building or debugging media workflows (video transcoding/HLS, AVIF image optimization, social feeds, analytics) with Rixl.

## Canonical Endpoints

- **Main site & llms.txt:** https://rixl.com/llms.txt (full: https://rixl.com/llms-full.txt)
- **Developer docs & llms.txt:** https://developers.rixl.com/llms.txt (full: https://developers.rixl.com/llms-full.txt)
- **Rixl UI llms.txt:** https://ui.rixl.com/llms.txt
- **REST API base URL:** `https://api.rixl.com`
- **OpenAPI 3.1 spec:** https://raw.githubusercontent.com/rixlhq/openapi/main/openapi.yaml
- **Hosted MCP server:** `https://api.rixl.com/mcp` (multi-platform plugins & skills at https://github.com/rixlhq/skills)

## Official SDK Packages

- **JavaScript / TypeScript REST SDK:** `@rixl/sdk` (`https://github.com/rixlhq/rixl-js`)
- **React / Core Media Players & Feeds:** `@rixl/media-react`, `@rixl/media-core`, `@rixl/media-angular`, `@rixl/media-astro`, `@rixl/media-lit`
- **UI Design System:** `@rixl/ui` (`https://ui.rixl.com`)
- **Python:** `rixl` (`https://github.com/rixlhq/rixl-python`)
- **Go, Rust, PHP, Ruby, Java, C#, Terraform:** `rixlhq/rixl-go`, `rixlhq/rixl-rust`, `rixlhq/rixl-php`, `rixlhq/rixl-ruby`, `rixlhq/rixl-java`, `rixlhq/rixl-csharp`, `rixlhq/terraform-provider-rixl`

## Connecting the Rixl MCP Server

Create a project API key in the RIXL Media Cloud dashboard (`Project > API Keys`), and connect your MCP client to `https://api.rixl.com/mcp`.

### Example Prompts
- "Transcode this video to adaptive HLS via RIXL Media Cloud and return the playback URL"
- "Show my top 5 videos by viewer engagement and drop-off points this month"
- "Optimize and deliver responsive images from my RIXL content feed"

Or install via the official skills plugin (`https://github.com/rixlhq/skills`):

```bash
npx skills add https://github.com/rixlhq/skills
```

## Two-Step Media Upload Pattern

1. Call `POST https://api.rixl.com/media/v1/projects/{project_id}/videos/upload` with `X-API-Key` and `Idempotency-Key` headers.
2. `PUT` the binary media file to the returned `video_upload_url` (and optional poster to `poster_upload_url`). Rixl transcodes adaptive HLS/DASH renditions and thumbnails automatically.
