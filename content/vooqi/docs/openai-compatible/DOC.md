---
name: openai-compatible
description: "Connect server-side JavaScript to Vooqi API's OpenAI-compatible chat endpoint"
metadata:
  languages: "javascript"
  versions: "4.104.0"
  revision: 1
  updated-on: "2026-12-28"
  source: community
  tags: "vooqi,api,llm,chat,openai-compatible"
---

# Vooqi API: OpenAI-compatible chat in JavaScript

Use the `openai` JavaScript package to send chat requests through
[Vooqi API (伍六七API)](https://vooqi.xyz/). This guide covers `openai@4.104.0`;
the frontmatter version is the client package version, not the gateway's `/v1`
path. Vooqi's own [integration guide](https://vooqi.xyz/docs/guide.md) documents
the endpoint and account setup.

## Configure a server-side client

Install the client in a Node.js project:

```sh
npm install openai@4.104.0
```

Create a Vooqi API key in the [key dashboard](https://vooqi.xyz/keys). A key is
bound to a platform group; use a group that supports OpenAI-compatible chat.
Set `VOOQI_API_KEY` to that key and `VOOQI_MODEL` to an available model ID for
that key. A website password, recharge code, group display name, or model ID
copied from another provider is not a substitute.

Save this as `quickstart.mjs` and run it with `node quickstart.mjs`:

```javascript
import OpenAI from 'openai';

const apiKey = process.env.VOOQI_API_KEY;
const model = process.env.VOOQI_MODEL;
if (!apiKey || !model) {
  throw new Error('Set VOOQI_API_KEY and VOOQI_MODEL before running this example.');
}

const client = new OpenAI({
  apiKey,
  baseURL: 'https://vooqi.xyz/v1',
  timeout: 120_000,
  maxRetries: 0,
});

const result = await client.chat.completions.create({
  model,
  messages: [{ role: 'user', content: 'Reply with OK.' }],
  stream: false,
});

console.log(result.choices[0]?.message?.content ?? '');
```

The SDK appends `/chat/completions` to the base URL and sends bearer
authentication. Set the base URL to `https://vooqi.xyz/v1`, not to a complete
request path. Avoid duplicating `/v1` when configuring other clients.

## Select a model for the key

The gateway documents `GET /v1/models` as the list of models visible to the
current key. With the client above, retrieve that list explicitly when needed:

```javascript
const models = await client.models.list();
for (const model of models.data) {
  console.log(model.id);
}
```

Choose a returned ID appropriate for the key's group. Model visibility alone
does not guarantee every request will succeed: balance, limits, and channel
availability still apply. Consult the [model and pricing page](https://vooqi.xyz/model-plaza?embedded=1)
for current offerings and the [usage dashboard](https://vooqi.xyz/usage) for
recorded usage. Requests can consume paid account balance.

## Integration checks

- Keep the API key on the server. Do not commit it, log it, or embed it in a
  browser bundle.
- Start with one short request. This example disables automatic retries to
  avoid repeating billable requests during setup.
- If the client receives HTML or a path error, check the base URL and appended
  path before changing models.
- If a key or model is rejected, confirm the key's group, exact model ID,
  balance, and the gateway's error response. Changing only the model name does
  not change the group bound to the key.
- Vooqi also documents an Anthropic-native interface, whose SDK base URL is
  `https://vooqi.xyz`. Its request and response formats differ; do not use this
  chat-completions example for that interface.

## Sources

- [Vooqi integration guide](https://vooqi.xyz/docs/guide.md)
- [Vooqi documentation](https://vooqi.xyz/docs/)
- [OpenAI JavaScript client v4.104.0](https://github.com/openai/openai-node/tree/v4.104.0)
