---
name: tunnels
description: "The Python SDK for rstream tunnels serves FastAPI directly through an ASGI adapter without a local listening port. Both processes connect outbound. The caller dials the private service by name."
metadata:
  languages: "python"
  versions: "0.9.0"
  revision: 2
  updated-on: "2026-12-27"
  source: community
  tags: "rstream,rstreamlabs-rstream,python,asgi,fastapi,private-tunnels,bytestream"
---

# Private access to FastAPI with rstream

The rstream Python SDK accepts HTTP requests on tunnel streams and passes them to an ASGI application in the same process. The application opens an outbound connection to the Engine. It needs no local HTTP listener.

A published tunnel gives ordinary HTTP clients an address. A private tunnel has a name, and a client needs permission to open a stream to it. The application code is the same in both cases. This guide uses a private tunnel.

## Prepare the two processes

Use a hosted Pro or Enterprise project, or a self-hosted Community Edition Engine. Configure the application and its caller for the same project or Engine. They can run on separate networks. On the hosted service, the application needs permission to create the tunnel and its caller needs permission to open a stream to it. Restrict the caller to the intended service.

Follow the [SDK configuration guide](https://github.com/rstreamlabs/rstream-python/blob/main/docs/000-getting-started.md) before starting either process. The programs read each process's own configuration. Keep credentials outside the source files.

Install the [Python distribution](https://pypi.org/project/rstreamlabs-rstream/0.9.0/) in a clean virtual environment on each machine. Python 3.10 or later is required. The import name is `rstream`. The distribution named `rstream` on PyPI is a RabbitMQ client that uses the same module name. Keep the two packages in separate environments.

```sh
python -m pip install "rstreamlabs-rstream[asgi,api]==0.9.0" fastapi
```

## Run the application

Save the following as `service.py` and run `python service.py`. Use a tunnel name that is free in the project. If you change it, use the same name in the client.

```python
import asyncio
from contextlib import suppress

import rstream
import rstream.asgi
from fastapi import FastAPI

app = FastAPI()


@app.get("/items/{item_id}")
async def item(item_id: int):
    return {"id": item_id}


async def main():
    async with (
        app.router.lifespan_context(app),
        rstream.Client.from_env() as client,
        await client.connect() as control,
    ):
        tunnel = await control.create_tunnel(name="inventory-api", publish=False)
        print("Private tunnel ready", flush=True)
        await rstream.asgi.serve(app, tunnel)


if __name__ == "__main__":
    with suppress(KeyboardInterrupt):
        asyncio.run(main())
```

The application enters its lifespan context explicitly. The adapter handles HTTP/1.1 requests. It does not dispatch ASGI lifespan or WebSocket events.

The client owns the control channel returned by `await client.connect()`. Keep the channel open while serving requests. In version 0.9.0, `await control.create_tunnel(...)` returns a `BytestreamTunnel`. Assign it to a variable and pass it directly to the ASGI adapter. Using the tunnel itself in an `async with` statement raises a `TypeError`.

## Request an item

Once the tunnel is ready, run the following as `python caller.py` on the client machine. The caller uses `await client.dial("inventory-api")` directly, without opening a control channel. The resulting stream supports `async with`. A single HTTP/1.1 request with `Connection: close` is enough to read the response to EOF.

```python
import asyncio
import sys

import rstream


async def main():
    async with (
        rstream.Client.from_env() as client,
        await client.dial("inventory-api") as stream,
    ):
        stream.write(
            b"GET /items/42 HTTP/1.1\r\n"
            b"Host: inventory-api\r\n"
            b"Connection: close\r\n\r\n"
        )
        await stream.drain()
        chunk = await stream.read(4096)
        if not chunk:
            raise SystemExit("The stream closed before the HTTP response.")
        while chunk:
            sys.stdout.buffer.write(chunk)
            chunk = await stream.read(4096)


if __name__ == "__main__":
    asyncio.run(main())
```

Expect HTTP 200 and a JSON body containing `{"id":42}`. An empty stream is a failed request, even if the connection to the Engine succeeded. If this happens or the caller cannot open the stream, check the project or Engine, the tunnel name and the caller's permissions. If FastAPI returns an HTTP error, check the route and its parameters.

For standard HTTP clients, see [publishing the same application with token authentication](https://rstream.io/guides/serve-a-fastapi-app-through-rstream-tunnels#add-edge-policy). For a service that already listens on a local port, see [private forwarding with the CLI](https://rstream.io/docs/tunnels/private-tunnels).
