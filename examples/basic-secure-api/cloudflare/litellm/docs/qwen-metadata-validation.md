# Qwen metadata validation

Checked on 2026-12-08 on one RTX PRO 6000 Blackwell Max-Q with test credentials.

- Upstreams: two servers running the [llama.cpp stack](../../compose.yaml) command (`--ctx-size 262144 --parallel 8 --kv-unified`, MTP 2) with llama.cpp build 13043 (`6606b17dd`), each behind the stack's [NGINX configuration](../../nginx.conf) with its own key
- Gateway: LiteLLM 1.110.1 with this directory's [litellm-config.yaml](../litellm-config.yaml) and Postgres 18, on a local Docker network instead of Cloudflare

## Feature probes

Each check ran directly against one server through NGINX and again through LiteLLM with `unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_XL`.

| Check | Result |
| --- | --- |
| Reasoning: deployment default, `low`, `high`, `xhigh` | Passed; `reasoning_content` returned |
| Reasoning: `enable_thinking: false` | Passed; no reasoning text |
| Reasoning: `reasoning_effort: off` alone, or `medium` | HTTP 500 from the chat template |
| Parallel tool calls with `tool_choice: auto` | Passed; Paris and Tokyo in one response |
| Tool results returned with matching `tool_call_id` | Passed |
| `tool_choice: required` or a named function | No tool call; plain text returned |
| Image input as a base64 PNG | Passed |
| `response_format` with a strict JSON schema | Passed |
| Chat Completions streaming with `include_usage` | Passed |
| Prompt cache on a repeated 5,024-token prompt | 5,020 cached tokens reported by one server |
| Responses API, streaming and non-streaming | Passed |

llama.cpp passes `enable_thinking: true` to the template by default, so `reasoning_effort: off` needs `enable_thinking: false`; the advertised None option sends only `enable_thinking: false`. The [template](https://huggingface.co/Qwen/Qwen4-35B-A3B/blob/main/tokenizer-compat/chat_template.jinja) accepts `low`, `high`, `xhigh`, and `off`. A client's `chat_template_kwargs` replaces the deployment default instead of merging with it, so `{"enable_thinking": false}` does not conflict with the default `reasoning_effort: high`.

With thinking disabled, the model answered one tool-result round trip by repeating the tool results' JSON. With thinking enabled, it summarized the results.

Through LiteLLM with two servers, a repeated prompt without a session ID can reach the other server, where nothing is cached; one probe reported 0 cached tokens this way. When both requests reached the same server, 7,143 of 7,147 prompt tokens were cached.

`max_tokens` of 262,145 returned HTTP 200 instead of a context error; llama.cpp stops generation at the end of the context. Its `/v1/models` reports the model's 1,048,576-token training context rather than the server context, so the shared `&qwen_info` metadata sets the 262,144-token limits explicitly for both deployments.

## Gateway checks

- `/v1/models` listed Qwen4 and the Azure models only. `/v1/model/info` returned both deployments with 262,144-token limits, `max_parallel_requests: 8`, `supports_tool_choice: false`, and reasoning options none, low, high, and xhigh.
- Responses carried `x-litellm-model-id` and a nominal `x-litellm-response-cost`; streaming usage included `cost` and cached tokens.
- Background health checks reported `qwen-primary` and `qwen-secondary` healthy.
- [tests/qwen_failover_test.py](../tests/qwen_failover_test.py) passed against mock upstreams, including the metadata checks with both upstreams offline.

These are short functional probes, not a full-context or load test. See [load-balancing validation](./qwen-load-balancing-validation.md) for routing and cache reuse, and [PERFORMANCE.md](../../../../../PERFORMANCE.md#qwen4-35b-a3b) for throughput and context measurements.
