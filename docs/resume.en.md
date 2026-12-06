# Denis Kharchenko — Senior Forward Deployed AI Engineer

I'm a hands-on engineer with 15+ years in enterprise software and 6+ years embedded in client teams. At GZ DKH, I built ClickHouse analytics for a marketplace's AI assistant and piloted two agents for grow-container operators. As Xnata's founder and sole engineer, I built a multi-tenant commerce platform and its MCP gateway.

[itprodavets@gmail.com](mailto:itprodavets@gmail.com) · [WhatsApp](https://wa.me/85291534925) · [LinkedIn](https://www.linkedin.com/in/denis-kharchenko-dotnet-golang-ai/) · [GitHub](https://github.com/itprodavets) · [Telegram](https://t.me/itprodavets) · [Reddit](https://www.reddit.com/user/itprodavets/)

- **LLM & agents:** Azure OpenAI, OpenAI, Claude API, Qwen, DeepSeek, Llama, Ollama, Semantic Kernel, MCP
- **RAG & data:** Qdrant, PostgreSQL, TimescaleDB, ClickHouse, Redis
- **Evals & observability:** OpenEvals, Langfuse, OpenTelemetry, Prometheus/Grafana
- **Languages:** C#, Python, TypeScript, Go
- **Integrations:** REST, gRPC, RabbitMQ, Facebook/Instagram and Shopify APIs, Telnyx, SendGrid, MQTT, Modbus RS-485
- **Delivery:** Docker, Kubernetes, Terraform, GitLab CI, Vault, AWS, Next.js, React

## Commercial Experience

### GZ DKH Innovation Technology

*Production systems for enterprise clients in e-commerce, marketing, IoT and industrial automation. [Client projects](./projects.en.md#gz-dkh)*

#### Lead Forward Deployed AI Engineer | Sep 2024 – Present

- **eCommerce · AI assistant:** Linked inbound inquiries to assistant activity in ClickHouse and built web reports for marketing and management. The RAG assistant runs on local open-weight models and handles about 70% of inquiries without handoff to an operator. [Assistant case](./projects.en.md#gz-dkh-ecommerce-assistant)
- **eCommerce · Marketing platform:** Added AI chat and voice input for building customer segments, moved segments into a dedicated service with incremental recalculation, and load-tested messaging at 5–20× normal volume. [Marketing platform case](./projects.en.md#gz-dkh-marketing-platform)
- **Empire of Bloom (2025):** Built and piloted two agents for grow-container operators. One applies device settings with operator approval and hard limits. The other diagnoses failures and drafts incident reports. Devices are controlled through MQTT and Modbus RS-485. [AI agents case](./projects.en.md#empire-of-bloom-ai-agents)

**Stack:** C#, .NET 10, Python, Semantic Kernel, Azure OpenAI, Claude API, open-weight LLMs, Qdrant, OpenEvals, Langfuse, ClickHouse, MQTT, Kubernetes

#### Technical Lead | Sep 2023 – Sep 2024

- **eCommerce · Channel integrations:** Led 12 people (6 developers, 2 analysts, 4 QA engineers) connecting the marketplace to global marketplaces and social networks, including Facebook, Instagram and Shopify, for catalog feeds, ads, orders and stock. Designed a unified catalog model with per-channel adapters, a RabbitMQ queue for API limits and scheduled stock reconciliation. [Integrations case](./projects.en.md#gz-dkh-ecommerce-integrations)

**Stack:** C#, .NET, PostgreSQL, RabbitMQ, Redis, Facebook/Instagram and Shopify APIs, Kubernetes

#### Senior Full-Stack Engineer | Sep 2019 – Sep 2023

- **Empire of Bloom** (2022–2023): Built the Go fleet tracking backend for real-time container telemetry and led the team on a separate .NET service for remote diagnostics, failure alerts and over-the-air firmware updates. [Architecture case](./projects.en.md#empire-of-bloom-technical-lead)
- **eCommerce catalog** (from 2019): Added SKU variants and bundles and split packaging into its own service.
- **Telecom / electronics multinational** (2019–2022): Production line monitoring, an ERP-connected dealer portal and a platform for campaign planning and conversion tracking.

**Stack:** C#, .NET, Go, FreeRTOS (C/C++), PostgreSQL, TimescaleDB, RabbitMQ, MQTT, Vue, Kubernetes

---

### Xnata — Multi-tenant Commerce and Content Platform

*My SaaS platform for commerce and content sites. [Projects](./projects.en.md#personal-projects)*

#### Founder | Feb 2025 – Present

- **Product and paid pilots:** Designed and built the platform as its sole engineer. Running paid pilots with two B2B clients: a tea business, with the [tea.community](https://tea.community) encyclopedia and the [tea.express](https://tea.express) store on one Liquid storefront runtime (about 1,000 items), and a fabrics and tailoring business (10,000+ items, in testing).
- **AI access:** MCP gateway with typed tools for catalogs, storefronts, orders and search, scoped to the caller's permissions and tenant data. I use it with agents to fill catalogs and set up storefronts. Semantic search and assistant answers are evaluated with OpenEvals and traced in Langfuse.
- **Storefront engine:** Optimized the C# Liquid engine's data queries, including removing redundant product calls, and made theme saves conflict-safe with revision checks in .NET/PostgreSQL and a conflict dialog in React. [Performance case](./projects.en.md#xnata-storefront-performance) · [Editor case](./projects.en.md#xnata-storefront-editor)
- **AI-assisted delivery:** Codex across repositories with versioned rules and hooks, agent orchestration in Python and the Claude API, and GitLab CI checks before merge. [Codex workflow](./projects.en.md#xnata-codex-workflow)
- **AI search discovery:** Audited crawler access to the tea sites; after the fixes the pages are indexed, and citations in AI answers are being tracked. [Case study](./projects.en.md#xnata-tea-ai-search)

**Stack:** C#, .NET 10, Python, PostgreSQL, RabbitMQ, MCP, Qdrant, Claude API, OpenEvals, Langfuse, Next.js, Docker

---

### PPC Entourage · Contract

*SaaS for Amazon sellers; short contract alongside primary employment. [Projects](./projects.en.md#ppc-entourage)*

#### Software Engineer | Sep 2021 – Dec 2021

In a two-person team, profiled Node.js, PostgreSQL and AWS to diagnose slow dashboards and Amazon Ads sync. Added caching and batched API calls, reduced React re-renders and downsized AWS instances.

**Stack:** React, Node.js, PostgreSQL, AWS (EC2, RDS, Lambda, S3)

---

### Blueberry Consultants Ltd · Contract

*UK software consultancy; short remote contract in a team of 2–4 engineers. [Projects](./projects.en.md#blueberry)*

#### Senior Full-Stack Engineer | Dec 2019 – Feb 2020

- **Remedi:** Built monthly repeat medicine ordering for care homes, with orders sent to the partner pharmacy over a REST API, plus medication records and inspection reports.
- **GEMS:** Implemented résumé parsing into candidate records with our own and an external parser, PDF conversion, and GDPR retention and erasure.

**Stack:** C#, ASP.NET Core, Angular, TypeScript, MS SQL Server, MySQL

---

### KPMG

*Tax reporting and BEPS compliance software. [Projects](./projects.en.md#kpmg)*

#### Technical Lead | May 2018 – Sep 2019

Led Smart Tax Solution development and code reviews, and migrated the codebase from .NET Framework to .NET Core.

#### Senior Full-Stack Engineer | May 2017 – May 2018

Designed workflows and REST/OData APIs for the BEPS Automation Tool, which automated tax notifications and reporting.

---

### Dom PK LLC

*Government information systems for Russian ministries: health, education and energy. [Projects](./projects.en.md#dom-pk)*

#### Technical Lead | Apr 2016 – Apr 2017

Led data architecture, APIs and D3.js dashboards for the Ministry of Health blood donation system and a government indicators dashboard.

#### Senior Full-Stack Engineer | Apr 2015 – Apr 2016

Built APIs and portals for national exam processing, industry events and the energy balancing market, including CryptoPro digital signatures.

---

### Earlier Experience

- **European Media Group** · Full-Stack Engineer · Jul 2013 – Apr 2015 — budget planning web app, broadcast statistics and helpdesk tools. [Projects](./projects.en.md#emg)
- **DEPO Computers** · Engineer · Mar 2013 – Jun 2013 — T-SQL and OLAP reporting.
- **Himoil LLC** · Software Engineer · Nov 2008 – Feb 2013 — moved from systems administration into development and built an internal automation system. [Projects](./projects.en.md#himoil)
- **Profit-K LLC** · PC Operator · May 2008 – Nov 2008 — website and SMS gateway support.

## Education

**[Academy of Marketing and Social Information Technologies (IMSIT)](https://imsit.ru/)**, Krasnodar — Specialist Degree (Engineer), 2013 · Higher Education

**[Krasnodar College of Management, Informatization and Service](https://ktyis.ru/)**, Krasnodar — Technician, 2009 · Secondary Vocational Education

## Languages

Russian (Native) · English (B2) · Chinese (HSK4)
