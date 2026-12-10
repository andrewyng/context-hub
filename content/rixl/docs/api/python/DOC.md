---
name: api
description: "Rixl Media Platform Python SDK (rixl) async Kiota client for video, image, feed, and organization APIs"
metadata:
  languages: "python"
  versions: "1.5.0"
  revision: 1
  updated-on: "2026-12-10"
  source: maintainer
  tags: "rixl,media,video,image,feeds,sdk,python,openapi"
---
# Rixl Media Platform SDK (Python)

Official async Python client (`rixl`) for the Rixl REST API, generated with Microsoft Kiota. Requires Python 3.10+.

- **Website:** https://rixl.com
- **Developer Docs:** https://developers.rixl.com
- **OpenAPI Spec:** https://raw.githubusercontent.com/rixlhq/openapi/main/openapi.yaml
- **llms.txt:** https://developers.rixl.com/llms.txt

## Installation

```bash
pip install rixl
```

## Authentication and Initialization

Always pass `base_url="https://api.rixl.com"` to `HttpxRequestAdapter`.

```python
import asyncio
import os

from kiota_abstractions.authentication.api_key_authentication_provider import (
    ApiKeyAuthenticationProvider,
    KeyLocation,
)
from kiota_http.httpx_request_adapter import HttpxRequestAdapter

from rixl_sdk.rixl_client import RixlClient


async def main() -> None:
    auth = ApiKeyAuthenticationProvider(
        key_location=KeyLocation.Header,
        api_key=os.environ["RIXL_API_KEY"],
        parameter_name="X-API-Key",
    )
    adapter = HttpxRequestAdapter(auth, base_url="https://api.rixl.com")
    client = RixlClient(adapter)

    page = await client.media.v1.projects.by_project_id(
        os.environ["RIXL_PROJECT_ID"]
    ).images.get()

    for image in page.images or []:
        print(image.id, image.width, image.height)


asyncio.run(main())
```

## Error Handling & Idempotency

- Branch on HTTP status code; never rely on error message strings.
- For `POST` retries (such as media upload initialization), include an `Idempotency-Key` header and only retry `502`/`503`/`504` or `409`/`429` responses carrying `Retry-After`.
