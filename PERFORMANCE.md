# Performance

## Qwen4 35B-A3B

llama.cpp serving benchmark measured on 2026-12-08.

- GPU: NVIDIA RTX PRO 6000 Blackwell Max-Q, 96GB, at its 300 W power limit during the runs
- llama.cpp: build 13043 (`6606b17dd`), `unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_XL`
- Server configuration: the [Qwen4 command](README.md#qwen4-35b-a3b) with MTP 2 and `--kv-unified`

### Server slots

- Client: [AIPerf 0.14.0](https://github.com/ai-dynamo/aiperf), streaming `/v1/chat/completions`, [command](README.md#qwen4-llamacpp-slots)
- Server: `--ctx-size 262144 --kv-unified --metrics`, with `--parallel` set to the AIPerf concurrency
- Requests: server sampling defaults (temperature 1.0), thinking disabled, `ignore_eos`, prompt caching disabled
- Passes: slot counts in ascending, then descending order; four passes for 1K input and two for 8K input

1,047 input tokens (1,024 plus the chat template), 256 output tokens, 12 requests per slot:

| Slots | Output tok/s, mean (range) | Median tok/s per user | Median TTFT | Median request latency |
| ---: | ---: | ---: | ---: | ---: |
| 4 | 252 (239-268) | 76.7 | 547 ms | 4.0 s |
| 6 | 271 (258-292) | 51.1 | 680 ms | 5.8 s |
| 8 | 275 (257-292) | 39.0 | 703 ms | 7.4 s |
| 10 | 278 (267-296) | 30.5 | 701 ms | 9.3 s |
| 12 | 296 (278-327) | 26.5 | 760 ms | 10.5 s |

8,215 input tokens, 512 output tokens, 4 requests per slot:

| Slots | Output tok/s, mean (range) | Median tok/s per user | Median TTFT | Median request latency |
| ---: | ---: | ---: | ---: | ---: |
| 4 | 158 (154-162) | 53.1 | 2.5 s | 12.6 s |
| 6 | 137 (125-149) | 29.8 | 3.3 s | 21.9 s |
| 8 | 157 (148-166) | 25.2 | 4.0 s | 25.9 s |
| 10 | 158 (158-158) | 19.1 | 4.0 s | 32.1 s |
| 12 | 151 (143-160) | 15.7 | 5.2 s | 39.9 s |

With 1K inputs, throughput rose from 4 to 6 slots; 6, 8, and 10 slots were within pass-to-pass variation, and 12 slots averaged 8% more than 8. With 8K inputs, prefill dominated and more than 4 slots did not raise throughput. Additional slots divide about the same throughput among more requests, so per-user speed falls and latency rises. All requests succeeded, and MTP acceptance was 50%-56%.

### Context size

These runs used the default four slots. VRAM after startup:

| `--ctx-size` | VRAM |
| ---: | ---: |
| 32,768 | 26.0 GiB |
| 135,168 | 29.5 GiB |
| 262,144 | 33.8 GiB |
| 1,048,576 | 60.6 GiB |

llama.cpp allocates the context at startup, at about 36 KiB per token. Only 10 of the 40 layers use attention KV cache; the others keep a fixed-size recurrent state. With `--parallel 8`, `--ctx-size 262144` used 35.6 GiB.

Single requests to the 1,048,576-token server had streaming, thinking, and prompt caching disabled, temperature 0, and 256 output tokens. Prompts were Python standard library source with a passphrase at half depth; the model returned the passphrase at every length.

| Prompt tokens | Prefill time | Prefill tok/s | Decode tok/s |
| ---: | ---: | ---: | ---: |
| 1,013 | 0.8 s | 1,238 | 254 |
| 32,759 | 6.1 s | 5,352 | 244 |
| 131,063 | 24.1 s | 5,439 | 194 |
| 262,133 | 55.2 s | 4,745 | 167 |
| 524,279 | 134.0 s | 3,911 | 133 |
| 1,046,262 | 340.0 s | 3,077 | 85 |

`--ctx-size` itself did not affect speed. A 131,063-token prompt ran four times on each of the 135,168-, 262,144-, and 1,048,576-token servers. Median prefill was 26.3, 26.1, and 25.9 s, and median decode was 192, 176, and 177 tok/s; individual runs ranged from 21.8 to 29.0 s and from 164 to 219 tok/s.

With `--kv-unified`, all slots share `--ctx-size`. Three concurrent 14,000-token requests on a 32,768-token server produced two successful responses and one HTTP 500 error, `speculative batch index 4 is not inside the current sub-batch [0, 4)`, after llama.cpp logged `failed to find free space in the KV cache`.

## Qwen3.8-27B

Serving benchmark measured on 2026-08-25.

- GPU: NVIDIA RTX PRO 6000 Blackwell Max-Q, 96GB
- vLLM: 0.27.1, `unsloth/Qwen3.8-27B-NVFP4`
- llama.cpp: build 10615 (`f280b2698`), `unsloth/Qwen3.8-27B-GGUF:UD-Q4_K_XL`
- Server configuration: MTP 2; vLLM GPU memory utilization 0.55; llama.cpp eight 2,048-token slots
- Workload: 1,024-token input, 128 requested output tokens, two warmups, seed 42

Observed GPU memory usage was about 54GB for vLLM and 23GB for llama.cpp. These are not directly comparable because vLLM reserved a 20GB KV cache.

### NVIDIA Dynamo AIPerf

- Client: [AIPerf 0.11.0](https://github.com/ai-dynamo/aiperf), official `nvcr.io/nvidia/ai-dynamo/aiperf:0.11.0` container
- API: streaming `/v1/chat/completions`, medium reasoning effort
- Output: fixed at 128 tokens with `min_tokens` and `ignore_eos`

| Backend | Concurrency | Requests | Output tok/s | Mean TTFT | Mean ITL |
| --- | ---: | ---: | ---: | ---: | ---: |
| vLLM NVFP4 | 1 | 8 | 100.1 | 144.2 ms | 8.9 ms |
| llama.cpp Q4 | 1 | 8 | 62.8 | 619.4 ms | 11.2 ms |
| vLLM NVFP4 | 8 | 32 | 465.5 | 473.3 ms | 13.4 ms |
| llama.cpp Q4 | 8 | 32 | 142.9 | 1,604.1 ms | 43.1 ms |

Each row is one measured pass. vLLM was 1.59x faster at concurrency 1 and 3.26x faster at concurrency 8. All requests succeeded. MTP was active on both backends; native server metrics reported about 76% acceptance for vLLM and 74% for llama.cpp.

AIPerf counted 4,095 of 4,096 requested output tokens for the vLLM concurrency 8 run; the other runs matched the requested output length exactly.

### vLLM bench serve

- Client: [`vllm bench serve`](https://docs.vllm.ai/en/latest/cli/bench/serve/) from vLLM 0.27.1
- API: streaming `/v1/completions`
- Output: 128 requested tokens with `ignore_eos`

| Backend | Concurrency | Requests | Output tok/s | Mean TTFT | Mean TPOT |
| --- | ---: | ---: | ---: | ---: | ---: |
| vLLM NVFP4 | 1 | 8 | 79.2 | 132.7 ms | 11.7 ms |
| llama.cpp Q4 | 1 | 8 | 53.7 | 515.9 ms | 14.7 ms |
| vLLM NVFP4 | 8 | 32 | 278.0 | 508.6 ms | 23.2 ms |
| llama.cpp Q4 | 8 | 32 | 114.0 | 993.5 ms | 56.4 ms |

Each row is one measured pass. vLLM was 1.48x faster at concurrency 1 and 2.44x faster at concurrency 8. All requests succeeded. MTP acceptance was 42%-49% for vLLM and about 43% for llama.cpp.

llama.cpp generated 1,002 of 1,024 requested tokens at concurrency 1 and 4,062 of 4,096 at concurrency 8 despite `ignore_eos` being requested; throughput uses the actual output token counts. An unrelated idle process retained 33GB of GPU memory during these runs.

The two client result sets should not be compared directly because they use different endpoints and output behavior.
