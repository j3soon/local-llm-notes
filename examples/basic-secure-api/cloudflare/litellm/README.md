# LiteLLM Proxy

Standalone OpenAI-compatible gateway for Azure OpenAI, optional direct OpenAI, and self-hosted Qwen4 load-balanced across two llama.cpp servers. [Compose](./compose.yaml) follows the [official quickstart](https://raw.githubusercontent.com/BerriAI/litellm/main/docker/docker-compose.quickstart.yml), with LiteLLM 1.110.1, Postgres, NGINX, and Cloudflare Tunnel in the separate `local-llm-proxy` project. Keep the [llama.cpp stack](../compose.yaml) running for Qwen; GPT requests work independently.

## Setup

From `examples/basic-secure-api/cloudflare/litellm`:

```sh
./scripts/gen_env.sh
```

This generates `.env` with provider settings and independent master, salt, client, and database secrets. **Client keys must also be registered after startup**, as shown below. The script requires `openssl`, `jq`, and `awk`, reuses existing values, and asks before overwriting `.env`. [`.env.example`](./.env.example) is the source for comments, spacing, and variable order; the script replaces its values. It backs up the original with mode 600 and writes only template settings; extra variables are removed. Alternatively, copy `.env.example`, fill its values, and run `chmod 600 .env`.

Every run asks `Append a new client key? [y/N]`. Answer yes to generate a token with a unique `key_alias`, then enter a native `models` JSON array or press Enter for the YAML default (Qwen). Use `["all-proxy-models"]` for full access. The prompt repeats so you can append several keys; existing entries and tokens are preserved. Confirm the final overwrite to save, then run `./scripts/create_virtual_key.sh` to register the new keys. To use a different environment file, pass its path to both scripts.

`APP_API_KEYS` must contain valid JSON: separate entries with commas, but omit the comma after the final entry. The generator writes one key object per line and leaves the file unchanged if the JSON is invalid.

Configure providers in `.env` and [litellm-config.yaml](./litellm-config.yaml):

- **Azure:** enabled by default for `azure/gpt-6.1-sol`, `azure/gpt-6.1-terra`, and `azure/gpt-6-luna`. Set `AZURE_API_KEY`, `AZURE_API_BASE` to the resource root without a trailing slash, and `AZURE_API_VERSION=v1`. Azure deployment names must match `litellm_params.model`.
- **Qwen:** set `LLAMA_CPP_API_BASE` to the always-on upstream HTTPS endpoint, such as `https://llm.example.com/v1`, and `LLAMA_CPP_API_KEY` to its `LLM_API_KEY`. Set `LLAMA_CPP_API_BASE_SECONDARY` and `LLAMA_CPP_API_KEY_SECONDARY` the same way for the occasionally powered-on server, or comment out its `qwen-secondary` block. `gen_env.sh` reuses values saved under the former `VLLM_*` names. Keep the `hosted_vllm/` provider prefix in `litellm_params.model`, which forwards `chat_template_kwargs` to llama.cpp; clients use the full served name `unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_XL`.
- **Direct OpenAI:** uncomment its model entries, then set `OPENAI_API_KEY`.
- **Unused providers:** comment out their complete model entries and their names in `default_key_generate_params.models`. Empty API keys do not reliably disable models. Keep at least one active model.

Create a separate [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/setup/), set `CLOUDFLARE_TUNNEL_TOKEN` and `SERVER_NAME`, and point its public hostname to `http://nginx:80`. Enable [Always Use HTTPS](https://developers.cloudflare.com/ssl/edge-certificates/additional-options/always-use-https/) and set [Minimum TLS Version](https://developers.cloudflare.com/ssl/edge-certificates/additional-options/minimum-tls-version/) to **TLS 1.2**. The llama.cpp upstream uses its own tunnel; no shared Docker network is required.

Start and register the client keys:

```sh
docker compose config --quiet
docker compose up -d --wait
./scripts/create_virtual_key.sh
docker compose ps
```

Registration requires `python3`, `PyYAML` (`python3 -m pip install PyYAML`), and local access. Declaring `APP_API_KEYS` alone does not create Virtual Keys in Postgres or the Admin UI. Keep the master key for administration.

`APP_API_KEYS` is a JSON array of native `/key/generate` request objects:

```dotenv
APP_API_KEYS='[
  {"key_alias":"full-access","key":"sk-...full...","models":["all-proxy-models"]},
  {"key_alias":"qwen-only","key":"sk-...qwen..."}
]'
```

Use distinct tokens. Omitted `models` or `[]` uses `default_key_generate_params.models` in YAML, which allows only Qwen. An explicit list uses client-facing model names; `["all-proxy-models"]` allows all current and future proxy models. Other native arguments, such as `max_budget`, `rpm_limit`, or `metadata`, pass through on creation.

The script supplies `allowed_routes: ["llm_api_routes", "/health/latest"]` unless overridden. Avoid `key_type: "llm_api"`: LiteLLM replaces that route list and excludes health results. See the pinned [request schema](https://github.com/BerriAI/litellm/blob/v1.110.1/litellm/proxy/_types.py) and [generation defaults](https://github.com/BerriAI/litellm/blob/v1.110.1/litellm/proxy/management_endpoints/key_management_endpoints.py).

Rerunning registration skips matching model permissions. If an existing token has different permissions, it shows current and desired rules and asks `Update model access? [y/N]`. Confirmation updates only `models`; other settings and spend history stay intact. Without an interactive terminal, the update is skipped and reported.

Model order is ignored, and unrestricted rules (`[]`, `["*"]`, `["all-proxy-models"]` in stored keys) compare equally. Changing the YAML default also affects the desired permissions for entries omitting `models` or using `[]`; restart LiteLLM before registering against changed YAML. Removing an entry does not revoke its key; use the local Admin UI to revoke it.

Run the local registration tests with `python3 tests/virtual_keys_test.py` (requires PyYAML; no live gateway needed).

Run Compose commands from this directory. After changing model configuration, run `docker compose restart litellm`; after changing environment variables or mounts, run `docker compose up -d` and `docker compose restart nginx`. After changing NGINX configuration, restart `nginx`.

## Azure API

Azure uses the [v1 API](https://learn.microsoft.com/en-us/azure/foundry/openai/api-version-lifecycle?tabs=python#api-version-changelog). LiteLLM's `api_version: v1` selects `/openai/v1/` without a dated query parameter; LiteLLM adds this path to the resource root.

Keep Azure `model_info.id` values stable and unique for [database reconciliation](https://github.com/BerriAI/litellm/blob/v1.110.1/litellm/proxy/proxy_server.py). If a deployment name differs from its underlying model, set `model_info.base_model` for pricing. The optional Model Router entry has no fixed base model because its underlying model varies. See [LiteLLM Azure](https://docs.litellm.ai/docs/providers/azure) and [Microsoft Model Router](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-router).

## Qwen load balancing

Two deployments share the client model name `unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_XL`: `qwen-primary` (always on) and `qwen-secondary` (occasionally powered on). Both servers run the same model and configuration. They share token limits, capabilities, reasoning settings, and pricing through YAML merge keys, with separate endpoints, keys, and IDs. `least-busy` chooses the healthy deployment with the fewest active requests tracked by LiteLLM. Direct traffic to llama.cpp is not counted; multiple proxy workers need Redis to share counts. See [routing strategies](https://docs.litellm.ai/docs/proxy/load_balancing).

Each Qwen deployment sets `litellm_params.max_parallel_requests: 8`, a gateway concurrency cap per proxy worker. Clients can read the configured value in each deployment's `litellm_params` from `GET /v1/model/info` using their application key. This cap includes calls waiting on the upstream and matches llama.cpp's eight slots (`--parallel 8`); it does not report current occupancy. See [LiteLLM concurrency limits](https://docs.litellm.ai/docs/routing#max-parallel-requests-async).

Both deployments advertise a 262,144-token context, input ceiling, and output ceiling through `/v1/model/info` and `/v1/models`. These ceilings share one prompt-plus-output budget; they cannot be added together. Keep them aligned with llama.cpp's `--ctx-size`. That context is one pool shared by all eight slots: one request can use all of it, but when concurrent requests together exceed it, llama.cpp fails one with HTTP 500. llama.cpp accepts `max_tokens` beyond the context and stops generating when the context is full. Explicit shared metadata keeps discovery stable during upstream outages and advertises verified streaming, caching, parallel tools, system messages, JSON schema, and supported endpoints; `supports_tool_choice` is false because llama.cpp honors only `tool_choice: auto` for this model. llama.cpp's `/v1/models` reports the model's 1,048,576-token training context rather than `--ctx-size`, and LiteLLM's [upstream discovery](https://github.com/BerriAI/litellm/blob/v1.110.1/litellm/llms/openai_like/model_info.py) imports token limits only. See [validation and references](./docs/qwen-metadata-validation.md).

Every 30 seconds, LiteLLM probes only the Qwen group (`background_health_check_model_groups`), so Azure receives no background requests. Each probe is a short chat request (16 output tokens, 15-second timeout) using the deployment's defaults. With `enable_health_check_routing`, a deployment whose latest probe failed is skipped until a probe passes; powering the secondary on or off needs no restart. If every Qwen probe fails, routing ignores health state instead of rejecting requests.

Failover is not instant. With `num_retries: 0`, requests routed to the secondary after it goes offline fail with HTTP 500 until the next probe excludes it, typically within 30 seconds plus the probe timeout. LiteLLM's default 5-second failure cooldown may shorten this window. A restored server rejoins after its next passing probe.

**Session affinity** keeps a conversation on one server so llama.cpp reuses its prompt cache instead of filling both caches. With `session_affinity`, requests carrying a session ID are pinned to the deployment that served the session first, for one hour (`deployment_affinity_ttl_seconds`); new sessions use least-busy routing. Send `x-session-id`, `x-litellm-session-id`, or a vendor header such as `x-claude-code-session-id`, or put `session_id` in the request `metadata`; the body field `litellm_session_id` is not used. Requests without a session ID use least-busy routing. A session pin can select a busier server; simultaneous routing decisions can race, so the eight-request caps may still return HTTP 429. A pin to an unhealthy server falls back to a healthy one and returns once its server recovers. Pins live in LiteLLM's memory and reset on restart. `usage.prompt_tokens_details.cached_tokens` reports reuse. Do not enable `deployment_affinity`: it pins all clients sharing an API key to one deployment.

Identify each deployment by ID in the local Admin UI:

- **Health Checks:** lists `qwen-primary` and `qwen-secondary` separately. Stored status changes immediately; unchanged results are saved hourly.
- **Logs:** filter by Model ID. Enable **Hide Health Checks**: each probe is logged under `litellm-internal-health-check`, about two rows per minute per deployment.
- **Responses:** the `x-litellm-model-id` header names the serving deployment.

```sh
. ./.env
CLIENT_API_KEY="$(printf '%s' "$APP_API_KEYS" | jq -er '.[] | select(.key_alias == "qwen-only") | .key')"
curl -fsS "https://$SERVER_NAME/health/latest" \
  -H "Authorization: Bearer $CLIENT_API_KEY"
```

`GET /health/latest` reads saved background-check results without triggering inference. LiteLLM 1.110.1 returns proxy-wide records, including deployment IDs, timestamps, and error messages; results are not filtered by the key's model permissions. An empty `latest_health_checks` object means no results have been saved. Only Qwen is probed by this configuration, so absent models have no reported status. See the pinned [endpoint implementation](https://github.com/BerriAI/litellm/blob/v1.110.1/litellm/proxy/health_endpoints/_health_endpoints.py).

See [health checks](https://docs.litellm.ai/docs/proxy/health), [load balancing](https://docs.litellm.ai/docs/proxy/load_balancing), and the pinned [health loop](https://github.com/BerriAI/litellm/blob/v1.110.1/litellm/proxy/proxy_server.py), [router filter](https://github.com/BerriAI/litellm/blob/v1.110.1/litellm/router.py), and [session affinity](https://github.com/BerriAI/litellm/blob/v1.110.1/litellm/router_utils/pre_call_checks/deployment_affinity_check.py). [tests/qwen_failover_test.py](./tests/qwen_failover_test.py) checks routing under load, session pinning, failover, and recovery against local mock servers. After deploying, `python3 tests/qwen_cache_affinity_test.py` confirms pinning and cache reuse through the public endpoint with small Qwen requests. Results are in [docs/qwen-load-balancing-validation.md](./docs/qwen-load-balancing-validation.md).

## Admin access and security

Open <http://127.0.0.1:14000/ui> on the Docker host. Sign in as `admin` with `LITELLM_MASTER_KEY` as the password. From another computer:

```sh
ssh -N -L 14000:127.0.0.1:14000 user@docker-host
```

`LITELLM_BIND=127.0.0.1:` and `LITELLM_PORT=14000` publish container port 4000 on loopback port 14000; the trailing colon is required. To disable local access, remove/comment the `litellm.ports` section. `LITELLM_BIND` selects an address and cannot disable port publishing.

The public tunnel connects through dedicated NGINX rules. The UI, docs, and management APIs are blocked. Only these authenticated routes are allowed:

- `GET /v1/models`
- `GET /v1/model/info`
- `GET /health/latest`
- `POST /v1/chat/completions`
- `POST /v1/responses`

LiteLLM authenticates bearer tokens, including virtual keys. Model metadata is filtered by permissions and removes sensitive connection fields. Provider credentials stay on the proxy. See the [UI guide](https://docs.litellm.ai/docs/proxy/ui) and [virtual-key documentation](https://docs.litellm.ai/docs/proxy/virtual_keys).

## Key limits

`default_key_generate_params` sets Qwen-only model permissions, **$20 per 30 days**, and **240 requests per minute**. Clients sharing a key share those limits. Each additional key receives its own budget and rate limit. Qwen's nominal cost is negligible relative to the dollar budget.

Each model API call counts toward RPM; an agent run can make several calls. Streaming chunks do not count separately. RPM limits frequency; `max_parallel_requests` separately limits simultaneous requests ([rate limits](https://docs.litellm.ai/docs/proxy/users)).

Defaults are copied when a key is registered. Registration prompts before updating existing model permissions. Change other existing settings through the local Admin UI or `/key/update`.

## Requests and reasoning

Clients use `https://$SERVER_NAME/v1` with a registered token. Select the full-access example key to call Azure:

```sh
. ./.env
CLIENT_API_KEY="$(printf '%s' "$APP_API_KEYS" | jq -er '.[] | select(.key_alias == "full-access") | .key')"
curl -fsS "https://$SERVER_NAME/v1/models" \
  -H "Authorization: Bearer $CLIENT_API_KEY"

curl -fsS "https://$SERVER_NAME/v1/chat/completions" \
  -H "Authorization: Bearer $CLIENT_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"model":"azure/gpt-6-luna","messages":[{"role":"user","content":"What is 17 times 23?"}],"reasoning_effort":"low"}'
```

All configured models support streaming. Set `stream: true` and, for Chat Completions, `stream_options: {"include_usage": true}` to receive final token usage. Read the stream through completion.

| Model | Default reasoning | Advertised options |
| --- | --- | --- |
| Qwen | high | none, low, high, xhigh |
| GPT Luna | low | none, low, medium, high, xhigh, max |
| GPT Terra | medium | low, medium, high, xhigh |
| GPT Sol | medium | low, medium, high, xhigh, max |

GPT accepts `reasoning_effort`. Qwen uses `chat_template_kwargs`: `enable_thinking: false` disables reasoning; otherwise set `enable_thinking: true` and `reasoning_effort` to low, high, or xhigh. A client's `chat_template_kwargs` replaces the deployment default instead of merging with it. In the Python SDK, pass these through `extra_body`. Clients may override deployment defaults. Metadata's `chat_reasoning_options` advertises parameters for clients; the upstream validates them. Qwen returns reasoning text in `reasoning_content`, while GPT may return reasoning token counts without text. See the [Qwen4 template](https://huggingface.co/Qwen/Qwen4-35B-A3B/blob/main/tokenizer-compat/chat_template.jinja).

Qwen supports image input through `image_url` content parts ([model card](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)). For tool calls, send standard `tools` with `tool_choice: auto`, execute the returned calls in the client, and send their results with matching `tool_call_id` values. llama.cpp parses Qwen4 reasoning and tool calls with `--jinja`; `tool_choice: required` or a named function returns plain text. LiteLLM does not execute tools. See [LiteLLM's vLLM provider](https://docs.litellm.ai/docs/providers/vllm) and [llama.cpp function calling](https://github.com/ggml-org/llama.cpp/blob/master/docs/function-calling.md).

## Usage, costs, and logs

- **Non-streaming:** tokens are in JSON `usage`; total USD cost is in the `x-litellm-response-cost` header rather than the message body.
- **Streaming:** `include_cost_in_streaming_usage` enables final `usage.cost`, including inside Responses' `response.completed` event. Chat clients must request `stream_options.include_usage: true`. Initial streaming cost headers may be placeholders; read the final usage event.
- **Pricing:** GPT uses LiteLLM's [cost map](https://docs.litellm.ai/docs/proxy/model_cost_map). Qwen uses nominal input/output/cache-read rates of `5.0e-324` USD per token to enable native cost reporting; edit these rates for internal chargeback ([custom pricing](https://docs.litellm.ai/docs/proxy/custom_pricing)). These rates do not measure GPU operating costs.
- **Breakdown:** total is uncached input + cached input + output. Reasoning cost is already part of output and must not be added again. Use upstream token counts and final streaming usage; interrupted streams may lack a complete receipt. Keep `always_include_stream_usage` unset and do not place `stream_options` in model defaults.

**LiteLLM 1.110.1 limitation:** calculated zeros may be omitted from the non-streaming total-cost header and final streaming `usage.cost`. Qwen's nominal positive rates allow both fields to be reported on Chat and Responses APIs without custom callbacks. UI rounding and database persistence at this precision have not been verified. Treat a missing cost as unavailable, not as zero. See the pinned [header implementation](https://github.com/BerriAI/litellm/blob/v1.110.1/litellm/proxy/common_request_processing.py) and [stream builder](https://github.com/BerriAI/litellm/blob/v1.110.1/litellm/main.py).

Postgres stores per-request tokens, USD spend, prompts, and responses in its named volume. Inspect request details in the local UI or query today's logs (UTC dates are required; `model_id` is optional):

```sh
day="$(date -u +%F)"
curl -fsS "http://127.0.0.1:14000/spend/logs/v2?start_date=$day&end_date=$day%2023:59:59&exclude_internal_health_checks=true&model_id=qwen-secondary&page=1&page_size=10" \
  -H "Authorization: Bearer $LITELLM_MASTER_KEY"
docker compose logs -f litellm
```

`LITELLM_LOG=INFO` controls operational JSON logs; `DEBUG` adds troubleshooting detail. Prompt/response persistence is controlled separately by `turn_off_message_logging: false` and `store_prompts_in_spend_logs: true`. Spend writes are asynchronous. `docker compose down` preserves history; `down -v` deletes it. Keep the salt and database together. Postgres 18 data is mounted under `/var/lib/postgresql` ([image documentation](https://hub.docker.com/_/postgres)). See [spend tracking](https://docs.litellm.ai/docs/proxy/cost_tracking) and [logging settings](https://docs.litellm.ai/docs/proxy/config_settings).

`drop_params: false` rejects unsupported parameters; `true` silently removes them ([parameter handling](https://docs.litellm.ai/docs/completion/drop_params)). Router retries and automatic cross-provider fallback are disabled.

## Security scan

After registering the keys, run:

```sh
./scripts/basic_security_scan.sh
# Optional environment file, model, and key alias:
./scripts/basic_security_scan.sh .env azure/gpt-6-luna full-access
```

Requires `curl`, `jq`, `openssl`, `timeout`, and `python3`; loads `.env` automatically and defaults to Qwen with the `qwen-only` key. The cache affinity test accepts `[env-file] [key-alias]` with the same default alias. It checks HTTPS/TLS, authentication, blocked routes/methods, model discovery/metadata, saved health results, and two small Chat Completions requests with token usage and streaming cost. Provider charges may apply. Setting Qwen's rates to zero can cause the streaming-cost assertion to fail because of the LiteLLM limitation above. The scan does not verify database persistence, the host firewall, or successful Responses inference.
