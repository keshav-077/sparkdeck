<p align="center">
  <img src="docs/media/sparkdeck.gif" alt="SparkDeck · Kesav. Animated control-plane signal flowing through a GPU cluster." width="960">
</p>

# SparkDeck

A self-hosted control plane for NVIDIA GPU clusters. Onboard nodes, watch GPU and network metrics, deploy models behind one OpenAI-compatible endpoint, and manage fine-tuning and evaluation from a single dashboard.

<p align="center">
  <img src="https://img.shields.io/badge/runtime-Node.js%2022.12%2B-1a6647" alt="Node.js 22.12 or newer">
  <img src="https://img.shields.io/badge/stack-TypeScript-2663aa" alt="TypeScript">
  <img src="https://img.shields.io/badge/database-SQLite-334b63" alt="SQLite">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-465965" alt="MIT license"></a>
</p>

[Quick start](#quick-start) · [System design](#system-design) · [Feature tour](#feature-tour) · [API reference](#api-reference) · [Self-hosting](docs/SELF-HOSTING.md)

## Quick start

Use Node.js 22.12+ and npm for the manager. Python is optional for local utility scripts. The Windows commands below run from the repository root in PowerShell.

```powershell
npm.cmd ci
python -m venv .venv

if (-not (Test-Path .env)) {
    $db = (Join-Path (Get-Location) 'prisma\dev.db').Replace('\', '/')
    (Get-Content .env.example) -replace '^DATABASE_URL=.*$', ('DATABASE_URL="file:' + $db + '"') -replace '^MANAGER_HOST=.*$', 'MANAGER_HOST=127.0.0.1' | Set-Content -Encoding ascii .env
}

npm.cmd run db:generate
npm.cmd run db:push
```

<details>
<summary>SQLite setup with Docker Desktop if Prisma reports a schema engine error on Windows</summary>

Use Linux containers in Docker Desktop and run the following from the repository root after generating the Prisma client.

```powershell
$workspace = (Get-Location).Path
docker run --rm --mount "type=bind,source=$workspace,target=/workspace" `
    --workdir /workspace -e DATABASE_URL=file:/workspace/prisma/dev.db `
    node:22-bookworm-slim sh -c 'apt-get update -qq && apt-get install -y -qq openssl ca-certificates && node node_modules/prisma/build/index.js db push'
```

The container writes the SQLite database to `prisma/dev.db` for the local Windows server.

</details>

Start the API and dashboard in two PowerShell terminals at the repository root.

```powershell
npm.cmd run dev:server
```

```powershell
npm.cmd run dev --workspace=packages/dashboard -- --hostname 127.0.0.1
```

| Service | Default local URL |
| --- | --- |
| Dashboard | [localhost:3000](http://localhost:3000) |
| API health | [localhost:4000/api/health](http://localhost:4000/api/health) |
| Swagger UI | [localhost:4000/api/docs](http://localhost:4000/api/docs) |
| Published models | [localhost:4000/v1/models](http://localhost:4000/v1/models) |

If port 3000 is already in use, append `--port 3001` after the hostname and open [localhost:3001](http://localhost:3001). To use the Python environment directly, run `.\.venv\Scripts\python.exe`. The standalone inference probes use Python’s standard library. GPU workloads bring their dependencies through their node runtimes and container images.

The dashboard starts with an empty cluster. For live telemetry and GPU workloads, follow the [Self-Hosting Guide](docs/SELF-HOSTING.md) to run the Compose stack on your manager host, build agent bundles, and enroll Linux GPU nodes over SSH or with a single-use join token. Use a private network for the management API and set `MANAGER_ADVERTISE_HOST` to the address reachable from both nodes and browsers.

## System design

```mermaid
flowchart LR
    Dashboard["Dashboard · Next.js and React"]
    Client["OpenAI-compatible client"]
    subgraph Manager["Manager host"]
        API["Express management API and event hubs"]
        Gateway["Inference gateway · /v1"]
        DB[("SQLite · Prisma")]
    end
    subgraph Cluster["Linux GPU nodes"]
        Agent["Node agent · telemetry and jobs"]
        Runtime["Serving runtime · vLLM, SGLang, llama.cpp or Ollama"]
        Train["Training and evaluation jobs"]
        Storage[("Shared NFS · datasets and artifacts")]
    end
    Dashboard <-->|"REST, WebSocket and SSE"| API
    Client <-->|"Inference HTTP"| Gateway
    API --> DB
    Gateway --> DB
    API <-->|"/ws/agent"| Agent
    API -.->|"SSH provisioning"| Agent
    Agent -->|"Launch and monitor"| Runtime
    Agent -->|"Run or track"| Train
    Gateway <-->|"HTTP request and streamed response"| Runtime
    Train --- Storage
    Runtime --- Storage
```

| Component | Responsibility |
| --- | --- |
| **Dashboard** | Uses REST for reads and actions. WebSocket and server-sent events carry telemetry, logs, and lifecycle updates. |
| **Manager** | Stores node records, metrics, deployments, jobs, and configuration in SQLite. Checks node eligibility, capacity, and ports before dispatching deployment commands. |
| **Node agent** | Registers over WebSocket, reports GPU and system metrics, drives runtime and job operations, and sends lifecycle updates back to the manager. GPU nodes run inference and training. A dedicated eval node can execute benchmark jobs. |
| **Gateway** | Resolves a published model name to a pool of ready deployments. Picks the member with the fewest in-flight requests, rotates ties, and forwards the response stream. |
| **Storage** | SQLite holds management state. Hugging Face caches keep node-local weights. A shared NFS mount can supply recipes, datasets, and training outputs to the nodes that use them. |

### From recipe to inference

```mermaid
sequenceDiagram
    actor Operator
    participant UI as Dashboard
    participant API as Manager API
    participant Agent as Head-node agent
    participant Runtime as Model runtime
    participant Gate as Inference gateway
    Operator->>UI: Select recipe and target nodes
    UI->>API: POST /api/deployments
    API->>API: Check eligibility, memory, and ports
    API->>Agent: Dispatch deployment over WebSocket
    Agent->>Runtime: Prepare image and weights, apply mods, and start
    Runtime-->>Agent: Logs and readiness
    Agent-->>API: Deployment status
    API-->>UI: Live updates over WebSocket or SSE
    Operator->>Gate: Request a published model via /v1
    Gate->>Runtime: Forward to a ready pool member
    Runtime-->>Gate: Response stream
    Gate-->>Operator: Relay response
```

A multi-node recipe can start Ray or a multi-process runtime across the selected hosts. The runtime must answer its readiness probe before a deployment is marked running. Benchmark jobs can be reconciled after a manager restart, and the manager prunes old metric snapshots based on `METRIC_RETENTION_DAYS`. [Gateway design](docs/adr/0001-inference-gateway.md) · [Image lifecycle](docs/adr/0003-image-lifecycle.md) · [Node memory attribution](docs/adr/0004-node-memory-attribution.md)

## Feature tour

| Workflow | What you can do |
| --- | --- |
| **Monitor and manage nodes** | Track GPU utilization, memory, temperature, and network or RDMA counters at five-second intervals. Reboot, shut down, sleep, or wake supported hosts. |
| **Deploy and serve models** | Launch single- or multi-node inference with sparkrun registry recipes, the versioned `@dgxrun` catalog, or Ollama. Stream launch logs and expose ready deployments under a published model name. |
| **Version recipes and runtime changes** | Pin images and launch settings in [recipes/dgxrun](recipes/dgxrun). Opt into [mods](mods/README.md) that run before the container starts serving. |
| **Manage model weights and datasets** | Inspect and reclaim node-local Hugging Face cache space. Register or upload datasets and preview examples before training. |
| **Fine-tune and deploy** | Run supported LoRA or full training recipes, inspect live train and eval loss, resume from checkpoints, and merge or deploy supported artifacts. |
| **Benchmark and evaluate** | Compare throughput and latency, tool calling, and lm-eval accuracy. Run benchmarks on a dedicated evaluation node. |
| **Onboard and update agents** | Provision over SSH or enroll with a single-use token. Distribute arm64 and amd64 bundles and push agent updates over HTTP. |

<details>
<summary>Upstream screenshots from an enrolled GPU cluster</summary>

![Cluster overview showing live GPU and network metrics](docs/screenshots/overview.png)

| Model deployments | Fine-tuning | Benchmarks |
| --- | --- | --- |
| ![Deployment table](docs/screenshots/deployments.png) | ![Training and evaluation loss curves](docs/screenshots/finetune-loss-curve.png) | ![Benchmark throughput and latency](docs/screenshots/benchmark-detail.png) |

</details>

## API reference

| Interface | Routes |
| --- | --- |
| **Inference** | `GET /v1/models`, `POST /v1/chat/completions`, `POST /v1/embeddings` |
| **Nodes and onboarding** | `/api/nodes`, `/api/cluster`, `/api/tokens`, `/api/agent` |
| **Deployments and catalogs** | `/api/deployments`, `/api/recipes`, `/api/registries`, `/api/models`, `/api/ollama-catalog`, `/api/gateway` |
| **Training and evaluation** | `/api/finetune`, `/api/training-recipes`, `/api/datasets`, `/api/benchmarks` |
| **Settings and weights** | `/api/settings`, `/api/hf-cache` |
| **Live updates** | `/ws/dashboard` and `/ws/agent` over WebSocket, `GET /api/events` over SSE |
| **Diagnostics and docs** | `GET /api/health`, `GET /api/openapi.json`, `/api/docs` |

For an OpenAI-compatible client, set the base URL to `http://localhost:4000/v1` for local development and use the deployment’s published model name.

## Repository guide

| Path | Contents |
| --- | --- |
| [packages/dashboard](packages/dashboard) | Next.js 15, React 19, Tailwind CSS and Recharts |
| [packages/server](packages/server) | Express 5, WebSocket hubs, routing, benchmark orchestration and SSH provisioning |
| [packages/agent](packages/agent) | Node telemetry, runtime adapters, job supervision and self-update |
| [prisma](prisma) | Data model and migrations |
| [recipes](recipes) and [mods](mods) | Inference recipes and runtime modifications |
| [scripts](scripts) | Agent builds, node setup and research utilities |
| [docs](docs) and [CONTEXT.md](CONTEXT.md) | Deployment guides, benchmark notes, design records and domain vocabulary |

Open work includes explicit weight staging, a model registry browser, authentication, and multi-cluster support. [Roadmap](docs/ROADMAP.md) · [Weight staging design](docs/adr/0002-staging-weights.md)

## License

This edition is maintained by **Kesav**. SparkDeck is distributed under the [MIT license](LICENSE), which records the upstream copyright.

