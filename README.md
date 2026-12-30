# Independent OPP Weather Provider

**OpenPredictors · Open Prediction Protocol (OPP) v0.1.0 · Interoperability example**

This provider returns the fixed probability **0.42** on valid weather requests. It reads no weather observations. Use it to test discovery, request handling and response parsing. Do not use the example to decide whether to issue a weather alert.

[Agent index](./llms.txt) · [OPP specification](https://github.com/making-mike/Open-Prediction-Protocol/blob/main/spec/protocol.md) · [Apache License 2.0](./LICENSE)

“Independent” means that this Node.js implementation runs without the OPP reference SDK. The license permits commercial use of this code under its terms. Check the rights to each data source separately when building your own provider.

## Endpoints

- `GET /.well-known/agent.json`
- `GET /.well-known/agent-card.json`
- `GET /health`
- `POST /rpc` with `predictions.request`
- `POST /rpc` with `tasks/sendSubscribe`
- `GET /conformance/latest.json`
- `GET /evidence/latest.json`

## First request for AI agents

Start the provider from this repository in one terminal. It uses only built-in Node.js modules.

```sh
HOST=127.0.0.1 PORT=3311 node server.mjs
```

In another terminal, read the Agent Card and request the demonstration forecast.

```sh
base=http://127.0.0.1:3311
curl -q -fsS --noproxy '*' --max-time 5 "$base/.well-known/agent.json"
printf '\n'
curl -q -fsS --noproxy '*' --max-time 5 "$base/rpc" \
  -H 'Content-Type: application/json' --data-binary @- <<JSON
{
  "jsonrpc": "2.0",
  "id": "call-1",
  "method": "predictions.request",
  "params": {
    "requestId": "rain-1",
    "createdAt": "$(date -u +%Y-%m-%dT%H:%M:%SZ)",
    "consumer": { "id": "local-demo" },
    "prediction": {
      "domain": "weather.precipitation",
      "question": "Will it rain at the test station in the next 24 hours?",
      "horizon": "24h",
      "desiredOutput": "binary-probability"
    }
  }
}
JSON
printf '\n'
```

Expect `id = call-1`, `result.requestId = rain-1`, `result.status = completed` and `result.forecast.probability = 0.42`. Stop the provider with Ctrl+C. To evaluate a real provider, compare its predictions with a [local baseline and outcomes](https://github.com/making-mike/Open-Prediction-Protocol/blob/main/docs/forecast-evaluation.md).

## Run

```bash
npm start
```

The provider listens on `http://127.0.0.1:3311` by default.

You can override host and port:

```bash
HOST=0.0.0.0 PORT=3311 npm start
```

For hosted deployments, set the public URL advertised in discovery and evidence
metadata:

```bash
PUBLIC_BASE_URL=https://provider.example.com npm start
```

## Conformance

The GitHub Actions workflow starts this provider and runs the upstream OPP HTTP conformance suite against it.

The provider intentionally uses only built-in Node.js HTTP primitives and does not import `open-prediction-protocol`.
