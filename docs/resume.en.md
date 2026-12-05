# Denis Kharchenko — Senior Forward Deployed AI Engineer

I'm a hands-on engineer who builds AI systems inside client operations and takes them to production. I have 15+ years in enterprise software, the last 6+ within client teams. On a cross-border marketplace, I built the RAG layer for customer-service bots that resolve about 70% of inquiries on locally hosted open-weight models, after leading a 12-person team that integrated the marketplace with global marketplaces and social networks. For Empire of Bloom, I built AI agents that turn growing hypotheses into device settings, applied only after operator approval and over unstable mobile links. As Xnata's founder and sole engineer, I built a multi-tenant commerce platform with an MCP gateway that keeps agent actions within the caller's permissions.

[itprodavets@gmail.com](mailto:itprodavets@gmail.com) · [WhatsApp](https://wa.me/85291534925) · [LinkedIn](https://www.linkedin.com/in/denis-kharchenko-dotnet-golang-ai/) · [GitHub](https://github.com/itprodavets) · [Telegram](https://t.me/itprodavets) · [Reddit](https://www.reddit.com/user/itprodavets/)

- **LLM & agents:** Azure OpenAI, OpenAI, Claude API, AWS Bedrock, open-weight models (Qwen, DeepSeek, Llama), Ollama, Semantic Kernel, MCP, tool use with human approval
- **RAG & data:** Qdrant, embeddings, PostgreSQL, TimescaleDB, ClickHouse, Redis
- **Evals & observability:** OpenEvals, Langfuse, OpenTelemetry, Prometheus/Grafana
- **Languages:** C#, Python, TypeScript, Go
- **Integrations:** REST, gRPC, RabbitMQ, Facebook/Instagram Graph and Marketing APIs, Shopify Admin API, Telnyx, SendGrid, MQTT, Modbus RS-485
- **Delivery:** Docker, Kubernetes, Terraform, GitLab CI, Vault, AWS RDS, Next.js, React

## Commercial Experience

### GZ DKH Innovation Technology

*Production systems for enterprise clients in e-commerce, marketing, IoT and industrial automation. [Client projects](./projects.en.md#gz-dkh)*

#### Lead Forward Deployed AI Engineer | Sep 2024 – Present

- **Empire of Bloom (2025):** Built two AI agents for grow-container operators in six months. One turns a growing hypothesis such as "extend the light day by 20%" into device settings that run only after operator confirmation and within hard limits. The other explains failures from documentation, maintenance logs and telemetry and drafts an incident report. Device commands reach containers over unstable mobile links through MQTT and on-board Modbus RS-485 clients. I tested the agents against a dataset of field failures and piloted them on experimental containers. [AI agents case](./projects.en.md#empire-of-bloom-ai-agents)
- **eCommerce · AI assistant:** Built the RAG layer over the product catalog for chat and messenger bots that answer questions about products, orders, delivery and promotions on a cross-border marketplace. The assistant resolves about 70% of customer inquiries and hands the rest to a human operator. It runs on locally hosted open-weight models (Qwen, DeepSeek, Llama) to keep costs down, and I track its volume and token usage in ClickHouse for web reports to marketers and management. [Assistant case](./projects.en.md#gz-dkh-ecommerce-assistant)
- **eCommerce · Marketing platform:** Added an AI chat and voice input for building customer segments and shadow-tested the recommender. Moved segments into a dedicated service with incremental recalculation, onboarded about 100 brand SMS sites and 50 iOS/Android push setups, and prepared messaging for peaks with batching and autoscaling: load tests ran at 5–20× normal volume, and real peaks reached 4×. [Marketing platform case](./projects.en.md#gz-dkh-marketing-platform)

**Stack:** C#, .NET 10, Python, Semantic Kernel, Azure OpenAI, Claude API, AWS Bedrock, open-weight models (Qwen, DeepSeek, Llama), Qdrant, OpenEvals, Langfuse, PostgreSQL, ClickHouse, RabbitMQ, Redis, MQTT, Modbus, Kubernetes, Terraform

#### Technical Lead | Sep 2023 – Sep 2024

- **eCommerce · Channel integrations:** Led a team of 6 developers, 2 analysts and 4 QA engineers connecting a cross-border marketplace to global marketplaces and social networks, including Facebook, Instagram and Shopify. Synced catalog feeds, ads, orders and stock through each platform's SDK. Designed a unified catalog model with an adapter per channel and API version, queued requests in RabbitMQ to stay within API limits and reconciled stock on a schedule. [Integrations case](./projects.en.md#gz-dkh-ecommerce-integrations)

**Stack:** C#, .NET, PostgreSQL, RabbitMQ, Redis, Facebook/Instagram Graph and Marketing APIs, Shopify Admin API, Docker, Kubernetes, GitLab CI

#### Senior Full-Stack Engineer | Sep 2019 – Sep 2023

- **eCommerce catalog** (from 2019): Extended the product catalog with SKU variants and bundles across materials and other attributes. Split packaging into a separate service so another team could build a packaging generator on it.
- **Production Line Monitor** (2019–2020): Developed monitoring features that showed equipment effectiveness, downtime and production yield in real time.
- **Dealer Portal** (2020–2021): Developed an ERP-connected portal where dealers could place orders, track shipments and access marketing materials.
- **Marketing Campaign Manager** (2021–2022): Worked on a platform that let marketers plan campaigns, segment audiences and track conversions in real time.
- **Empire of Bloom** (2022–2023): Built the Go fleet tracking backend for real-time container telemetry, which operators used for route views and fleet reports. Led the team on a dedicated .NET service for remote diagnostics, critical failure alerts and over-the-air firmware updates for containers running FreeRTOS. [Architecture case](./projects.en.md#empire-of-bloom-technical-lead)

**Stack:** C#, .NET, Go, FreeRTOS (C/C++), PostgreSQL, TimescaleDB, RabbitMQ, MQTT, Vue, Kubernetes, Terraform, Prometheus/Grafana

---

### Xnata — Multi-tenant Commerce and Content Platform

*My SaaS platform for commerce and content sites, built with .NET services, gateways, user interfaces, workers and plugins. [Projects](./projects.en.md#personal-projects)*

#### Founder | Feb 2025 – Present

- **Product and paid pilots:** Designed and built Xnata as its sole engineer and run paid pilots with two B2B clients. For a tea business, co-launched with a tea-industry partner, built the [tea.community](https://tea.community) encyclopedia and the [tea.express](https://tea.express) store on one storefront runtime and Liquid theme, with separate catalogs, branding and customer workflows (about 1,000 items). For a fabrics and tailoring business, built a storefront with a catalog of 10,000+ items, now in testing. I develop the platform from their feedback.
- **Storefront performance:** Optimized how the C# Liquid engine queries data to render storefronts and their sections. Traced redundant product-detail calls to missing gallery data in catalog responses, changed the catalog API and the renderer, rolled out the services in sequence and verified the result on live storefronts. [Storefront performance case](./projects.en.md#xnata-storefront-performance)
- **Storefront editor:** Protected theme files from stale saves with revision checks in .NET/PostgreSQL and conflict handling in React. Editors can load the latest version or keep their changes in a separate draft. [Editor case](./projects.en.md#xnata-storefront-editor)
- **AI access:** Built an MCP gateway with typed tools for catalogs, storefronts, orders and search, scoped to the caller's permissions and tenant data. I use it with agents to fill catalogs and set up storefronts; the customer-facing chat is in test operation.
- **Search quality:** Evaluate semantic catalog search and assistant answers with OpenEvals and trace them in Langfuse.
- **AI-assisted delivery:** Set up Codex for multi-repository work with version-controlled rules and hooks, and orchestrate agents with Python and the Claude API. Reviewed changes and verified builds and tests in GitLab CI before merging. [Codex workflow](./projects.en.md#xnata-codex-workflow)
- **AI search discovery:** Audited how crawlers find Tea Community articles and Tea Express product pages. After the fixes, indexing succeeded and the pages now appear in search; tracking citations in AI answers continues. [Case study and measurement plan](./projects.en.md#xnata-tea-ai-search)

**Stack:** C#, .NET 10, Python, PostgreSQL, RabbitMQ, MCP, Qdrant, Claude API, OpenEvals, Langfuse, Next.js, React, Docker

---

### PPC Entourage · Contract

*SaaS for Amazon sellers: automated ad campaign and bid management on the Amazon Advertising and Seller APIs. Short contract alongside primary employment. [Projects](./projects.en.md#ppc-entourage)*

#### Software Engineer | Sep 2021 – Dec 2021

- **Performance and cost:** Took over the product with one other engineer. It had no logging and heavy code duplication; dashboards loaded slowly, Amazon Ads API sync lagged and the AWS bill was high. Found the causes through Node.js profiling, PostgreSQL slow-query logs, CloudWatch metrics and customer feedback. Added caching, batched Amazon API requests, rewrote duplicated modules, cut unnecessary React re-renders and bundle size, and downsized instances.

**Stack:** React, Node.js, PostgreSQL, AWS (EC2, RDS, Lambda, S3), Amazon Advertising API

---

### Blueberry Consultants Ltd · Contract

*UK software consultancy; short contract alongside primary employment. [Projects](./projects.en.md#blueberry)*

#### Senior Full-Stack Engineer | Dec 2019 – Feb 2020

Worked remotely in a team of 2–4 engineers with the client's product manager, tracking work in Jira.

- **Remedi:** Developed the monthly repeat-ordering cycle for care homes: orders per resident, approval with the GP practice, sending orders to the partner pharmacy over a REST API, and tracking status and delivery. Added medication administration records (MAR) and reports for care inspections.
- **GEMS:** Extracted candidate details from DOC/DOCX résumés into candidate records, both with our own parsing and through an external résumé parser, and added PDF viewing and conversion. Implemented GDPR retention rules that anonymize or delete inactive candidates, erasure on request, and UK postcode lookup for addresses.

**Stack:** C#, .NET Core, ASP.NET Core, Angular, AngularJS, TypeScript, Kendo UI, MS SQL Server, MySQL

---

### KPMG

*Tax reporting and BEPS compliance software. [Projects](./projects.en.md#kpmg)*

#### Technical Lead | May 2018 – Sep 2019

Led development on Smart Tax Solution, owned architectural decisions and ran code reviews. Migrated the service codebase from .NET Framework to .NET Core.

#### Senior Full-Stack Engineer | May 2017 – May 2018

Designed the workflows and built REST/OData APIs for the BEPS Automation Tool, which automated tax notifications and reporting under Base Erosion and Profit Shifting requirements.

**Stack:** C#, .NET Core / .NET Framework, ASP.NET Web API, EF Core, OData, CQRS, DDD, MS SQL, Angular / AngularJS, TypeScript, D3.js, DevExpress

---

### Dom PK LLC

*Government information systems for Russian ministries: health, education and energy. [Projects](./projects.en.md#dom-pk)*

#### Technical Lead | Apr 2016 – Apr 2017

- **Blood donation data system (Ministry of Health):** designed the data architecture and built REST APIs and dashboards for maintaining reference data and analyzing blood service records.
- **Social and political indicators:** built D3.js dashboards that let government staff track target indicators.

#### Senior Full-Stack Engineer | Apr 2015 – Apr 2016

- **Federal Exam Processing System:** developed APIs for ingesting exam data and processing national exam results for reporting.
- **TESLA events portal:** built the event catalog, attendee registration and organizer admin panel.
- **Energy Balancing Market:** integrated CryptoPro digital signatures into the portal's document workflow and worked on automating the preparation of calculation models from market data.

**Stack:** C#, .NET Framework, ASP.NET Web API / Web Forms, EF, Dapper, ADO.NET, MSSQL, AngularJS, Knockout JS, jQuery, D3.js, Telerik, DevExpress, TeamCity, CryptoPro

---

### Earlier Experience

- **European Media Group** · Full-Stack Engineer · Jul 2013 – Apr 2015 — built Web Expenses, which staff used to plan budgets by project and employee request. Maintained broadcast statistics software and built helpdesk and knowledge-base apps. [Projects](./projects.en.md#emg)
- **DEPO Computers** · Engineer · Mar 2013 – Jun 2013 — optimized T-SQL stored procedures for OLAP cube processing and developed management reports.
- **Himoil LLC** · Software Engineer · Nov 2008 – Feb 2013 — moved from systems administration into development and built HiM to automate internal operations. [Projects](./projects.en.md#himoil)
- **Profit-K LLC** · PC Operator · May 2008 – Nov 2008 — moderated the company website and monitored its SMS gateway and internet connection.

## Education

**[Academy of Marketing and Social Information Technologies (IMSIT)](https://imsit.ru/)**, Krasnodar — Specialist Degree (Engineer), 2013 · Higher Education

**[Krasnodar College of Management, Informatization and Service](https://ktyis.ru/)**, Krasnodar — Technician, 2009 · Secondary Vocational Education

## Languages

Russian (Native) · English (B2) · Chinese (HSK4)
