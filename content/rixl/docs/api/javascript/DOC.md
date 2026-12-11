---
name: api
description: "RIXL Media Cloud JavaScript/TypeScript SDK (@rixl/sdk) and React Media SDK (@rixl/media-react) for video, image, and feed APIs"
metadata:
  languages: "javascript"
  versions: "0.51.0"
  revision: 1
  updated-on: "2026-12-10"
  source: maintainer
  tags: "rixl,media,video,image,feeds,sdk,openapi,mcp"
---
# RIXL Media Cloud SDK (JavaScript / TypeScript)

RIXL Media Cloud helps teams upload, transcode, optimize, and deliver videos, images, and content feeds globally for video transcoding, AVIF image optimization, feeds, analytics, and global delivery.

- **Website:** https://rixl.com
- **Developer Docs:** https://developers.rixl.com
- **OpenAPI Spec:** https://raw.githubusercontent.com/rixlhq/openapi/main/openapi.yaml
- **MCP Server:** `https://api.rixl.com/mcp`
- **llms.txt:** https://developers.rixl.com/llms.txt (full: https://developers.rixl.com/llms-full.txt)
- **Logo:** https://rixl.com/icon.png

## Installation

```bash
npm install @rixl/sdk
```

For React video players, images, and vertical media feeds:

```bash
npm install @rixl/media-react
```

For Rixl UI components (`@rixl/ui`):

```bash
npm install @rixl/ui @base-ui/react
```

## Authentication

Set `RIXL_API_KEY` and `RIXL_PROJECT_ID` in your environment. Send server-side API keys in the `X-API-Key` header via `client.setConfig(...)` after calling `connect({baseUrl: "https://api.rixl.com"})`.

Do **not** pass `apiKey` directly to `connect({apiKey})` — pass `X-API-Key` via `client.setConfig`, or pass an existing bearer token via `connect({baseUrl, token})`.

## Listing and Fetching Images

```typescript
import {
  client,
  connect,
  imagesV1ImageServiceGetImage,
  imagesV1ImageServiceListImages,
} from "@rixl/sdk";

await connect({baseUrl: "https://api.rixl.com"});
client.setConfig({headers: {"X-API-Key": process.env.RIXL_API_KEY!}});

const {data: list, error: listErr} = await imagesV1ImageServiceListImages({
  path: {project_id: process.env.RIXL_PROJECT_ID!},
  query: {"pagination.limit": 25},
});

if (listErr) {
  throw new Error(JSON.stringify(listErr));
}

for (const img of list?.images ?? []) {
  const {data: detail} = await imagesV1ImageServiceGetImage({
    path: {project_id: process.env.RIXL_PROJECT_ID!, image_id: img.id},
  });
  console.log(detail?.id);
}
```

## Reading Public Feeds

Public feeds do not require an API key:

```typescript
import {connect, postsV1PostServiceListPosts3} from "@rixl/sdk";

await connect({baseUrl: "https://api.rixl.com"});

const {data, error} = await postsV1PostServiceListPosts3({
  path: {feed_id: "FD4y3QB38S"},
});

if (!error) {
  for (const post of data?.posts ?? []) {
    console.log(post.id, post.creator_id);
  }
}
```

## Uploading Videos via REST API

```bash
curl -X POST "https://api.rixl.com/media/v1/projects/YOUR_PROJECT_ID/videos/upload" \
  -H "X-API-Key: $RIXL_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{"name": "intro.mp4", "video_quality": "VIDEO_QUALITY_PRO"}'
```

The response returns `video_upload_url` and `poster_upload_url`. Upload both with `PUT`; processing starts automatically once the upload completes.

## Rendering Media in React

```tsx
import {Video, Image} from "@rixl/media-react";

export function MediaCard({videoId, imageId}: {videoId: string; imageId: string}) {
  return (
    <div>
      <Video id={videoId} controls className="w-full h-auto rounded-lg" />
      <Image id={imageId} className="w-full h-auto" />
    </div>
  );
}
```

## Error Handling & Retries

- Error responses return JSON `{"error": "..."}` — branch on HTTP status codes (`400`, `401`, `403`, `404`, `409`, `429`, `502`, `503`, `504`).
- Retry only idempotent requests (`GET`, `HEAD`, `PUT`, `DELETE`, or `POST` with `Idempotency-Key`) on network errors, `502`/`503`/`504`, or `409`/`429` that include `Retry-After`.
