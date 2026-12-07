# Basic Secure API

Run `llama.cpp` or vLLM with secure public access. Choose one of the following deployment methods:

## Options

### Cloudflare Tunnel (Recommended)

Secure HTTPS access without opening any ports. See [cloudflare/](cloudflare/).

```sh
cd cloudflare
./scripts/gen_env.sh .env
docker compose pull llama-cpp
docker compose up -d
```

For Qwen3.8 NVFP4 with vLLM and MTP 2, use `docker compose -f compose.vllm.yaml up -d` instead.

### Certbot/NGINX (Legacy)

Direct deployment with Let's Encrypt certificates. See [certbot/](certbot/).

```sh
cd certbot
mkdir -p ../../../.cache state/letsencrypt state/www
./scripts/gen_env.sh
docker compose pull llama-cpp
docker compose up -d
docker compose restart nginx  # After first certificate
```

## Common Requirements

- For llama.cpp, use `LLAMA_CPP_IMAGE=ghcr.io/ggml-org/llama.cpp:server-cuda` on x86 CUDA hosts or `LLAMA_CPP_IMAGE=ghcr.io/ggml-org/llama.cpp:server-cuda13` on DGX Spark. Use v1.1.1 or newer.
- The vLLM NVFP4 option requires an NVIDIA Blackwell GPU.

The llama.cpp examples run [Qwen4 35B-A3B](../../README.md#qwen4-35b-a3b) with MTP draft depth 2 and eight slots that share a 262,144-token context. The Cloudflare vLLM option runs [Qwen3.8 27B NVFP4](../../README.md#nvfp4-vllm) with MTP 2.

## Local-Only Deployment

The local-only Compose file uses the cached model and publishes no ports. Run an internet-enabled llama.cpp setup above once to populate the cache.

```sh
cd <certbot|cloudflare>
docker compose -f compose.local.yaml up -d
```

## Test

```sh
source .env
# Cloudflare (no port)
curl https://$SERVER_NAME/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -H "Authorization: Bearer $LLM_API_KEY" \
  -d '{"messages": [{"role": "user", "content": "Hello"}]}'

# Certbot (port 37000)
curl https://$SERVER_NAME:37000/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -H "Authorization: Bearer $LLM_API_KEY" \
  -d '{"messages": [{"role": "user", "content": "Hello"}]}'
```

Local llama.cpp UI:

```sh
curl http://127.0.0.1:38000/
```
