# local-ai

Self-hosted local language model inference, vision processing and
Retrieval-Augmented Generation (RAG).

The reference server uses an Intel Core i5-9500 (6 cores / 6 threads),
32 GB DDR4 RAM and Ubuntu Linux. Ollama inference runs on the CPU
using AVX2, without a dedicated GPU.

## Architecture

See [ARCHITECTURE.md](ARCHITECTURE.md) for network paths, storage,
security boundaries and deployment limitations.

| Component | Deployment | Purpose |
| --- | --- | --- |
| Ollama | Native systemd service | Local inference API on TCP 11434 |
| `qwen2.5:3b` | Ollama | Lower-latency language tasks |
| `qwen2.5:7b` | Ollama | More complex language tasks |
| `qwen2.5vl:3b` | Ollama | Vision and multimodal tasks |
| `nomic-embed-text` | Ollama | Available local embedding model |
| AnythingLLM | Docker | Chat, document ingestion and RAG |

AnythingLLM uses Ollama for language inference, its native embedding
engine and local LanceDB vector storage. The installed Ollama embedding
model is not necessarily the active AnythingLLM embedding provider.

Development-specific models, IDE configuration and benchmarks are
maintained in [local-ai-dev](https://github.com/AurelSto/local-ai-dev).

## Ollama configuration

Reference configuration as of December 2026:

| Setting | Value |
| --- | --- |
| Ollama version | 0.40.14 |
| `OLLAMA_HOST` | `0.0.0.0` |
| `OLLAMA_CONTEXT_LENGTH` | `4096` |
| `OLLAMA_MAX_LOADED_MODELS` | `2` |
| `OLLAMA_NUM_PARALLEL` | `1` |
| `OLLAMA_KEEP_ALIVE` | `30m` |
| `OLLAMA_NO_CLOUD` | `true` |

Models load on demand and may remain resident according to the
keep-alive configuration and available resources. Individual model
or request settings can override applicable defaults.

The two-model limit supports the shared coding and autocomplete setup.
It does not guarantee simultaneous residency of arbitrary model
combinations.

Inspect the service and runtime state:

```bash
systemctl is-active ollama
ollama --version
ollama list
ollama ps
```

## AnythingLLM configuration

| Setting | Value |
| --- | --- |
| Inference provider | Ollama |
| Ollama endpoint | `http://host.docker.internal:11434` |
| Preferred model | `qwen2.5:7b` |
| Model token limit | 4096 |
| Embedding engine | Native |
| Vector database | LanceDB |
| Persistent volume | `anythingllm_storage` |

The December 2026 configuration assessment confirmed these deployment
settings and container health. Workspace-specific overrides, end-to-end
RAG functionality and concurrent inference performance were not
independently validated during that assessment.

## Historical performance benchmarks

These measurements were recorded on the previous 16 GB RAM
configuration, not the current 32 GB configuration.

| Model | Prompt evaluation | Generation | Generated tokens |
| --- | ---: | ---: | ---: |
| Qwen 2.5 7B (Q4_K_M) | 5.07 t/s | 5.04 t/s | 338 |
| Qwen 2.5 3B | 71.80 t/s | 11.83 t/s | 204 |

Reported durations were approximately 67 seconds and 26.5 seconds,
respectively.

| System state | Used RAM | Available RAM | Approximate delta |
| --- | ---: | ---: | ---: |
| Idle | 6.4 GiB | 8.1 GiB | Baseline |
| 3B resident | 8.2 GiB | 6.4 GiB | 1.8 GiB |
| 7B resident | 10.0 GiB | 4.2 GiB | 3.6 GiB |

The smaller model achieved higher generation throughput and a lower
observed memory footprint. Different workloads and model configurations
limit direct comparisons.

### Hardware upgrade

The December 2026 upgrade increased installed RAM from 16 GB to
32 GB, with approximately 30.25 GiB usable system memory.

Additional RAM provides greater memory headroom but does not by itself
establish increased generation throughput.

Post-upgrade coding, autocomplete and context-length measurements
belong to [local-ai-dev](https://github.com/AurelSto/local-ai-dev).
The general-purpose model benchmarks above have not been repeated
as a controlled 32 GB comparison.

A low-profile NVIDIA T1000 (4 GB or 8 GB) remains a potential future
upgrade, subject to hardware compatibility, VRAM capacity, runtime
support and measured benefit.

## Quick start

Prerequisites: native Ollama service, Docker with Compose, Tailscale
and the required local models.

For a new deployment, review the reference Compose configuration,
replace the port binding with your own Tailscale address
(`"<tailscale-ip>:3001:3001"`) and configure `.env` before startup.

```bash
ollama list
docker volume create anythingllm_storage
cp .env.example .env
```

Do not overwrite an existing `.env` during maintenance.

After reviewing the configuration:

```bash
docker compose up -d
docker compose ps
```

The reference Compose file pins AnythingLLM by image digest.
The inspected running container uses `mintplexlabs/anythingllm:latest`.
Reconciliation remains outstanding.

### Firewall requirement

Inspect the actual AnythingLLM network subnet:

```bash
docker network inspect local-ai_default
```

Allow that subnet to reach Ollama, replacing the placeholder with
the verified subnet:

```bash
sudo ufw allow from <anythingllm-subnet> to any port 11434 proto tcp comment 'AnythingLLM to Ollama'
```

This allowance does not establish complete network isolation.
Review the shared network security documentation before changing
listener bindings, firewall rules or Tailnet access policies.

## Data protection

AnythingLLM workspace data persists in `anythingllm_storage`.
The current backup policy intentionally excludes this volume and
reproducible Ollama model files. Reassess coverage before storing
important data or performing destructive maintenance.

## Testing and evidence

Reusable test cases and historical executions are maintained in
the [repository issues](https://github.com/AurelSto/local-ai/issues).

Historical execution results describe their original configurations
and limitations. They are not continuous guarantees of current
functionality, performance or security.

## Related documentation

- [Homelab infrastructure](https://github.com/AurelSto/homelab)
- [AI development environment](https://github.com/AurelSto/local-ai-dev)
- [Network security](https://github.com/AurelSto/homelab/blob/main/docs/security/network-security.md)
- [Backup and recovery](https://github.com/AurelSto/homelab/blob/main/docs/operations/backup-recovery.md)
- [Shared security policy](https://github.com/AurelSto/homelab/blob/main/SECURITY.md)
- [Security validation](https://github.com/AurelSto/homelab/blob/main/docs/security/security-validation.md)
