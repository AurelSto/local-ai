# Architecture

```mermaid
flowchart LR
    Phone[Authorized Tailnet device] -->|Tailscale| UI["AnythingLLM :3001"]
    UI -->|host.docker.internal:11434| OLL[Ollama native systemd]
    IDE[Host-local development clients] -->|127.0.0.1:11434| OLL
    OLL --> M1[qwen2.5:3b / 7b]
    OLL --> M2[qwen2.5vl:3b]
    OLL --> M3[Development model aliases]
    UI --> VOL[(anythingllm_storage)]
```

## Network and access control

AnythingLLM runs on the `local-ai_default` Docker bridge and reaches
Ollama through the `host-gateway` alias. Development clients use loopback.

| Component | Binding | Access control |
| --- | --- | --- |
| AnythingLLM | `<tailscale-ip>:3001` | Tailnet-address binding and access policy |
| Ollama | `*:11434` | Host firewall and Tailnet access policy |

Ollama uses `OLLAMA_HOST=0.0.0.0` to support both client paths.
The API listener does not provide authentication by itself.

UFW permits the AnythingLLM subnet to reach TCP 11434 and retains a
general allowance for `tailscale0`. The restricted Tailnet policy
permits authorized access to AnythingLLM but does not grant direct
remote Ollama access.

Historical security assessments confirmed authorized connectivity and
observed timeouts for denied Tailnet and external public IPv4 Ollama
requests. These results do not establish universal isolation across
IPv6, alternative ingress paths or Docker networks.

Binding Ollama exclusively to a Docker bridge address would disrupt
loopback-based development clients.

See the [network security assessment](https://github.com/AurelSto/homelab/blob/main/docs/security/network-security.md)
for controls, evidence and accepted limitations.

## State and persistence

- Ollama models: `/usr/share/ollama/.ollama/models`, owned by the
  dedicated `ollama` service account in the reference deployment.
  Other installations may use `OLLAMA_MODELS` to override this path.
- AnythingLLM: external Docker volume `anythingllm_storage`, containing
  workspace data and the local LanceDB vector store.
- Configuration: git-ignored `.env`, documented by `.env.example`.

The current homelab backup policy intentionally excludes AnythingLLM
workspace data and reproducible Ollama model files. Persistent storage
does not replace backups. Reassess coverage before storing important
workspace data or performing destructive maintenance.

## Operational limitations

The reference Compose declaration pins AnythingLLM by image digest,
while the inspected running container uses
`mintplexlabs/anythingllm:latest`. Reconciliation remains outstanding.

The Docker subnet should be explicitly defined in a future controlled
configuration update to prevent firewall-rule drift.

Inference, native embeddings and vector storage are configured locally.
This does not establish that all components operate without external
communication. Downloads, updates, telemetry and integrations require
separate consideration.

## Related documentation

- [Deployment and benchmarks](README.md)
- [Homelab infrastructure](https://github.com/AurelSto/homelab)
- [AI development environment](https://github.com/AurelSto/local-ai-dev)
- [Shared security policy](https://github.com/AurelSto/homelab/blob/main/SECURITY.md)
- [Security validation](https://github.com/AurelSto/homelab/blob/main/docs/security/security-validation.md)
