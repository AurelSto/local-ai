```mermaid
flowchart LR
    Phone[Device on tailnet] -->|Tailscale| UI["AnythingLLM :3001 (Docker, bound to Tailscale IP)"]
    UI -->|host.docker.internal:11434| OLL[Ollama, native systemd]
    OLL --> M1[qwen2.5:3b / 7b]
    OLL --> M2[qwen2.5vl:3b]
    OLL --> M3[nomic-embed-text]
    UI --> VOL[(anythingllm_storage volume)]
```

## Network path

1. A tailnet device opens `http://<tailscale-ip>:3001`.
2. AnythingLLM runs on the `local-ai_default` bridge network and calls Ollama through the `host-gateway` alias, which resolves to the Docker bridge address of the host.
3. UFW explicitly allows the AnythingLLM subnet to reach port `11434`. Docker-originated traffic is not covered by the `tailscale0` allow rule. The reference firewall also has a general allowance for `tailscale0`; the Docker subnet rule is not the sole permitted access path.
4. Host-local development clients use `http://127.0.0.1:11434` through the same native Ollama service.

## Exposure

| Component | Binding | Configured access control |
| --- | --- | --- |
| AnythingLLM | `<tailscale-ip>:3001` | Tailnet-address binding |
| Ollama | `*:11434` (`OLLAMA_HOST=0.0.0.0`) | UFW: general Tailnet allowance and explicit AnythingLLM subnet allowance |

The shared deployment requires Ollama to support both container and host-local clients. Its current listener is not restricted to loopback, so host firewall rules are an important access control.

Binding Ollama exclusively to a Docker bridge address would disrupt the existing loopback-based development clients. Any future listener restriction must preserve both supported client paths.

These settings describe intended exposure. They do not independently establish external reachability restrictions, effective Tailnet ACLs or grants, or complete Docker network isolation.

## State

- Ollama models: `/usr/share/ollama/.ollama/models` in the native systemd reference deployment, owned by the dedicated `ollama` service account (not committed). Other installations or an explicit `OLLAMA_MODELS` override may use a different location.
- AnythingLLM data: external Docker volume `anythingllm_storage` (back it up before upgrades).
- Configuration: `.env` (git-ignored); `.env.example` documents the variables.

## Operational notes

- The reference `compose.yaml` pins AnythingLLM by image digest. The inspected running container was created using `mintplexlabs/anythingllm:latest`. Reconcile the deployment with the pinned declaration during a controlled future maintenance activity.
- Pin the network subnet in `compose.yaml` so the UFW rule cannot drift if the network is recreated.

## Privacy and security boundaries

The reference inference, embedding and vector storage paths are local. Local execution does not establish the absence of external communication by all components. Review external integrations, telemetry, outbound traffic and update mechanisms separately.

## Related documentation

- [Shared AI setup and benchmarks](README.md)
- [Homelab infrastructure](https://github.com/AurelSto/homelab)
- [AI development environment](https://github.com/AurelSto/local-ai-dev)
- [Shared security policy](https://github.com/AurelSto/homelab/blob/main/SECURITY.md)
- [Shared security validation](https://github.com/AurelSto/homelab/blob/main/docs/security/security-validation.md)
