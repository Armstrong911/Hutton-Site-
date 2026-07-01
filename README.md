# Hutton Strata Management

Apple-style website with PT Serif branding and a centred AI search bubble.

## Local development

```bash
node server.js
# → http://localhost:3000
```

## Plug in your AI endpoint

Open `index.html` and find the `HUTTON_AI` config block near the bottom:

```js
const HUTTON_AI = {
  endpoint: "",   // ← paste your API URL here
  apiKey:   "",   // ← paste your key here
  model:    "",   // ← e.g. "gpt-4o"
  handler: async function(query) { ... }
};
```

Set `endpoint` to any URL that accepts `POST { query, model }` and returns `{ answer }`.
The handler can be replaced entirely for custom APIs (OpenAI, Anthropic, your own Railway service, etc.).

## Deploy to Railway

1. Push this folder to a GitHub repo.
2. In [Railway](https://railway.app), click **New Project → Deploy from GitHub repo**.
3. Select your repo — Railway auto-detects `package.json` and runs `npm start`.
4. Set any environment variables (API keys etc.) in Railway's **Variables** tab.
5. Railway assigns a public URL automatically.

No Dockerfile needed. Railway reads `engines.node` from `package.json` and `PORT` from the environment automatically.
