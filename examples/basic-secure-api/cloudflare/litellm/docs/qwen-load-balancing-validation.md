# Qwen load-balancing validation

Validated on 2026-12-08 with LiteLLM 1.110.1 and the current [litellm-config.yaml](../litellm-config.yaml), where both deployments serve Qwen4 from llama.cpp. [tests/qwen_failover_test.py](../tests/qwen_failover_test.py) replaced both upstreams and Azure with local mock servers and passed:

- Both deployments were reported healthy by ID and advertised the same metadata without upstream model discovery.
- Least-busy routed a new session away from a busy primary.
- 16 sessions x 6 requests each stayed on one deployment.
- The stopped secondary was excluded 29 seconds after shutdown; the next 50 requests went to the primary.
- A session pinned to the secondary fell back to the primary while the secondary was offline. The secondary was restored 30 seconds after restart, and the session returned to it.
- Probes used each server's own key, and Azure received no background requests.

The detailed results below are from 2026-10-23 with LiteLLM `1.106.2` and the same routing settings. Docker was not available, so LiteLLM ran directly from PyPI. Local mock servers replaced both upstreams and Azure; no real model server, Azure, NGINX, or Cloudflare was contacted.

## Results

| Check | Result |
| --- | --- |
| Config | Both deployments resolve to identical `litellm_params` and `model_info` apart from `api_base`, `api_key`, and `id`. Azure entries, `litellm_settings`, and `num_retries: 0` match the previous commit. |
| Startup | Logged `background_health_check_config enabled=True interval_seconds=30 health_check_routing=True` with only the Qwen model group. |
| Split | 400 requests: 207 primary / 193 secondary. Test runs: 102/98 and 105/95. |
| Probe scope | Probes reached only the Qwen servers, every 30 seconds, each with its own key. Azure received no background requests; a manual Azure request still succeeded. |
| Probe content | `max_tokens: 16` with the deployment's `chat_template_kwargs`. |
| Offline | The next probe marked the secondary unhealthy (27 seconds after shutdown in the test); afterward, all requests went to the primary. Before that probe, requests routed to it returned HTTP 500, as expected with `num_retries: 0`: 6 of about 40 at one request per second. At about 10 requests per second, failures triggered LiteLLM's 5-second cooldown within about 1 second. |
| Hung server | A server that accepted connections but never replied was marked unhealthy after 14 seconds (`health_check_timeout: 15`). |
| Recovery | Restored after the next passing probe (21–29 seconds) with no failed requests. |
| Offline or unset at startup | Secondary marked unhealthy by the first probe; all traffic went to the primary. |
| Session affinity | 16 sessions x 6 requests with `x-session-id` each stayed on one deployment (5 primary, 11 secondary). A session pinned to the secondary fell back to the primary while the secondary was offline and returned after recovery. `x-litellm-session-id`, `x-session-id`, `x-claude-code-session-id`, and `metadata.session_id` pinned 8 of 8 sessions; `litellm_session_id` in the body and no session ID pinned none. |
| Mutation | With `enable_health_check_routing: false`, the test failed: 24 of 50 requests returned HTTP 500 after the secondary stopped. Without `session_affinity`, it failed when one session was served by both deployments. |

## Admin UI data

A second run used a temporary Postgres database with `STORE_MODEL_IN_DB=True` and the API endpoints used by the Admin UI. The UI was not opened in a browser.

- `/health/latest` (Health Checks) listed `qwen-primary` and `qwen-secondary` separately with no Azure entries. Each status changed to `unhealthy` after an outage and back to `healthy` after recovery.
- `/spend/logs/v2?model_id=…` (Logs) separated successful and failed requests by deployment ID; failed requests to the stopped server were logged as `qwen-secondary`.
- Each probe adds a spend-log row under `litellm-internal-health-check` with an empty model ID; `exclude_internal_health_checks=true` (UI: **Hide Health Checks**) removes them.
- `/v1/model/info` with a virtual key returned both deployments without API keys. As before, it includes each deployment's `api_base`.
- `/spend/logs/v2` requires `start_date` and `end_date` in 1.106.2.

## Prompt-cache reuse

Measured on 2026-12-08 with two llama.cpp servers through a local LiteLLM, not through Cloudflare, using a local copy of [tests/qwen_cache_affinity_test.py](../tests/qwen_cache_affinity_test.py) with thinking disabled. The conversations grew from 4.6k to 9.7k prompt tokens over 6 turns.

- 6 sessions x 4 requests each stayed on one deployment: 3 sessions on each server.
- The conversation with `x-session-id` stayed on `qwen-primary`. Each later turn reused the whole previous prompt, 87% of prompt tokens on turns 2-6.
- The same conversation without a session ID alternated between deployments. Turn 2 reused 13 tokens on the other server, and turns 2-6 reused 64%.

Run the test against the public proxy after deploying.
