# Snowflake Yearbook 2026
## The Annual Record of Snowflake’s Data, AI & Platform Evolution

**An independent publication by Snowflake Simplified (SSVI)**  
**Edition:** 2026 | **Editorial cut-off:** 25 December 2026

> One year. One platform. The innovations, releases, and shifts shaping Snowflake.

---

## About this yearbook

Snowflake Yearbook 2026 is an independently researched annual reference to selected developments across Snowflake’s data, AI, engineering, governance, and application platform.

It is written for data architects, engineers, developers, platform owners, and technology leaders who want a concise record of what changed—and why it matters.

## The Snowflake Simplified (SSVI) lens

SSVI’s goal is to make complex Snowflake developments easier to understand and apply. This Yearbook therefore looks beyond release headlines through six practical lenses:

1. **Simplify:** Explain the capability and the problem it addresses in clear language.
2. **Architecture & decisions:** Identify design implications, dependencies, and choices teams may need to reconsider.
3. **Enterprise patterns:** Connect features to realistic platform and delivery patterns.
4. **Govern & secure:** Consider identity, access, data protection, AI controls, and operational trust.
5. **Build, optimise & operate:** Explore development lifecycle, performance, cost, reliability, and production readiness.
6. **SSVI perspective:** Offer independent interpretation, trade-offs, and practical questions—distinct from Snowflake’s own product statements.

The chapters and catalogue are organised around Snowflake product developments; these SSVI lenses shape how those developments are explained and assessed. The Yearbook is an independent publication and is not endorsed by Snowflake.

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

# Publication and Disclaimer

**Snowflake Yearbook 2026** is an independent publication authored and published by **Snowflake Simplified (SSVI)**.

Snowflake and its product names are referenced for descriptive and educational purposes. This publication is not affiliated with, endorsed by, or officially published by Snowflake Inc.

The entries are curated summaries of public information. Product status, availability, supported regions, and service behavior may change. Readers should consult the linked Snowflake documentation before making implementation or purchasing decisions.

**Publisher:** Snowflake Simplified (SSVI)  
**Edition:** 2026  
**Editorial cut-off:** 25 December 2026  
**Primary source archive:** [Snowflake All Release Notes](https://docs.snowflake.com/en/release-notes/all-release-notes)

---

## Editorial quality note

This manuscript is a selected, source-linked yearbook draft. It is not a line-by-line inventory of every 2026 release. Before marketing it as a complete annual catalogue, expand the month-by-month index from Snowflake’s full release archive and verify each entry’s release date, status, and cloud/region availability.
