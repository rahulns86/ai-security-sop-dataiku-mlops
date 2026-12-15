# AI Security SOP Pack for Dataiku MLOps

Dec 15, 2026 @Rahul  Ningappa Sagar

## Purpose, scope and frameworks

This pack makes every AI and ML project in a bank secure by design: risk-tiered at intake, built to a Dataiku-specific SOP, and approved at a security gate before go-live. It is a sample framework for a regulated financial institution and should be adapted to the bank's own policies, risk appetite and regulators.

**Scope:** all AI/ML use cases in all business units, from classical models to GenAI and AI agents. Version 1 covers projects built and deployed on Dataiku (Design, Automation and API nodes, LLM Mesh).

**Roles (RACI)**

| Activity | AI Security | Data science team | IT operations | Compliance | Model risk management | Business owner |
| --- | --- | --- | --- | --- | --- | --- |
| Use-case intake and risk tier | A | R | I | C | C | R |
| Threat model and risk assessment | A, R | R | C | C | C | I |
| Build to SOP controls | C | A, R | C | I | I | I |
| Go-live security review | A, R | R | C | C | C | I |
| Risk acceptance for exceptions | C | I | I | C | C | A |
| Monitoring and incident response | C | R | A, R | I | I | I |
| Training and awareness | A, R | R | R | C | I | I |

R = responsible, A = accountable, C = consulted, I = informed.

**Framework backbone**

| Framework | How this pack uses it |
| --- | --- |
| NIST AI RMF 1.0 | Structure of the SOP: Govern (roles, policy), Map (intake, context), Measure (testing, threat model), Manage (gate, monitoring) |
| MITRE ATLAS | Catalogue of attacker techniques for threat models |
| OWASP Top 10 for LLM Applications (2025) | Control checklist for GenAI and agent projects |
| OWASP Machine Learning Security Top 10 | Control checklist for classical ML projects |
| ISO/IEC 42001 and EU AI Act | Management-system and regulatory mapping (risk classes, documentation, human oversight) |
| Bank and sector rules (e.g. DORA, data protection law, local regulator guidance) | Operational resilience, third-party and data-protection requirements |

## Intake and risk tiering

Every AI use case enters a central register before any data is connected, and its tier decides how much security work it needs.

**Intake questions (one form per use case)**

1. What decision or output does the model produce, and who acts on it?
2. Is it customer-facing, or does it affect credit, pricing, fraud or AML decisions?
3. Which data sources are used? What is their classification (public, internal, confidential, restricted)? Is personal or customer data included?
4. Is it classical ML, GenAI (LLM), RAG over internal documents, or an AI agent that can call tools or APIs?
5. Which external models, APIs or packages are used, and where are they hosted?
6. Who can trigger the model in production (users, systems, the internet)?
7. What is the business impact if the model is wrong, leaks data or is unavailable?

**Risk tiers**

| Tier | Typical use cases | Security work required |
| --- | --- | --- |
| Tier 1 – Low | Internal analytics, dashboards, no personal data, human reviews all output | SOP baseline controls, self-assessment, light-touch go-live check |
| Tier 2 – Medium | Internal GenAI assistants, models on confidential data, internal process automation | Baseline controls, threat model, full go-live review |
| Tier 3 – High | Customer-facing models or chatbots, credit or fraud decisions, AI agents with write access, restricted data | All Tier 2 work, adversarial testing (red team), model risk management sign-off, quarterly review |

A project's tier can only go up during its life. Any change to data, model type, exposure or agent permissions triggers a new intake.

## SOP: security controls across the Dataiku lifecycle

Each Dataiku project follows eight control areas, in the order the project is built. MUST = mandatory for all tiers; SHOULD = mandatory for Tier 2 and 3.

| # | Control area | Dataiku stage | Controls | Risk addressed |
| --- | --- | --- | --- | --- |
| 1 | Access | Design node, project setup | MUST: access through bank SSO and Dataiku groups only, least privilege per project, no shared accounts. MUST: quarterly access review by project owner. SHOULD: separate groups for design and production | Unauthorised access, insider misuse |
| 2 | Data | Connections, datasets, recipes | MUST: only approved data connections; per-user or service-account credentials, never personal passwords in connections. MUST: data classified at intake; personal data masked or removed unless justified. SHOULD: data lineage recorded in the Flow | Data leakage, privacy breach |
| 3 | Code and dependencies | Code environments, notebooks, plugins | MUST: pinned code environments from the bank's approved package mirror. MUST: plugins approved by AI Security before install. SHOULD: dependency scanning on code environments | Supply-chain compromise |
| 4 | Secrets | Connections, code | MUST: API keys and passwords held in the bank vault or Dataiku secrets, never in code, notebooks or project variables. MUST: secret scanning before bundle creation | Credential leakage |
| 5 | Model development | Lab, visual ML, code recipes | MUST: training-data source and owner documented; write access to training data restricted. SHOULD: model card with intended use, limits and evaluation results; bias and robustness checks for Tier 3 | Data and model poisoning, unsafe models |
| 6 | Deployment | Project bundles, Deployer, Automation and API nodes | MUST: production changes only through bundles promoted Design to Automation via change management, four-eyes approval. MUST: API node endpoints authenticated, rate-limited, TLS only. MUST: no direct editing in the Automation node | Unauthorised change, model extraction, abuse of endpoints |
| 7 | GenAI and agents | LLM Mesh, prompt recipes, agents | MUST: LLMs only through approved LLM Mesh connections; no direct calls to external model APIs. MUST: personal-data detection and moderation guardrails on prompts and responses. MUST: RAG sources limited to documents the user is entitled to see. MUST: agents get least-privilege tools; any write action needs human approval in Tier 3 | Prompt injection, sensitive-data disclosure, excessive agency |
| 8 | Operations | Monitoring, audit trail | MUST: Dataiku audit logs and LLM Mesh usage logs forwarded to the SIEM. MUST: model performance and drift monitoring with alert owners. SHOULD: yearly re-review; Tier 3 quarterly | Undetected abuse, model degradation |

**Security requirements by lifecycle phase (summary)**

- **Development:** controls 1–5 complete before any production data is used.
- **Deployment:** controls 6–7 verified at the go-live gate.
- **Operation:** control 8 live from day one; incidents follow the bank's incident process with AI Security on the call list.

## Go-live security review checklist

No AI model reaches production without this checklist complete, with evidence attached, and signed by AI Security plus a second approver (four-eyes).

**Checklist (evidence in brackets)**

- [ ] Use case registered with current risk tier (register entry)
- [ ] Threat model done for Tier 2 and 3 (threat model document)
- [ ] Project access limited to named groups; review done (group export)
- [ ] Data sources approved and classified; personal data masked or justified (data inventory)
- [ ] Code environments pinned; plugins approved; dependency scan clean (scan report)
- [ ] No secrets in code, notebooks or variables (secret-scan result)
- [ ] Training-data owner and write access documented (model card)
- [ ] Model evaluation, bias and robustness results for Tier 3 (validation report)
- [ ] Bundle promoted through change management with four-eyes approval (change ticket)
- [ ] API endpoints authenticated, rate-limited, TLS only (API node configuration)
- [ ] GenAI: approved LLM Mesh connection, PII detection and moderation on, prompt-injection tests passed (test log)
- [ ] Agents: tool permissions least-privilege; human approval on write actions for Tier 3 (agent configuration)
- [ ] Audit and usage logs reaching the SIEM; drift monitoring and alert owner set (SIEM screenshot, monitoring config)
- [ ] Model risk management and compliance sign-off for Tier 3 (sign-off record)
- [ ] Project team completed AI security training (training record)

**Decision outcomes**

| Outcome | Meaning |
| --- | --- |
| Approved | All items met; go-live allowed |
| Approved with conditions | Minor gaps with a fix date of 30 days or less, tracked as findings |
| Rejected | A MUST control missing; project returns to build |

**Exceptions and risk acceptance:** a MUST control may be waived only through a written risk acceptance signed by the accountable business owner, with AI Security's assessment attached, a compensating control and an expiry date of at most 12 months. Exceptions are reported monthly to the AI risk forum.

## Sample threat model: customer-service RAG chatbot

The example system is a Tier 3 chatbot on the bank's website that answers product questions from internal documents, built in Dataiku with LLM Mesh and a RAG knowledge bank. Its top three risks are prompt injection, leakage of internal or customer data, and poisoned knowledge-base documents.

**Data flow:** customer browser → web front end → Dataiku API node endpoint → retrieval from the knowledge bank (internal product documents) → LLM via LLM Mesh → guardrails → response to customer. Logs go to the SIEM.

**Trust boundaries:** (1) internet to API endpoint, (2) document owners to knowledge bank, (3) bank to external LLM provider.

| # | Threat | MITRE ATLAS | OWASP LLM Top 10 (2025) | Likelihood / impact | Controls (SOP area) |
| --- | --- | --- | --- | --- | --- |
| T1 | Customer uses prompt injection to override instructions or extract the system prompt | LLM Prompt Injection (AML.T0051) | LLM01 Prompt Injection; LLM07 System Prompt Leakage | High / Medium | Input and output guardrails, no secrets in prompts, injection test suite before go-live (7) |
| T2 | Hidden instructions inside a retrieved document (indirect injection) | LLM Prompt Injection (AML.T0051) | LLM01 Prompt Injection; LLM08 Vector and Embedding Weaknesses | Medium / High | Only approved document owners can publish to the knowledge bank; content review; retrieved text treated as data (2, 7) |
| T3 | Bot reveals internal or customer data | LLM Data Leakage (AML.T0057) | LLM02 Sensitive Information Disclosure | Medium / High | Knowledge bank limited to public-facing documents; PII detection on responses; no customer data in the index (2, 7) |
| T4 | Attacker or insider plants false content in source documents | Poison Training Data (AML.T0020) | LLM04 Data and Model Poisoning | Low / High | Write access restricted and logged; document versioning; periodic answer-quality checks (2, 5, 8) |
| T5 | Compromised package or plugin in the code environment | ML Supply Chain Compromise (AML.T0010) | LLM03 Supply Chain | Low / High | Approved package mirror, pinned environments, plugin approval, dependency scanning (3) |
| T6 | Bot gives confident wrong answers on fees or eligibility | — | LLM09 Misinformation | Medium / Medium | Grounded answers with citations; refuse when no source; disclaimers; human handover (5, 7) |
| T7 | Abuse of the endpoint to run up cost or deny service | Denial of ML Service | LLM10 Unbounded Consumption | Medium / Medium | Authentication, rate limits, token caps per session, cost alerts (6, 8) |
| T8 | Response rendered unsafely in the web page (script injection) | — | LLM05 Improper Output Handling | Low / Medium | Output encoding in the front end; no raw HTML from the model (6) |

**Residual risk:** after controls, T1 and T3 remain Medium because LLM guardrails cannot fully stop novel injections. They are accepted only with red-team testing before go-live, monitoring of flagged prompts and a quarterly review.

*Check ATLAS technique IDs against the current ATLAS release before publishing; IDs and names are updated over time.*

## Training, rollout and publishing

The SOP only works if project teams follow it, so training is role-based, short and Dataiku-specific, with completion required before the go-live gate.

**Role-based training**

| Audience | Format | Topics |
| --- | --- | --- |
| Data scientists and ML engineers | 2-hour hands-on workshop | Prompt injection demo, secrets handling, safe code environments, building to the SOP in Dataiku |
| Business unit owners | 45-minute briefing | Risk tiers, shadow AI, data rules, what risk acceptance means |
| IT operations | 1-hour session | API node security, log forwarding, monitoring and incident response for models |
| AI security champions (one per business unit) | Monthly 30-minute call | New threats, SOP updates, lessons from reviews |

**30-60-90 day rollout**

| Phase | Deliverables |
| --- | --- |
| Days 1–30 | Meet data science, IT operations, compliance and model risk leads; inventory current Dataiku projects into the register; agree risk tiers and RACI |
| Days 31–60 | Publish SOP version 1 for Dataiku MLOps and the go-live checklist; pilot reviews on two live projects; first data scientist workshop |
| Days 61–90 | Gate mandatory for all new projects; champions named per business unit; first monthly AI risk forum and exception report; plan SOP version 2 for non-Dataiku AI |

**Publishing this pack on GitHub**

1. Export this doc to Markdown.
2. Create a public repo, e.g. `ai-security-sop-dataiku-mlops`, with one file per section: `README.md` (purpose and frameworks), `intake-and-risk-tiering.md`, `sop-dataiku-controls.md`, `go-live-checklist.md`, `threat-model-rag-chatbot.md`, `training-and-rollout.md`.
3. Add a short note in the README that this is a sample framework, not any employer's internal policy.
4. Link the repo in the CV under Projects and in the LinkedIn Featured section.
