# local-llm-platform
Containerized CPU-only LLM platform with vLLM, llama.cpp, LiteLLM, Open WebUI and Kubernetes support.

Open WebUI → LiteLLM → llama.cpp or vLLM. Stable API model alias: local-llm.

## Docker Compose

Copy .env.example to .env and replace the master key with a random secret (prefix the output of openssl rand -hex 32 with sk-). Put a compatible instruct GGUF at models/model.gguf.

```sh
docker compose --profile llama up -d
```

For vLLM, set BACKEND_URL=http://vllm:8000/v1 in .env, then:

```sh
docker compose --profile llama down
docker compose --profile vllm up -d
```

Use a CPU image compatible with your architecture; override VLLM_CPU_IMAGE if necessary. Hugging Face downloads require internet on first run. Float32 4B weights require approximately 16 GB RAM before overhead. Use BF16 only on suitable hardware.

Web UI: http://localhost:3000 (create administrator account before sharing). API: http://localhost:4000/v1.

```sh
curl http://localhost:4000/v1/chat/completions -H 'Authorization: Bearer YOUR_KEY' -H 'Content-Type: application/json' -d '{"model":"local-llm","messages":[{"role":"user","content":"Hello"}],"max_tokens":64}'
```

## Kubernetes

Create namespace llm, secret llm-gateway with key master-key, and PVCs llm-models and llm-webui using your storage class. Populate model PVC with GGUF for llama.cpp. Adjust resources to fit the model and node.

```sh
helm upgrade --install local-llm ./helm -n llm --set backend=llama
kubectl -n llm port-forward svc/local-llm-webui 3000:8080
```

Switch with helm upgrade --install local-llm ./helm -n llm --set backend=vllm.

Services are internal only; add TLS, network policies and access controls before external exposure. Do not commit secrets or models.

## Validation

Starter configuration, not runtime tested. Pin tested image digests before production. See [vLLM CPU installation](https://docs.vllm.ai/en/latest/getting_started/installation/cpu/) and [llama.cpp](https://github.com/ggml-org/llama.cpp).
