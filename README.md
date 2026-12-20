# Production AI Agent System Architecture

> 80 interconnected concepts across **AI Agents, Deployment, Evals, and AI Security**.

**Core idea:** The Agent Loop does the work, Evals measure the work, Deployment ships the work, Security protects the work.

## Overall Architecture

![Overall Architecture](images/05-overall-architecture.webp)

Request flow: User -> Input Guardrails -> Orchestrator Agent (Planning, ReAct, Reflection, Memory, Context) -> Tool Calling via MCP / A2A workers / RAG with Access Control -> Sandboxed Least-privilege Tools -> Output Validation -> User. Every run is traced into Evals; fixes become new Prompt/Model versions shipped via CI/CD with Eval Gates, Canary Releases and Rollbacks. Security wraps every layer.


## AI Agents

![AI Agents](images/01-ai-agents.webp)

1. **Tool Calling** — model requests external functions/APIs; executed by app, result returned to model.
2. **Agent Loop** — observe-decide-act-observe cycle until goal complete.
3. **ReAct Pattern** — Reasoning + Acting interleaved with observations.
4. **Planning** — decompose goal into ordered subtasks, adapt on feedback.
5. **Reflection** — self-review of output/steps, revise errors.
6. **Short-term Memory** — current session working memory in context/state.
7. **Long-term Memory** — persistent preferences/facts in DB/vector store, retrieved when needed.
8. **MCP Servers** — expose tools/resources/prompts via Model Context Protocol.
9. **MCP Clients** — agent/app connects to MCP servers, discovers and calls tools.
10. **Agent Skills** — reusable instruction/tool packages for specific jobs.
11. **Multi-agent Handoffs** — transfer control+context to specialist agent.
12. **Orchestrator-Worker** — central agent decomposes, workers execute in parallel, orchestrator synthesizes.
13. **LangGraph** — graph-based stateful agent framework with loops, checkpoints, human approval.
14. **OpenAI Agents SDK** — primitives for agents, tools, handoffs, guardrails, tracing.
15. **State and Checkpoints** — saved snapshots to pause/resume/recover.
16. **Human in the Loop** — human approves/edits/rejects sensitive actions.
17. **Context Engineering** — design what enters context: instructions, memory, retrieval, tool results.
18. **Context Compaction** — summarize old history to fit window, cut cost.
19. **Stop Conditions** — goal met, max steps, budget, timeout, repeated failure.
20. **A2A Protocol** — Agent-to-Agent discovery and task exchange between independent agents.

## Deployment

![Deployment](images/02-deployment.webp)

1. **Docker** — package app+dependencies into portable container image.
2. **Docker Compose** — run multi-container stack locally from one config.
3. **Kubernetes Basics** — pods, deployments, services, ingress, replicas, self-healing.
4. **CI/CD Pipelines** — automated build, test, release on every change.
5. **GitHub Actions** — CI/CD workflows triggered by push/PR/merge.
6. **Eval Gates in CI** — block release if eval quality regresses.
7. **Environment Configs** — separate dev/staging/prod settings and secrets.
8. **Infrastructure as Code** — Terraform/Pulumi define infra in version control.
9. **Serverless Functions** — on-demand code, no server management, watch timeouts.
10. **GPU Instances** — cloud GPUs for inference/fine-tuning, monitor utilization/cost.
11. **Ollama for Local Models** — run open models locally for dev/privacy/offline.
12. **Autoscaling** — scale instances with traffic/queue/GPU demand.
13. **Load Balancing** — distribute requests across instances.
14. **Canary Releases** — ship to small % first, stop if metrics worsen.
15. **Feature Flags** — toggle features without redeploy, gradual rollout, kill switch.
16. **Prompt Versioning** — prompts as code, reviewed, linked to evals, rollback-able.
17. **Model Versioning** — track exact model version per request.
18. **Health Checks** — liveness/readiness incl. dependencies.
19. **Alerts and Dashboards** — latency, errors, tokens, cost, quality monitoring.
20. **Rollbacks** — fast return to last good code/prompt/model/config.

## Evals Concepts

![Evals Concepts](images/03-evals.webp)

1. **Golden Datasets** — curated inputs + expected outputs/criteria as benchmark.
2. **Error Analysis** — inspect and cluster failures by root cause.
3. **LLM as a Judge** — strong model grades outputs with rubric, calibrate vs humans.
4. **Pairwise Comparison** — pick better of two outputs, often more reliable than scores.
5. **Rubric Scoring** — defined dimensions/levels for consistent grading.
6. **Faithfulness** — answer supported by retrieved context, no invented facts.
7. **Answer Relevance** — response addresses the actual question.
8. **Context Precision** — fraction of retrieved context that is useful.
9. **Tool Call Accuracy** — right tool, right arguments, right order, no waste.
10. **Trajectory Evals** — judge full agent path, not only final answer.
11. **Regression Evals in CI** — auto-run evals per change to catch quality drops.
12. **A/B Testing Prompts** — compare prompt versions on quality/cost/latency.
13. **Human Labeling** — ground-truth labels for datasets and judge calibration.
14. **Synthetic Test Data** — generated edge/adversarial cases, review for realism.
15. **Tracing** — record prompts, retrieval, model/tool calls, latency, tokens, errors.
16. **Langfuse** — LLM observability: tracing, prompts, datasets, evals, cost.
17. **OpenTelemetry for LLMs** — vendor-neutral traces/metrics/logs standard.
18. **P95 Latency** — 95% of requests faster than this; hides less than average.
19. **Cost per Request** — tokens+tools+infra+retries per completed task.
20. **User Feedback Loops** — thumbs/corrections/retries feed datasets and fixes.

## AI Security

![AI Security](images/04-ai-security.webp)

1. **Prompt Injection** — user input overrides system instructions.
2. **Indirect Prompt Injection** — malicious instructions hidden in docs/web/email/RAG content.
3. **Jailbreaks** — bypass model safety policy via roleplay/encoding/multi-turn tricks.
4. **OWASP Top 10 for LLMs** — standard catalogue of LLM app risks.
5. **Input Guardrails** — screen input for injection, PII, abuse before model/tools.
6. **Output Validation** — schema/policy/secret checks before output or tool execution.
7. **PII Redaction** — detect/mask personal data before logs/third parties/storage.
8. **Data Leakage** — unintended exposure via answers, logs, retrieval, memory.
9. **Least-privilege Tools** — minimum tool permissions needed for the job.
10. **Tool Sandboxing** — isolated execution, restricted network/filesystem/resources.
11. **Secrets Management** — vault-stored keys/tokens, never in code/prompts/logs.
12. **API Key Rotation** — periodic + incident-driven key replacement.
13. **Authorization for Agents** — agent acts only within user's permissions.
14. **Human Approval for Actions** — confirm payments/deletes/emails/deploys.
15. **Content Moderation** — detect harmful content in inputs/outputs.
16. **Data Poisoning** — corrupted training/retrieval/memory data alters behavior.
17. **Access Control in RAG** — permission-filter retrieval before chunks enter prompt.
18. **MCP Server Trust** — verify identity, review tools, allowlist, monitor changes.
19. **Audit Logging** — who/what/tools/data/approvals/outcome for forensics+compliance.
20. **Red Teaming** — adversarial testing; findings become guardrails + eval cases.

## How Everything Interconnects

- Planning without Tool Calling is just thinking; Tool Calling without Memory repeats itself; Reflection without Stop Conditions loops forever.
- Eval Gates connect Deployment to Evals; Prompt/Model Versioning make Rollbacks possible; Canary Releases work because Health Checks and Dashboards detect problems early.
- Tracing feeds every eval metric; Error Analysis turns scores into fixes; User Feedback grows Golden Datasets from real failures.
- Indirect Prompt Injection is dangerous because of Tool Calling — hence Least-privilege Tools, Sandboxing, Authorization, and Human Approval. Red Teaming findings become Eval cases and stronger Guardrails.
- Feedback loops: production feedback -> datasets -> evals -> prompt/model fixes -> CI/CD eval gates -> canary deployment -> monitoring -> rollback if needed.

## Repository Structure

```
ai-agent-architecture/
├── README.md
└── images/
    ├── 01-ai-agents.webp
    ├── 02-deployment.webp
    ├── 03-evals.webp
    ├── 04-ai-security.webp
    └── 05-overall-architecture.webp
```


## Point-by-Point Interconnections

### AI Agents
- **Tool Calling** -> MCP Clients/Servers (connection), Tool Call Accuracy (measurement), Least-privilege Tools (security limit)
- **Agent Loop** -> Planning starts it, ReAct runs each cycle, Reflection checks it, Stop Conditions end it
- **ReAct** -> Reason decides, Act calls tools, Observe writes results to Short-term Memory
- **Planning** -> subtasks for Orchestrator-Worker, Agent Skills explain how, Stop Conditions define done
- **Reflection** -> internal self-eval; LLM as a Judge is the same idea externally in Evals
- **Short-term Memory** -> Context Engineering selects from it, Checkpoints save it, Compaction shrinks it
- **Long-term Memory** -> retrieved into context, needs Access Control, vulnerable to Data Poisoning
- **MCP Servers/Clients** -> expose/call tools; need MCP Server Trust, Sandboxing, Authorization
- **Agent Skills** -> versioned like prompts, tested on Golden Datasets
- **Handoffs / Orchestrator-Worker / A2A** -> transfer state between agents; Tracing records ownership; parallelism trades P95 Latency vs Cost
- **LangGraph / OpenAI Agents SDK** -> frameworks implementing loop, checkpoints, handoffs, guardrails, tracing
- **State and Checkpoints** -> enable Human in the Loop pause/resume and recovery
- **Context Engineering / Compaction** -> decide what model sees; compaction cuts cost/latency but risks losing facts
- **Stop Conditions** -> prevent infinite loops and cost burn; hitting limits should alert and create eval cases

### Deployment
- **Docker -> Docker Compose (local) -> Kubernetes (production)**, provisioned by Infrastructure as Code
- **CI/CD + GitHub Actions** -> run Eval Gates; secrets injected via Secrets Management
- **Eval Gates** check quality before release; **Canary Releases** check real traffic after release
- **Environment Configs + Feature Flags + Prompt/Model Versioning** -> decide what each environment runs; versioning enables Rollbacks and A/B tests
- **Load Balancing + Health Checks + Autoscaling** -> route only to healthy instances and scale with demand
- **Serverless / GPU Instances / Ollama** -> runtime choices trading cost, latency, privacy, and model strength
- **Alerts and Dashboards** -> visualize Tracing, P95 Latency, Cost; trigger Rollbacks when unhealthy

### Evals
- **Golden Datasets** built from Human Labeling, expanded by Synthetic Data, refreshed by User Feedback, enforced by Eval Gates
- **Tracing (Langfuse + OpenTelemetry)** -> backbone feeding Error Analysis, metrics, cost, and Audit Logging
- **Faithfulness / Answer Relevance / Context Precision** -> measure RAG quality; depend on Context Engineering and Access Control
- **Tool Call Accuracy + Trajectory Evals** -> grade the full Agent Loop path, not only final answer
- **LLM as a Judge + Rubric Scoring + Pairwise Comparison** -> scoring methods, calibrated by Human Labeling
- **Regression Evals in CI + A/B Testing Prompts** -> verify every Prompt/Model version before and during rollout
- **P95 Latency + Cost per Request** -> operational price of loop steps, model choice, and context size

### AI Security
- **Prompt Injection / Indirect Injection / Jailbreaks / Data Poisoning** -> attacks; catalogued by OWASP Top 10 for LLMs
- **Input Guardrails + PII Redaction** -> first checkpoint before model; mask PII before Tracing/Memory storage
- **Access Control in RAG + Authorization for Agents** -> agent never exceeds user's permissions in retrieval, tools, or handoffs
- **Least-privilege Tools + Tool Sandboxing + MCP Server Trust** -> limit damage if model is manipulated
- **Human Approval + Output Validation + Content Moderation** -> last checkpoints before irreversible actions or release
- **Secrets Management + API Key Rotation** -> protect credentials injected via Environment Configs and CI
- **Audit Logging** -> tracing with accountability; **Red Teaming** findings become Golden Dataset cases and guardrail rules
- **Data Leakage** -> the outcome all controls exist to prevent

### Master Connections Between Sections
1. **Agents -> Security:** Tool Calling creates the attack surface; security exists because the agent can act.
2. **Agents -> Evals:** The loop produces trajectories; Tracing captures, Evals grade, Error Analysis fixes.
3. **Evals -> Deployment:** Eval Gates turn quality scores into shipping decisions.
4. **Deployment -> Agents:** Prompt/Model are deployable artifacts, canaried and rolled back like code.
5. **Security -> Evals:** Red-team attacks become eval cases, making security testing continuous.

**Full circle:** Agent acts -> Tracing records -> Evals judge -> Errors fixed -> CI gates verify -> Deployment ships safely -> Security/Users generate new attacks and feedback -> back into Evals.
