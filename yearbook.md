# Snowflake Yearbook 2026
## The Annual Record of Snowflake’s Data, AI & Platform Evolution

**An independent publication by Snowflake Simplified (SSVI)**  
**Edition:** 2026 | **Editorial cut-off:** 25 December 2026

> One year. One platform. The innovations, releases, and shifts shaping Snowflake.

---

## About this yearbook

Snowflake Yearbook 2026 is an independently researched annual reference to selected developments across Snowflake’s data, AI, engineering, governance, and application platform.

It is written for data architects, engineers, developers, platform owners, and technology leaders who want a concise record of what changed—and why it matters.

This is a curated yearbook, not a replacement for Snowflake’s full release archive. Each item should be checked against its linked release note before implementation. Availability can vary by cloud, region, edition, and account.

### How to read the entries

- **GA** — Generally Available, as stated in the linked Snowflake release note.
- **Preview** — Preview status as stated in the linked release note; production suitability and availability may be limited.
- **Announcement** — Publicly announced direction or product, not necessarily a generally available capability.
- **Platform impact** — A short explanation of the practical significance, not a claim that every workload benefits.

---

# 1. Enterprise AI Moves from Chat to Work

## Snowflake CoCo: AI agent for data teams
Snowflake’s CoCo direction extends AI assistance beyond isolated code completion into data engineering, analysis, development, and multi-step work. The product story increasingly centers on an agent that can help plan and carry out engineering tasks within Snowflake workflows.

**Why it matters:** The development experience is shifting from “generate a snippet” toward “help complete a task,” making review, permissions, context, and observability essential parts of the workflow.

**Official reference:** [Snowflake release notes](https://docs.snowflake.com/en/release-notes/all-release-notes)

## Snowflake CoWork: Agent for knowledge workers
CoWork extends enterprise AI into everyday knowledge work, helping users ask questions about business information and work with data through a more natural agent experience.

**Why it matters:** Enterprise AI adoption is no longer limited to data specialists. Business context, access control, and trusted definitions become central when agents serve a wider audience.

**Official reference:** [Snowflake Expedition 2026: trusted AI agents](https://www.snowflake.com/en/news/press-releases/expedition-2026-business-ontology-ai-gateway/)

## Agents, tools, and MCP connections
Snowflake’s agent platform is increasingly built around tools and connected systems. The release archive documents support for tools in CoCo and Cortex Agents, Cortex AI Gateway tools, and long-running tool calls that can be backgrounded.

**Why it matters:** Agents become useful when they can act through governed tools—not just produce text. Tool permissions, traceability, and safe execution become architectural concerns.

**Official reference:** [Snowflake release notes](https://docs.snowflake.com/en/release-notes/all-release-notes)

## Cortex Agents for Slack
**Status:** Preview (December 2026 release archive)

Snowflake documented Cortex Agents for Slack, bringing agent interactions into a collaboration environment where teams already communicate and work.

**Why it matters:** This is another step toward meeting users inside their existing workflow rather than requiring every interaction to start in a data console.

**Official reference:** [Snowflake release notes](https://docs.snowflake.com/en/release-notes/all-release-notes)

---

# 2. Business Context Becomes an AI Foundation

## Cortex Sense
**Status:** Preview (9 December 2026)

Cortex Sense brings together business knowledge from semantic views, query history, dbt models, dashboards, and documentation to help CoCo and Cortex Agents answer questions using an organization’s existing context.

**Why it matters:** Enterprise AI needs more than access to tables. It needs the definitions, relationships, and usage patterns that make data meaningful to the business.

**Official reference:** [Cortex Sense release note](https://docs.snowflake.com/en/release-notes/all-release-notes)

## Semantic views: reusable business definitions
Snowflake continued evolving semantic views as a structured way to represent business concepts, dimensions, measures, and relationships for analytics and AI.

December’s release archive lists composable semantic views and caller’s-rights semantic views in Preview.

**Why it matters:** Reusable business meaning can reduce duplicated logic across dashboards, queries, and AI applications—provided definitions are governed and maintained.

**Official reference:** [Snowflake release notes](https://docs.snowflake.com/en/release-notes/all-release-notes)

## Semantic View Autopilot from BI assets
Snowflake documented preview support for creating semantic views from connected dashboards and from Looker explores ingested through Horizon Catalog connectors.

**Why it matters:** Existing BI models can become a starting point for a shared semantic layer, potentially reducing manual modeling effort.

**Status:** Preview, December 2026  
**Official reference:** [Snowflake release notes](https://docs.snowflake.com/en/release-notes/all-release-notes)

## Business Ontology in Horizon Context
Snowflake announced Business Ontology as a capability within Horizon Context for approving official business definitions and linking them to underlying data objects.

**Why it matters:** A shared, owned definition of business concepts can help keep analytics and agent answers consistent across tools.

**Status:** Announced at Expedition 2026; verify current availability in official documentation.  
**Official reference:** [Snowflake Expedition 2026 announcement](https://www.snowflake.com/en/news/press-releases/expedition-2026-business-ontology-ai-gateway/)

---

# 3. AI Models, Functions, and Multimodal Data

## A broader Cortex model portfolio
Snowflake’s 2026 release archive records frequent additions and updates to models available through Cortex AI services. Model availability and supported interfaces vary by release and region.

**Why it matters:** Organizations can choose models for different workloads, but need a clear approach to evaluation, cost, privacy, and model lifecycle management.

**Official reference:** [All Snowflake release notes](https://docs.snowflake.com/en/release-notes/all-release-notes)

## AI_EXTRACT improvements
**Status:** GA (10 December 2026)

Snowflake made the AI_EXTRACT accuracy improvements previously introduced in Preview generally available.

**Why it matters:** Document extraction is a practical bridge between unstructured business information and analytics, applications, and AI workflows.

**Official reference:** [Snowflake release notes](https://docs.snowflake.com/en/release-notes/all-release-notes)

## AI Function development and lifecycle management
Snowflake documented generally available support for defining AI functions declaratively in DCM Projects, bringing them into a managed deployment lifecycle.

**Status:** GA (3 December 2026)

**Why it matters:** AI functions can be treated more like managed software assets—with versioning, deployment practices, and repeatable configuration—instead of one-off SQL experimentation.

**Official reference:** [Snowflake release notes](https://docs.snowflake.com/en/release-notes/all-release-notes)

## AI_TRANSCRIBE and multimodal workloads
Snowflake’s 2026 releases include continued updates to audio transcription and AI capabilities for different content types. Individual model and input capabilities have separate availability and service requirements.

**Why it matters:** Audio, documents, images, and video can become data sources for enterprise workflows, but need careful evaluation of accuracy, provenance, and cost.

**Official reference:** [Snowflake release notes](https://docs.snowflake.com/en/release-notes/all-release-notes)

---

# 4. AI Governance, Observability, and Cost

## Cortex AI Gateway
Snowflake positions Cortex AI Gateway as a common control point for agent and model connections, with governance, routing, and consumption management.

**Why it matters:** As enterprises move from pilots to many agents and applications, a central view of model access, policies, reliability, and spend becomes increasingly important.

**Official reference:** [Snowflake Expedition 2026: Business Ontology and AI Gateway](https://www.snowflake.com/en/news/press-releases/expedition-2026-business-ontology-ai-gateway/)

## Dynamic model routing
Snowflake announced dynamic model routing in August 2026, describing automatic selection of models based on factors such as task needs, quality, speed, preferences, and cost.

**Why it matters:** Routing simpler work to more efficient models and complex work to stronger models can help manage inference economics—but requires measurement and quality validation.

**Official reference:** [Snowflake dynamic model routing announcement](https://www.snowflake.com/en/news/press-releases/snowflake-unlocks-better-ai-economics-dynamic-model-routing/)

## AI usage, quotas, and cost controls
Snowflake’s 2026 release archive includes additional usage tracking and consumption controls across AI and agent experiences.

**Why it matters:** AI governance is not complete without cost attribution, quotas, and visibility into who or what is consuming resources.

**Official reference:** [Snowflake release notes](https://docs.snowflake.com/en/release-notes/all-release-notes)

## Trace analytics for Cortex AI Gateway
**Status:** Preview (November 2026)

Trace analytics provides visibility into model usage, reliability, MCP tool calls, and sessions through gateway trace data.

**Why it matters:** Agent observability must include the model and the tools it invokes—not only the final answer shown to a user.

**Official reference:** [Snowflake preview features](https://docs.snowflake.com/en/release-notes/preview-features)

---

# 5. Data Governance and Security

## Tag-based data protection policies
**Status:** GA (10 December 2026)

Snowflake made tag-based data protection policies generally available, enabling policies to be associated with tags and applied to tagged objects.

**Why it matters:** Tag-driven policy application can make protection more consistent and scalable across large data estates.

**Official reference:** [Snowflake release notes](https://docs.snowflake.com/en/release-notes/all-release-notes)

## Tokenization policies
**Status:** GA (10 December 2026)

Tokenization policies support tokenizing sensitive values during ingestion so original values are not written into protected tables.

**Why it matters:** Protection closer to ingestion can reduce downstream exposure and simplify sensitive-data handling patterns.

**Official reference:** [Snowflake release notes](https://docs.snowflake.com/en/release-notes/all-release-notes)

## AI mode for sensitive data classification
**Status:** GA (7 December 2026)

Snowflake made AI mode for sensitive data classification generally available, with support for models in AWS and Azure regions.

**Why it matters:** AI-assisted classification can help teams discover sensitive information at scale, while classification outputs still need validation and policy governance.

**Official reference:** [Snowflake release notes](https://docs.snowflake.com/en/release-notes/all-release-notes)

## Temporary role grants
**Status:** GA (1 December 2026)

Temporary role grants provide time-limited role access for users.

**Why it matters:** Temporary privilege can support more disciplined access workflows and reduce unnecessary long-lived grants.

**Official reference:** [Snowflake release notes](https://docs.snowflake.com/en/release-notes/all-release-notes)

---

# 6. Open Data and Lakehouse Interoperability

## Horizon Catalog and open governance
Snowflake’s Horizon Catalog strategy continued to expand governance and discovery across Snowflake and external data environments.

**Why it matters:** Enterprise data increasingly spans multiple engines, formats, and platforms. Governance and context need to travel across that landscape.

**Official reference:** [Snowflake open framework for interoperable enterprise data and AI](https://www.snowflake.com/en/news/press-releases/snowflake-pioneers-new-open-framework-for-interoperable-enterprise-data-and-ai/)

## Apache Iceberg and external engines
Snowflake’s 2026 release archive records continued Iceberg development and external engine access capabilities. Check each release note for table type, region, engine, and status requirements.

**Why it matters:** Open table formats can broaden data access and reduce dependence on a single processing engine, while introducing new operational and governance considerations.

**Official reference:** [Snowflake release notes](https://docs.snowflake.com/en/release-notes/all-release-notes)

## Parquet Direct
**Status:** Preview (October 2026)

Parquet Direct allows querying Apache Parquet files in a data lake in place through read-only Apache Iceberg tables, with schema and Hive partition inference and event-driven auto-refresh.

**Why it matters:** It offers a path to query external Parquet data without first loading it into conventional managed tables.

**Official reference:** [Snowflake preview features](https://docs.snowflake.com/en/release-notes/preview-features)

---

# 7. Data Engineering and Platform Evolution

## Dynamic Tables: faster SCD Type 2 pipelines
Snowflake documented a December improvement for supported Dynamic Table definitions using top-level LEAD or LAG window functions. Incremental refresh can reuse stored values to reduce refresh work.

**Why it matters:** Historical change tracking is a common warehouse pattern; reducing incremental refresh work can improve pipeline efficiency for supported designs.

**Official reference:** [2026 performance improvements](https://docs.snowflake.com/en/release-notes/performance-improvements-2026)

## Dynamic Tables: DISTINCT refresh optimization
Snowflake documented an October optimization for supported top-level DISTINCT definitions, reusing stored values during incremental refresh.

**Why it matters:** Incremental pipelines can avoid repeating work when the definition matches supported optimization patterns.

**Official reference:** [2026 performance improvements](https://docs.snowflake.com/en/release-notes/performance-improvements-2026)

## Snowpark Container Services GPU_R4K
**Status:** GA (8 December 2026, AWS)

Snowflake made the GPU_R4K instance family generally available for Snowpark Container Services on AWS. The release note describes workloads including model serving, batch inference, smaller and mid-sized LLM inference or fine-tuning, and embedding generation.

**Why it matters:** GPU-backed compute expands the options for AI workloads that need specialized infrastructure inside Snowflake’s platform environment.

**Official reference:** [Snowflake release notes](https://docs.snowflake.com/en/release-notes/all-release-notes)

## Materialized virtual columns
**Status:** GA (11 December 2026)

Materialized virtual columns store expression-derived values when rows are written, allowing queries to read stored results rather than recompute expressions each time.

**Why it matters:** For suitable workloads, this can reduce repeated expression evaluation and improve query efficiency.

**Official reference:** [Snowflake release notes](https://docs.snowflake.com/en/release-notes/all-release-notes)

## Optima Clustering
**Status:** GA (4 December 2026)

Automatic clustering key selection extends Snowflake’s workload-aware optimization capabilities.

**Why it matters:** It can help reduce manual physical-design tuning, though impact remains workload-specific.

**Official reference:** [Snowflake release notes](https://docs.snowflake.com/en/release-notes/all-release-notes)

---

# 8. Application and Developer Platform

## Snowflake App Runtime in Native Apps
**Status:** Preview (4 December 2026)

Providers can package a serverless Snowflake App Runtime app with a Native App and use it as the app’s default UI.

**Why it matters:** Native Apps can move toward richer application experiences with less infrastructure management for the provider.

**Official reference:** [Snowflake release notes](https://docs.snowflake.com/en/release-notes/all-release-notes)

## Streamlit over private connectivity
**Status:** GA (14 December 2026)

Snowflake documented embedding Streamlit in Snowflake apps in external pages over private connectivity.

**Why it matters:** Organizations with private network requirements can integrate application experiences while keeping traffic on private endpoints.

**Official reference:** [Snowflake release notes](https://docs.snowflake.com/en/release-notes/all-release-notes)

## Snowflake Postgres
Snowflake Postgres continued evolving with operational improvements such as read replicas following authentication changes made on the leader instance.

**Why it matters:** Operational consistency across leader and replica configurations reduces manual administration for transactional workloads.

**Official reference:** [Snowflake release notes](https://docs.snowflake.com/en/release-notes/all-release-notes)

---

# 9. Selected 2026 Timeline

This timeline highlights selected releases, not every weekly server update, driver, connector, model, or service release.

| Date | Milestone | Status |
|---|---|---|
| 18 Aug 2026 | Dynamic model routing announced for Cortex AI Gateway and Snowflake AI experiences | Announcement / availability varies by capability |
| Oct 2026 | Parquet Direct for querying lake Parquet in place | Preview |
| Nov 2026 | Trace analytics for Cortex AI Gateway | Preview |
| 1 Dec 2026 | Temporary role grants to users | GA |
| 3 Dec 2026 | DCM Projects declarative management of AI functions | GA |
| 4 Dec 2026 | Optima Clustering automatic key selection | GA |
| 4 Dec 2026 | Snowflake App Runtime in Native Apps | Preview |
| 7 Dec 2026 | AI mode for sensitive data classification | GA |
| 8 Dec 2026 | Cortex Agents for Slack | Preview |
| 8 Dec 2026 | GPU_R4K for Snowpark Container Services on AWS | GA |
| 9 Dec 2026 | Cortex Sense | Preview |
| 10 Dec 2026 | AI_EXTRACT improvements | GA |
| 10 Dec 2026 | Tag-based protection and tokenization policies | GA |
| 11 Dec 2026 | Materialized virtual columns | GA |
| 11 Dec 2026 | Composable and caller’s-rights semantic views | Preview |
| 14 Dec 2026 | Adaptive RSS in CoCo | Preview |
| 14 Dec 2026 | Streamlit embedding over private connectivity | GA |
| 15 Dec 2026 | DeepSeek V4.1 Flash model in Cortex Inference | Preview |

**Full source archive:** [Snowflake All Release Notes](https://docs.snowflake.com/en/release-notes/all-release-notes)  
**Preview tracker:** [Snowflake Preview Features](https://docs.snowflake.com/en/release-notes/preview-features)  
**Performance record:** [2026 Performance Improvements](https://docs.snowflake.com/en/release-notes/performance-improvements-2026)

---

# 10. What 2026 Means for Snowflake

The most important story of 2026 is the convergence of data, AI, business context, and governance.

Snowflake’s platform direction increasingly connects:

- **Data foundations** — structured, semi-structured, open, and streaming data
- **Business context** — semantic views, metadata, dashboards, and governed definitions
- **AI capabilities** — models, functions, agents, and multimodal processing
- **Execution** — tools, workflows, applications, and agent actions
- **Control** — permissions, policies, observability, and consumption management

This convergence creates new opportunities, but also raises the bar for enterprise architecture. Organizations need to design for trusted context, least-privilege access, evaluation, agent observability, and cost attribution from the beginning—not after AI workloads reach production.

---


# SSVI Year in Review: Five Platform Shifts

## 1. AI is moving from answers to execution

The year’s clearest direction is the move from conversational AI toward agents that can work across data, context, tools, and business workflows. CoCo is positioned for data-team work; CoWork for knowledge workers; Cortex Agents provide application-oriented agent capabilities; and the Cortex AI Gateway adds a governed route to external tools and MCP integrations.

The November Expedition announcement described recurring automations, background bots, shared skills, role-aware profiles, memory, and experiences embedded in Slack, spreadsheets, and mobile workflows. Some of these were GA, others public or private preview, and bots were described as private preview soon—so the headline direction should not be mistaken for a uniform GA product bundle. [Snowflake Expedition 2026 announcement](https://www.snowflake.com/en/news/press-releases/expedition-2026-coco-cowork/)

**SSVI perspective:** The unit of AI adoption is no longer just a prompt or model. It is an operational workflow with an owner, permissions, business context, evaluation, traceability, and a cost envelope.

## 2. Business context becomes a platform asset

Semantic views, semantic-view composition, context features, catalog metadata, and business definitions all point toward making enterprise meaning reusable instead of reconstructing it inside every dashboard, prompt, and agent.

Composable semantic views entered preview in December. They can import logical tables, relationships, facts, dimensions, and metrics from other semantic views, allowing shared definitions to be authored once and reused. [Composable semantic views](https://docs.snowflake.com/en/release-notes/2026/other/2026-12-11-semantic-views-composability-preview)

**SSVI perspective:** Treat semantic models as governed data products. Version them, test them, document ownership, and define how changes propagate to dependent agents and reports.

## 3. Governance is being brought closer to the AI workflow

The year’s governance story includes tag-based protection policies, tokenization policies, AI-assisted sensitive-data classification, tool governance through Cortex AI Gateway, and caller’s-rights semantic views.

Caller’s-rights semantic views entered preview in December. They preserve the semantic model but authorize access to underlying tables and functions as the querying role; masking and row-access policies continue to apply in either rights mode. [Caller’s-rights semantic views](https://docs.snowflake.com/en/user-guide/views-semantic/callers-rights)

**SSVI perspective:** Governance must be tested at the point where the agent or semantic layer executes—not only at the source table or user interface. The key question is whether a convenience layer widens access unintentionally.

## 4. Performance improvements increasingly shift work across the lifecycle

Materialized virtual columns, automatic clustering key selection, Dynamic Table improvements, and ongoing query-engine enhancements reflect a range of performance levers: compute at write time, optimize storage organization, improve refresh patterns, and reduce repeated query work.

Materialized virtual columns became GA on December 11. They store expression results when rows are written, allowing queries to read stored values and use their statistics for pruning; the trade-off should be measured against write and storage overhead. [Materialized virtual columns](https://docs.snowflake.com/en/release-notes/2026/other/2026-12-11-materialized-virtual-columns)

**SSVI perspective:** Performance engineering is a workload-level decision. Benchmark the full lifecycle—ingest, refresh, query, storage, and maintenance—rather than comparing only one query’s runtime.

## 5. Consumption governance is becoming operational

Quota controls, anomaly monitoring, notification integrations, tagging, deployment-level cost attribution, and AI model routing help move cost governance from retrospective dashboards toward preventive controls and attribution.

**SSVI perspective:** Cost governance should answer four questions: who or what consumed credits, which business outcome it served, what guardrail applied, and what action follows an anomaly? A spend chart alone is not a governance operating model.

---

# Architecture & Design Decisions: SSVI Field Guide

## A. Design a governed AI path

A production agent architecture should make the following layers explicit:

1. **Data foundation:** curated and quality-checked tables, external/open data where appropriate, lineage and freshness signals.
2. **Business context:** semantic views, approved definitions, metadata, domain instructions, and trusted examples.
3. **Agent reasoning:** model selection, prompt/skill design, retrieval strategy, evaluation cases, and fallback behavior.
4. **Tool execution:** narrowly scoped functions, MCP servers, integrations, and explicit write/action boundaries.
5. **Identity and policy:** user or service identity, role inheritance, data policies, tool-level grants, and approval rules.
6. **Observability:** trace, input/output references, tool calls, latency, failures, quality signals, and consumption.
7. **Lifecycle:** source control, test environments, promotion controls, rollback, and periodic re-evaluation.

Do not treat these as a Snowflake-specific checklist alone; they are SSVI implementation recommendations derived from the product direction and general enterprise architecture practice.

## B. Choose semantic-view rights deliberately

| Model | Benefit | Risk / design consideration |
|---|---|---|
| Owner’s rights (default) | Consumers can use a curated semantic view without direct privileges on every base table | The view owner’s privileges determine underlying access; verify it does not expose more than intended |
| Caller’s rights (preview in Dec. 2026) | The caller must have access to underlying objects; reduces privilege widening through the semantic layer | More role grants and testing complexity; consumers may see different results based on their object access |

Snowflake documents that data-level masking and row-access policies remain enforced in both modes. [Official documentation](https://docs.snowflake.com/en/user-guide/views-semantic/callers-rights)

## C. Reuse business definitions with composable semantic views

Composable semantic views enable a shared base layer for entities such as customer, account, product, calendar, or geography, with domain-specific views importing selected definitions and adding local metrics. The feature was in preview at the editorial cut-off.

Implementation guardrails:
- establish an owner and change process for shared definitions;
- avoid circular imports;
- review dependencies when source definitions change;
- test downstream semantic views and agent answers after changes;
- select only the facts, dimensions, and metrics each consumer needs.

[Snowflake documentation](https://docs.snowflake.com/en/user-guide/views-semantic/composable-semantic-views)

## D. Evaluate materialization by total cost

Materialized virtual columns can trade write-time work and storage for faster reads and better pruning. Test:
- expression cost and frequency;
- read-to-write ratio;
- incremental ingestion and historical file behavior;
- storage impact;
- query performance and credit consumption;
- whether existing workload optimization already addresses the bottleneck.

Do not assume a materialized expression is automatically cheaper for every table or workload.

## E. Treat open data and interoperability as architecture choices

Developments around Iceberg, Delta Direct tables, OneLake, data sharing, and cross-platform integrations broaden the options for where data is stored and how it is consumed. The design question is not simply “can Snowflake read it?” but:
- who owns the source and its lifecycle;
- which engine is authoritative for writes;
- what refresh/consistency model applies;
- where governance and identity are enforced;
- how failure, recovery, and cost are measured;
- whether the integration is GA, preview, or region-limited.

---

# Governance & Security: From Policies to Agent Actions

A mature Snowflake governance design should connect data classification and protection to the actions agents can take.

## Policy building blocks

- **Classification:** discover sensitive data and maintain labels with accountable review.
- **Tag-based policy assignment:** attach policies to governed tags so protection can follow objects as tags are applied.
- **Tokenization:** transform sensitive values during ingestion so originals are not written to the protected table.
- **Row, masking, projection, aggregation, and join controls:** enforce data-level boundaries appropriate to the use case.
- **Identity-aware semantic access:** choose owner’s or caller’s rights based on the exposure model.
- **Tool governance:** manage which MCP servers and tools users and agents may reach, and log tool use.
- **Operational controls:** monitor policy violations, role changes, sensitive-data access, and unexpected agent actions.

December 2026 release notes list tag-based protection policies and tokenization policies as GA, and AI mode for sensitive-data classification as GA. Verify edition, region, and implementation details in the linked release note before rollout. [Snowflake release archive](https://docs.snowflake.com/en/release-notes/all-release-notes)

## Agent security review questions

1. Does the agent act with the end user’s identity, a service identity, or a delegated token?
2. Are read and write tools separated?
3. Is every tool scoped to a minimal role and resource set?
4. Can an agent infer sensitive facts through joins, aggregates, or repeated queries?
5. Are tool arguments and outputs logged without unnecessarily storing sensitive payloads?
6. Is human approval required for external communication, irreversible changes, or high-impact decisions?
7. Can administrators disable an integration or revoke access quickly?
8. Are evaluation cases designed to test policy boundaries and prompt injection?

---

# Performance, Cost & FinOps

## Cost controls should work at three levels

**Prevent:** warehouse sizing and auto-suspend, budgets, quotas, model routing, workload isolation, and explicit action limits.

**Detect:** anomaly monitors, query and task history, tagging, deployment-level attribution, usage dashboards, and alerts.

**Respond:** stop or suspend runaway workloads, adjust limits, route tasks to lower-cost models, investigate regressions, and record corrective actions.

## Measure outcomes, not only credits

A useful operating dashboard should pair:
- credits or dollars consumed;
- workload / team / product owner;
- business purpose and outcome;
- service quality or answer accuracy;
- latency and throughput;
- data freshness and failure rates;
- guardrail breaches and human review rate.

For AI, track cost per evaluated successful task or trusted business outcome—not just cost per token or per query. That metric requires a defined quality bar and a repeatable evaluation set.

## Performance engineering checklist

- Establish a baseline before changing clustering, materialization, refresh mode, or warehouse size.
- Test representative workloads and data distributions.
- Compare credits, wall-clock time, concurrency, freshness, and storage.
- Include ingestion and maintenance cost in the test.
- Document preview dependencies and fallback plans.
- Re-run tests after major data-shape, semantic, or agent changes.

---

# Build, Deploy & Operate: A Practical Enterprise Adoption Sequence

## Phase 1 — Discover and classify
Inventory workloads, data products, user groups, integrations, and business definitions. Classify the proposed agent’s actions as read-only, reversible write, or high-impact write.

## Phase 2 — Build the governed foundation
Define source-of-truth tables, data quality checks, semantic definitions, classification tags, access roles, and approved tool endpoints.

## Phase 3 — Prototype with representative evaluation
Use realistic tasks, positive and negative access cases, expected outputs, and failure cases. Measure accuracy, groundedness, latency, cost, and policy compliance.

## Phase 4 — Engineer the workflow
Separate planning from execution; limit tool permissions; add validation, retries, idempotency, approval gates, and audit history. Make the workflow understandable to operators.

## Phase 5 — Promote through controlled environments
Version code, prompts, skills, semantic definitions, and configuration. Test in DEV, validate in TEST, promote with approvals, and maintain rollback paths. Treat model changes and tool changes as release events.

## Phase 6 — Operate and improve
Monitor run history, tool calls, cost, quality, and incidents. Re-evaluate after data, model, semantic, or policy changes. Review preview features separately from production-supported capabilities.

---

# SSVI Enterprise Readiness Checklist

- [ ] Business owner and technical owner assigned
- [ ] Product lifecycle status and regional availability checked
- [ ] Data sources, freshness, and lineage documented
- [ ] Semantic definitions reviewed and versioned
- [ ] Least-privilege roles and delegated identity tested
- [ ] Sensitive-data policies and tags applied
- [ ] Agent tools allowlisted and scoped
- [ ] Read-only and write actions separated
- [ ] Human approval defined for high-impact actions
- [ ] Prompt-injection and policy-boundary evaluation included
- [ ] Accuracy, latency, and cost baselines established
- [ ] Logs and observability available to operations
- [ ] DEV/TEST/PROD promotion and rollback defined
- [ ] Preview dependencies and exit strategy documented
- [ ] Ongoing owner for model, skills, semantic context, and policy updates

---

# Release Catalogue: 2026 Selected Developments

The accompanying catalogue contains 81 captured entries from the Snowflake 2026 release archive, spanning SQL, performance, data engineering, open data, governance, AI, application development, and cost controls. It is a curated selection, not a claim that every server, client, connector, driver, library, or regional release has been inventoried. Snowflake’s archive distinguishes weekly server releases, feature updates, and client/driver/library/connector releases; readers should use the archive filters for a complete operational change history.


| Date | Change | Status | Area | Short description | Source | SSVI note |
|---|---|---|---|---|---|---|
| 2026-01-12 | Search optimization: structured data types | GA / release feature | SQL & performance | Search optimization extended to structured data types. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-01-19 | Retrieve bind variable values | GA | SQL & developer experience | SQL support to retrieve bind variable values. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-01-26 | Microsoft Fabric OneLake support | GA | Data interoperability | Snowflake added support for Microsoft Fabric OneLake in data loading/unloading workflows. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-02-02 | Owner’s rights contexts: INFORMATION_SCHEMA, SHOW, DESCRIBE | Release update | Extensibility & security | Expanded what owner’s-rights contexts can access and use. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-02-16 | SAML2 federated authentication metadata URL | Release update | Security & identity | SAML2 federated authentication added support for metadata URL. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-02-16 | Tri-Secret Secure for secure share area accounts | Release update | Security & encryption | Tri-Secret Secure extended to secure share area accounts. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-02-23 | Iceberg partitioned writes with hierarchical paths | Preview | Open data & Iceberg | Apache Iceberg tables added preview support for partitioned writes using hierarchical paths. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-03-02 | Apache Iceberg fixed(L) data type support | Release update | Open data & Iceberg | Iceberg tables added support for fixed-length data type. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-03-08 | Business Continuity and Disaster Recovery for listings | Release update | Sharing & continuity | BCDR capabilities expanded to listings. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-03-17 | SnowGit and directory/root stage imports | Release update | Developer platform | Snowflake supports directory, root stage, and SnowGit imports. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-03-22 | Batch Cortex Search | Preview | Cortex AI & search | Batch processing capability for Cortex Search introduced in preview. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-04-03 | CHECK constraints for standard tables | GA | SQL & data quality | CHECK constraints became available for standard tables. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-04-03 | Dynamic table refresh boundaries | Release update | Data engineering | New refresh boundary capabilities for Dynamic Tables. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-04-20 | Schema-level data metric functions | GA | Governance & data quality | Schema-level data metric functions reached GA. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-04-20 | Dynamic Tables: expanded outer join support | Release update | Data engineering | Dynamic Tables expanded supported outer join patterns. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-04-24 | Programmatic access token role restrictions | Release update | Security & identity | Programmatic access tokens gained role restrictions and blocked-role controls. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-04-24 | COUNT DISTINCT in window functions | GA | SQL & analytics | COUNT with DISTINCT support in window functions reached GA. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-05-04 | Apply data quality checks by group | GA | Governance & data quality | Data quality checks can be applied by group. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-05-08 | Openflow BYOC per-runtime cost attribution | Release update | Data integration & cost | Account Usage views gained per-runtime cost attribution for Openflow BYOC. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-05-15 | Procedure-scoped temporary table syntax | Release update | SQL & developer experience | Stored procedures gained new syntax for procedure-scoped temporary tables. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-05-22 | Virtual columns | GA | SQL & performance | Virtual columns reached GA. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-06-06 | ICEBERG_MERGE_ON_READ_BEHAVIOR parameter | GA | Open data & Iceberg | New parameter controls merge-on-read behavior for Apache Iceberg tables. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-06-12 | Data metric function FILTER clause | GA | Governance & data quality | FILTER clause for data metric functions reached GA. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-06-20 | Dynamic Tables on Delta Direct tables | GA | Data engineering & open data | Dynamic Tables supported on Delta Direct tables. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-06-20 | Insert-only streams on Delta Direct tables | GA | Data engineering & open data | Insert-only streams supported on Delta Direct tables. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-07-09 | Per-user quotas | Preview | Cost management | Per-user quota controls introduced in preview. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-07-09 | Semantic view materializations | Public Preview | Semantic layer & AI | Semantic view materializations introduced in public preview. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-07-17 | UUID and DECFLOAT in VARIANT and structured types | Release update | SQL & data types | VARIANT and structured types added support for UUID and DECFLOAT values. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-07-17 | Java 21 support for Snowpark | Preview | Developer platform | Java 21 support for Snowpark introduced in preview. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-07-24 | Notification integrations for cost anomaly alerts | GA | Cost management & observability | Cost anomaly alert notification integrations reached GA. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-08-02 | CREATE OR ALTER DYNAMIC TABLE | GA | Data engineering & DevOps | CREATE OR ALTER support for Dynamic Tables reached GA. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-08-15 | Per-user quotas | GA | Cost management | Per-user quota controls reached GA. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-08-15 | Cost anomaly monitors | Preview | Cost management & observability | Cost anomaly monitors introduced in preview. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-09-05 | PERIOD data type | GA | SQL & data types | PERIOD data type reached GA. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-09-24 | ACCOUNT_USAGE.STREAMS view | Release update | Observability & metadata | New ACCOUNT_USAGE.STREAMS view added to account usage metadata. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-10-03 | Schema-level data metric functions exclude transient tables | Release update | Governance & data quality | Schema-level data metric functions added an option to exclude transient tables. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-10-17 | IPADDRESS data type | Preview | SQL & data types | IPADDRESS data type introduced in preview. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-10-31 | IPADDRESS data type | GA | SQL & data types | IPADDRESS data type reached GA. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-10-31 | CoCo Admin in Snowsight | Preview | AI developer platform & administration | CoCo administration experience introduced in Snowsight preview. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-11-11 | Override per-user quota limits for specific users | GA | Cost management | Administrators can override per-user quota limits for selected users. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-11-18 | Cortex Agent SDK | GA | AI agents & developer platform | Cortex Agent SDK reached GA. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-11-18 | Retrieve Cortex Search | GA | Cortex AI & search | Retrieve Cortex Search capability reached GA. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-11-18 | Spark Monitoring UI | GA | Data engineering & observability | Spark Monitoring UI reached GA. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-11-18 | Schema detection and evolution for structured types | GA | Data engineering & data types | Schema detection and evolution for structured types reached GA. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-11-19 | AI Governance | Preview | AI governance & security | AI Governance entered preview. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-11-19 | Code Bundles | GA | Developer platform & deployment | Code Bundles reached GA. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-11-20 | AI_COMPLETE supports Twelve Labs Pegasus 1.5 | GA | Multimodal AI | AI_COMPLETE added Twelve Labs Pegasus 1.5 support at GA. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-11-20 | AI_EXTRACT accuracy improvements | Preview | Document AI | AI_EXTRACT accuracy improvements introduced in preview before GA in December. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-11-20 | AUTO refresh mode resolves to ADAPTIVE for Dynamic Tables | Release update | Data engineering | AUTO refresh mode for Dynamic Tables resolves to ADAPTIVE. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-11-20 | DELETING WHERE in SQL and Dynamic Tables | Release update | SQL & data engineering | Selective data replacement simplified with DELETING WHERE in SQL and custom incrementalization for Dynamic Tables. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-11-20 | Postgres access roles for token authentication | GA | Snowflake Postgres & security | Postgres access roles for token authentication reached GA. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-11-20 | Container runtime for Streamlit apps in Native Apps | GA | Applications & developer platform | Container runtime for Streamlit apps in Snowflake Native Apps reached GA. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-11-23 | Multiple tag-based row access policies | Preview | Governance & security | Support for multiple tag-based row access policies entered preview. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-11-24 | Inline DCM | Preview | Developer platform & deployment | Inline DCM entered preview. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-11-25 | Native Apps with containers support FedRAMP on Azure | GA | Applications & regulated cloud | Snowflake Native Apps with containers gained FedRAMP support on Azure. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-11-26 | Map charts in Workspaces | Preview | Analytics & visualization | Map charts in Workspaces introduced in preview. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-11-30 | Orphan file deletion for Snowflake-managed Iceberg tables | Preview | Open data & Iceberg | Orphan file deletion for Snowflake-managed Apache Iceberg tables introduced in preview. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-12-01 | Temporary role grants to users | GA | Security & identity | Time-limited temporary role grants reached GA. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-12-03 | Semantic View Autopilot imports Looker explores | Preview | Semantic layer & BI interoperability | Import Looker explores from Horizon Catalog connectors introduced in preview. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-12-03 | Data Movement Policy Events scanner in Trust Center | GA | Governance & security | Trust Center scanner detects users who ran data movement operations that violated data movement policies. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-12-03 | Declarative AI function management in DCM Projects | GA | AI developer platform & deployment | DEFINE AI FUNCTION in DCM Projects enables declarative management of user-defined AI functions. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-12-04 | Optima Clustering automatic clustering key selection | GA | Performance & optimization | Automatic clustering key selection reached GA. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-12-04 | Faster SCD Type 2 pipelines with Dynamic Tables | Release update | Data engineering & performance | Dynamic Table improvements accelerate supported SCD Type 2 pipeline patterns. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-12-04 | Snowflake App Runtime in Native Apps | Preview | Applications & developer platform | Providers can package a serverless Snowflake App Runtime app as a Native App default UI. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-12-07 | AI mode for sensitive data classification | GA | Governance & security | AI mode for sensitive data classification reached GA, with AWS and Azure model support noted in release. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-12-08 | Cortex Agents for Slack | Preview | AI agents & integrations | Cortex Agents for Slack entered preview. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-12-08 | Tools for Cortex AI Gateway | GA; client integrations Preview | AI agents & tool governance | MCP-based business tools integration reached GA; integrations with CoCo and Cortex Agents including CoWork are preview. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-12-08 | Snowpark Container Services GPU_R4K | GA | AI infrastructure & compute | New GPU_R4K instance family reached GA on AWS for model serving, inference, fine-tuning, and embeddings. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-12-09 | Cortex Sense | Preview | Enterprise context & AI | Cortex Sense introduced a context layer drawing on semantic views, query history, dbt models, dashboards, and documentation. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-12-09 | Join policies | GA | Governance & security | Join policies reached GA. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-12-09 | Openflow deployment tagging and tag-based budgets | GA | Data integration & cost | Openflow deployments gained tagging and tag-based budget capabilities. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-12-10 | AI_EXTRACT accuracy improvements | GA | Document AI | November preview accuracy improvements became generally available. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-12-10 | Tag-based data protection policies | GA | Governance & security | Tag-based aggregation, row access, projection, and join policy support reached GA. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-12-10 | Tokenization policies | GA | Governance & security | Tokenization during ingestion can keep original sensitive values out of protected tables. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-12-11 | Materialized virtual columns | GA | SQL & performance | Expression values are stored when rows are written so queries can read materialized results. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-12-11 | Composable semantic views | Preview | Semantic layer & AI | Semantic views can import logical tables, relationships, facts, dimensions, and metrics from other semantic views. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-12-11 | Caller’s-rights semantic views | Preview | Semantic layer & security | Semantic views can authorize access to underlying tables and functions as the querying role. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-12-11 | Implicit user memory in Snowflake CoWork | Preview | AI agents & personalization | CoWork agents can learn durable user preferences and context from conversations, with private user memories. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-12-14 | Embedding Streamlit in Snowflake apps over private connectivity | GA | Applications & private connectivity | Streamlit apps can be embedded in external pages using private endpoints. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-12-14 | Adaptive RSS in Snowflake CoCo | Preview | AI developer platform | Adaptive RSS entered preview in CoCo Snowsight; support in CoCo mode, Desktop, and CLI was listed as coming soon. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |
| 2026-12-15 | DeepSeek V4.1 Flash 1214 model | Preview | Cortex model ecosystem | Model added to Cortex Inference public preview. | [Release archive](https://docs.snowflake.com/en/release-notes/new-features-2026) | Review implementation fit, lifecycle status, and regional availability before adoption. |

---

# December 2026: Late-Year Signals

December’s final releases reinforce several yearbook themes:

- **Agent governance and execution:** Tools for Cortex AI Gateway reached GA while integrations with CoCo and Cortex Agents, including CoWork, were in preview. The announcement describes MCP tool access controls and administrator governance. [Release note](https://docs.snowflake.com/en/release-notes/all-release-notes)
- **Semantic layer reuse and access:** Composable semantic views and caller’s-rights semantic views entered preview, creating new design options for reusable business definitions and underlying data authorization. [Composable views](https://docs.snowflake.com/en/user-guide/views-semantic/composable-semantic-views) · [Caller’s rights](https://docs.snowflake.com/en/user-guide/views-semantic/callers-rights)
- **Query optimization:** Materialized virtual columns became GA, shifting expression computation toward write time and making stored values/statistics available to queries. [Release note](https://docs.snowflake.com/en/release-notes/2026/other/2026-12-11-materialized-virtual-columns)
- **Data protection:** Tag-based data protection policies and tokenization policies reached GA; AI mode for sensitive-data classification also reached GA. [Release archive](https://docs.snowflake.com/en/release-notes/all-release-notes)
- **Agent experience:** CoCo/CoWork announcements emphasize recurring automations, memory, profiles, sharing, and working across everyday tools—but the announcement spans multiple lifecycle states, which should be checked feature by feature. [Expedition announcement](https://www.snowflake.com/en/news/press-releases/expedition-2026-coco-cowork/)

---

# Sources & Editorial Method

## Primary sources
- [Snowflake All Release Notes](https://docs.snowflake.com/en/release-notes/all-release-notes)
- [Snowflake 2026 server releases and feature updates](https://docs.snowflake.com/en/release-notes/new-features-2026)
- [Snowflake 2026 feature releases](https://docs.snowflake.com/en/release-notes/feature-releases-2026)
- [Snowflake Expedition 2026: CoCo and CoWork](https://www.snowflake.com/en/news/press-releases/expedition-2026-coco-cowork/)
- [Caller’s-rights semantic views](https://docs.snowflake.com/en/user-guide/views-semantic/callers-rights)
- [Composable semantic views](https://docs.snowflake.com/en/user-guide/views-semantic/composable-semantic-views)
- [Materialized virtual columns](https://docs.snowflake.com/en/release-notes/2026/other/2026-12-11-materialized-virtual-columns)

## Editorial method
This yearbook combines selected release-note summaries with SSVI’s architecture and enterprise implementation commentary. Product statements are attributed to Snowflake documentation or announcements. SSVI perspectives, checklists, and design recommendations are editorial interpretation and should be validated against each organization’s requirements.

## Scope and accuracy statement
**Editorial cut-off: 25 December 2026.** This edition is a substantial curated yearbook and selected release catalogue. It is not an exhaustive line-by-line audit of every Snowflake server release, client, driver, connector, library, account-specific rollout, or regional availability. Product status can change after publication. Confirm current status and applicable cloud, region, edition, and account constraints in official Snowflake documentation before implementation.

## Publication and disclaimer
Snowflake Yearbook 2026 is an independent publication authored and published by Snowflake Simplified (SSVI). Snowflake and its product names are referenced for descriptive and educational purposes. This publication is not affiliated with, endorsed by, or officially published by Snowflake Inc.

**Publisher:** Snowflake Simplified (SSVI)  
**Edition:** 2026  
**Editorial cut-off:** 25 December 2026  
**Primary source archive:** [Snowflake All Release Notes](https://docs.snowflake.com/en/release-notes/all-release-notes)

*Snowflake Yearbook 2026 · An independent publication by Snowflake Simplified (SSVI) · Not affiliated with or endorsed by Snowflake Inc.*
