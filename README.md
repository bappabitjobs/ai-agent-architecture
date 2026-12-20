# AI Security

> Complete AI Security document: core concepts, deep dive, lifecycle, Top 10 threats, best practices, and overall architecture.

![AI Security - Defense in Depth](images/04-ai-security.webp)

## Core Concepts (20)

1. **Prompt Injection** — user input overrides system instructions
2. **Indirect Prompt Injection** — malicious instructions hidden in docs, web, email, RAG content
3. **Jailbreaks** — bypass safety policy via roleplay, encoding, multi-turn tricks
4. **OWASP Top 10 for LLMs** — standard catalogue of LLM application risks
5. **Input Guardrails** — screen input for injection, PII, abuse before model/tools
6. **Output Validation** — schema, policy, secret checks before output or tool execution
7. **PII Redaction** — detect and mask personal data before logs, third parties, storage
8. **Data Leakage** — unintended exposure via answers, logs, retrieval, memory
9. **Least-privilege Tools** — minimum tool permissions needed for the job
10. **Tool Sandboxing** — isolated execution, restricted network, filesystem, resources
11. **Secrets Management** — vault-stored keys and tokens, never in code, prompts, logs
12. **API Key Rotation** — periodic and incident-driven key replacement
13. **Authorization for Agents** — agent acts only within the user's permissions
14. **Human Approval for Actions** — confirm payments, deletes, emails, deploys
15. **Content Moderation** — detect harmful content in inputs and outputs
16. **Data Poisoning** — corrupted training, retrieval, or memory data alters behavior
17. **Access Control in RAG** — permission-filter retrieval before chunks enter the prompt
18. **MCP Server Trust** — verify identity, review tools, allowlist, monitor changes
19. **Audit Logging** — who, what, tools, data, approvals, outcome for forensics and compliance
20. **Red Teaming** — adversarial testing; findings become guardrails and eval cases

## AI Security Deep Dive

### Quick Insights
AI security protects the complete AI ecosystem: models, data, prompts, applications, infrastructure, tools, and users. It prevents prompt injection, data poisoning, model theft, sensitive data leakage, and unsafe AI actions. Security must cover the full lifecycle: development, deployment, monitoring, and incident response. Strong access controls, input/output validation, data governance, and continuous testing are essential, with monitoring for unusual behavior and human oversight for high-risk decisions. Treat AI as a complete system, not an isolated technology.

Businesses use AI to write content, analyze data, detect fraud, generate code, answer customers, support security teams, and automate operations. As AI gains access to sensitive data and business tools, it introduces new security risks.

### What is AI Security?
AI security protects AI systems, models, data, applications, infrastructure, and users from unauthorized access, manipulation, misuse, leakage, and disruption. It combines traditional cybersecurity with controls designed for ML, generative AI, LLMs, and AI agents.

In simple terms:
- Attackers cannot secretly change how the system behaves -> connects to **Data Poisoning, Prompt Injection, Audit Logging**
- Sensitive information is not exposed through prompts or responses -> **PII Redaction, Data Leakage, Access Control in RAG**
- Training data and models remain protected -> **Data Poisoning, Model Theft, Secrets Management**
- AI outputs are checked before affecting other systems -> **Output Validation, Human Approval for Actions, Tool Sandboxing**

Key questions it answers: What if someone manipulates the model? Can a chatbot reveal confidential information? What if an agent performs an action it was never supposed to perform? -> connects to **Authorization for Agents, Least-privilege Tools, Trajectory Evals**

### AI Security Lifecycle

```mermaid
flowchart LR
    A[1. Plan] --> B[2. Build] --> C[3. Test] --> D[4. Deploy] --> E[5. Monitor] --> F[6. Respond] --> A
```

| Stage | What happens | Connects to existing points |
|---|---|---|
| 1. Plan | Threat modeling, risk assessment, data classification, policy | OWASP Top 10, Authorization, Access Control |
| 2. Build | Secure prompts, guardrails, least-privilege tools, secrets handling | Input Guardrails, Least-privilege Tools, Secrets Management, MCP Server Trust |
| 3. Test | Red teaming, jailbreak/injection tests, evals | Red Teaming, Golden Datasets, Synthetic Test Data, Eval Gates |
| 4. Deploy | Controlled release, permissions, sandboxing | CI/CD, Canary Releases, Feature Flags, Tool Sandboxing, Rollbacks |
| 5. Monitor | Watch behavior, misuse, drift, cost, latency, leakage | Tracing, Audit Logging, Alerts and Dashboards, User Feedback |
| 6. Respond | Incident response, revoke keys, rollback, add new eval cases | API Key Rotation, Rollbacks, Error Analysis, Regression Evals |

The lifecycle is a loop: incidents in Respond become new tests in Test and new controls in Plan.

### AI Security vs AI for Cybersecurity
Connected, but not the same. One secures AI itself; the other uses AI as a security tool. Both are essential.

| AI Security: Protecting AI Systems | AI for Cybersecurity: Using AI in Security Operations |
|---|---|
| Protect models from prompt injection | Detect phishing emails |
| Secure training data from poisoning | Analyze security logs faster |
| Prevent sensitive data leakage from AI systems | Support threat detection and response |
| Prevent model theft and unauthorized agent actions | Prioritize vulnerabilities, investigate malware |
| Validate AI outputs before they affect other systems | Summarize alerts, automate parts of incident response, identify suspicious activity |

A mature strategy addresses both: use AI safely while protecting AI-powered systems from attack. Note the connection: an AI used for cybersecurity must itself be secured by AI security, otherwise attackers can poison its logs or inject its prompts.

### Why is AI Security Important?
Traditional applications follow instructions written directly in code. AI behavior depends on training data, prompts, user context, retrieved documents, model settings, and external tools. Each dependency is a new attack surface.

Example: an assistant that reads email, accesses customer records, and schedules meetings. A malicious instruction hidden in an email (Indirect Prompt Injection) could make it ignore its rules, reveal private information, or perform an unauthorized action. Securing the login page is not enough; the organization must also protect model instructions, retrieved data, tool permissions, outputs, and the decision-making workflow.

This connects directly to: **Context Engineering** (untrusted context), **Access Control in RAG** (retrieved data), **Least-privilege Tools + Authorization** (tool permissions), **Output Validation** (outputs), and **Trajectory Evals + Audit Logging** (decision workflow).

### What Does AI Security Protect?
The complete AI lifecycle, not only the final model.

**1. Training and Business Data** — public information, internal documents, customer records, source code, financial data, images, conversations, operational logs. Protect from unauthorized access, poisoning, leakage, and misuse. Connects to: **Data Poisoning, PII Redaction, Access Control in RAG, Long-term Memory, Tracing/Audit Logging** (logs and conversations are data too).

**2. Models** — weights, fine-tunes, embeddings. Protect from theft, extraction, tampering. Connects to: **Model Versioning, Secrets Management, API Key Rotation**.

**3. Prompts and Instructions** — system prompts, skills, context. Protect from injection and extraction. Connects to: **Prompt Injection, Prompt Versioning, Agent Skills, Context Engineering**.

**4. Applications and Agents** — agent loop, planning, memory, handoffs. Protect from manipulation and unsafe actions. Connects to: **Agent Loop, Stop Conditions, Human in the Loop, Authorization**.

**5. Tools and Integrations** — MCP servers, APIs, databases, code execution. Connects to: **MCP Server Trust, Tool Sandboxing, Least-privilege Tools**.

**6. Infrastructure** — containers, Kubernetes, GPUs, networks. Connects to: **Docker, Kubernetes, Infrastructure as Code, Environment Configs**.

**7. Users and Outputs** — people affected by decisions and actions. Connects to: **Content Moderation, Output Validation, Human Approval, User Feedback**.

## Top 10 AI Security Threats

Secure every layer of the AI ecosystem. Each threat below is mapped to the defense, eval, and deployment points already in this document.

### 1. Prompt Injection
Hostile instructions steer the model away from its intended job. They may be typed directly by an attacker or smuggled inside a document, email, image, or webpage the app processes. Danger grows sharply once the assistant can reach private data or invoke tools.
- **Defense:** Input Guardrails, context isolation (treat retrieved content as data, not commands), Least-privilege Tools
- **Test:** Red Teaming, Synthetic Test Data attack cases in Golden Datasets

### 2. Data and Model Poisoning
Corrupted material is slipped into training sets, fine-tuning data, embedding stores, or model updates. Goals include quietly lowering accuracy, planting a hidden trigger, biasing particular predictions, or causing failures only under specific conditions.
- **Defense:** data governance, source verification, versioned datasets, Access Control in RAG
- **Test:** Regression Evals, Error Analysis watching for sudden behavior shifts

### 3. Evasion and Adversarial Inputs
An input is carefully tweaked so a human sees nothing unusual, yet the model reaches the wrong verdict. Classic targets are image recognition, malware and spam filters, and biometric checks.
- **Defense:** input validation, adversarial training/testing, ensemble or fallback checks
- **Test:** adversarial cases in Golden Datasets, Trajectory/Tool accuracy checks for agents

### 4. Sensitive Information Disclosure
The application reveals things it should not: personal details, internal documents, source code, system prompts, or earlier conversation. Root causes are weak permission checks, careless prompt design, poor tenant separation, and retrieval that searches far beyond what the user may see.
- **Defense:** Access Control in RAG, Authorization for Agents, PII Redaction, Output Validation
- **Test:** leakage probes in Red Teaming, Faithfulness checks against permitted context only

### 5. Model Theft and Extraction
A trained model represents major investment and intellectual property. Attackers probe it repeatedly to clone its behavior, or go after the assets directly: weight files, configuration, training details, proprietary prompts, via breached infrastructure or exposed endpoints.
- **Defense:** Secrets Management, API Key Rotation, rate limits, endpoint authentication, Model Versioning with access logs
- **Monitor:** Audit Logging for abnormal query volume or patterns

### 6. AI Supply-Chain Attacks
Modern AI apps are assembled from outside parts: pre-trained models, open-source libraries, datasets, plugins, APIs, cloud services, model repositories, and development frameworks. If any one dependency is compromised, untrusted, vulnerable, or tampered with, the risk spreads to the whole application.
- **Defense:** trusted sources only, integrity verification, pinned versions, MCP Server Trust, Infrastructure as Code review
- **Deploy:** CI/CD dependency scanning, Eval Gates after every dependency upgrade

### 7. Improper Output Handling
Model output is fed straight into another system with no checking in between. When that output is a database query, HTML, a shell command, or code, unchecked execution can enable injection attacks, unauthorized actions, or full system compromise.
- **Defense:** Output Validation, schema enforcement, secure encoding, approved-command allowlists, Tool Sandboxing
- **Rule:** treat model output exactly like untrusted user input

### 8. Excessive Agency
The system is given more permission or independence than its job requires. An assistant meant to summarize customer records should never also hold unrestricted power to edit or delete them.
- **Defense:** Least-privilege Tools, Authorization for Agents, Human Approval for Actions, Feature Flag kill switches
- **Test:** Tool Call Accuracy and Trajectory Evals verifying the agent never exceeds its mandate

### 9. Misinformation and Hallucinations
Models can sound completely confident while being incomplete, misleading, or plain wrong. It becomes a security issue when people or automated systems act on it: false threat intelligence, invented legal guidance, unsafe code, or fabricated incident details can cause real damage.
- **Defense:** Faithfulness evaluation, citations/grounding, Context Precision, Human in the Loop for high-stakes decisions
- **Test:** LLM as a Judge with Rubric Scoring, Golden Datasets for factual domains

### 10. Unbounded Consumption
AI inference consumes real compute. Flooding the service with huge, complex, or repeated requests burns processing capacity, inflates operating cost, slows responses, and can deny service to legitimate users. Agent loops make this worse because one request can trigger many model and tool calls.
- **Defense:** rate limiting, quotas, Stop Conditions, budget caps per request/user
- **Monitor:** Cost per Request, P95 Latency, Alerts and Dashboards, Autoscaling limits

## AI Security Best Practices

### 1. Maintain an AI Inventory
Know every approved AI tool, model, dataset, application, provider, API, plugin, and agent in use. For each, record the owner, the data it can reach, and the actions it is allowed to perform. You cannot secure systems you do not know exist.
- Connects to: MCP Server Trust, Model Versioning, Audit Logging

### 2. Assess AI Risks Early
Judge the risk before deployment, not after an incident. A public FAQ chatbot needs far lighter controls than a system touching financial data, medical records, production infrastructure, or customer decisions. Match control strength to impact.
- Connects to: OWASP Top 10 for LLMs, lifecycle stage 1 (Plan), Eval Gates

### 3. Apply Strong Data Governance
Track where AI data originates, who owns it, how it is used, who may access it, and how long it is kept. Minimize sensitive data, encrypt it where appropriate, and delete it when it is no longer needed.
- Connects to: Data Poisoning defense, PII Redaction, Access Control in RAG, Long-term Memory retention

### 4. Use Least-Privilege Access
People, applications, models, and agents each receive only the permissions their task truly needs, nothing extra. High-impact actions additionally require explicit human approval.
- Connects to: Least-privilege Tools, Authorization for Agents, Excessive Agency, Human Approval

### 5. Validate Inputs and Outputs
Treat everything as untrusted: user prompts, uploaded files, retrieved content, and the model's own responses. Apply input filtering, output validation, secure encoding, approved-command lists, context isolation, and content checks sized to the use case.
- Connects to: Input Guardrails, Output Validation, Prompt Injection, Improper Output Handling

### 6. Secure the AI Supply Chain
Take models, datasets, libraries, and plugins only from trusted sources. Verify origin and integrity, trial them in controlled environments first, and keep watching dependencies for newly disclosed vulnerabilities.
- Connects to: AI Supply-Chain Attacks, MCP Server Trust, CI/CD scanning, Canary Releases

### 7. Conduct AI Red Teaming
Test the system the way an attacker would. The red team tries to manipulate the model, bypass controls, extract sensitive information, abuse connected tools, and surface unsafe behavior before real attackers find it.
- Connects to: Red Teaming, Golden Datasets (findings become test cases), lifecycle stage 3 (Test) and stage 6 (Respond)

### Threat-to-Practice Map
| Threat | Primary best practice |
|---|---|
| Prompt Injection | 5. Validate Inputs and Outputs |
| Data and Model Poisoning | 3. Data Governance + 6. Supply Chain |
| Evasion / Adversarial Inputs | 7. Red Teaming |
| Sensitive Information Disclosure | 3. Data Governance + 4. Least Privilege |
| Model Theft and Extraction | 1. AI Inventory + 4. Least Privilege |
| AI Supply-Chain Attacks | 6. Secure the Supply Chain |
| Improper Output Handling | 5. Validate Inputs and Outputs |
| Excessive Agency | 4. Least-Privilege Access |
| Misinformation / Hallucinations | 2. Assess Risks Early + evals (Faithfulness) |
| Unbounded Consumption | 1. AI Inventory (know your endpoints) + rate limits, Stop Conditions |

## Overall AI Security Architecture

![Overall AI Security Architecture](images/06-ai-security-overall-architecture.webp)

How to read this diagram:
- **Center:** the protected AI system, layered as Users and Outputs, Applications and Agents, Prompts and Instructions, Models, Training and Business Data, Tools and Integrations, and Infrastructure. This is the "What Does AI Security Protect" stack.
- **Left:** the Top 10 Threats attacking that stack. Every threat targets a specific layer: poisoning targets data, extraction targets models, injection targets prompts, excessive agency targets agents and tools, unbounded consumption targets infrastructure.
- **Right:** the defense controls forming defense in depth around the stack. No single control stops every threat; each threat must bypass several layers.
- **Top:** the AI Security Lifecycle (Plan, Build, Test, Deploy, Monitor, Respond) governing how controls are designed, tested, shipped, watched, and improved.
- **Bottom:** the Best Practices foundation plus OWASP Top 10 for LLMs, Secrets Management, API Key Rotation, and Audit Logging supporting every layer.
- **Bottom right:** AI for Cybersecurity, using AI as a security tool. It sits outside the protected stack but must itself be protected by the same architecture.
- **Feedback loop:** Monitor and Respond feed incidents back into Red Teaming and Golden Datasets, so every attack improves the Test stage of the next lifecycle cycle.
