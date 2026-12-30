# Recipe AI Finder v2

> Turn a list of ingredients into three complete recipes — with AI-generated food photography — in seconds.

![Java](https://img.shields.io/badge/Java-21-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.0-6DB33F?logo=springboot)
![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=nextdotjs)
![AWS](https://img.shields.io/badge/AWS-Bedrock%20%7C%20ECS%20%7C%20DynamoDB-FF9900?logo=amazonaws)
![OpenSearch](https://img.shields.io/badge/OpenSearch-2.17-005EB8?logo=opensearch)
![Oracle Cloud](https://img.shields.io/badge/Oracle_Cloud-Ampere_A1-F80000?logo=oracle)
![Terraform](https://img.shields.io/badge/IaC-Terraform-7B42BC?logo=terraform)
![Docker](https://img.shields.io/badge/Container-Docker-2496ED?logo=docker)

---

> **Status: offline since 2026-12-29.** The hosted deployment at https://recipe-ai-finder.com (and `www.`) was taken down to stop ongoing AWS costs. The code, Terraform and documentation in this repository are complete, and the app can be redeployed with `terraform apply` (see [Running while the AWS stack is offline](#running-while-the-aws-stack-is-offline)) or run locally (see [Local Development](#local-development)). The diagrams and descriptions below show the full deployment as it was running, not the current state of the AWS account.

---

## Table of Contents

- [Try It Out](#try-it-out)
- [What It Does](#what-it-does)
- [Architecture](#architecture)
- [Infrastructure](#infrastructure)
- [Cost & Reliability Engineering](#cost--reliability-engineering)
- [CI/CD Pipeline](#cicd-pipeline)
- [Recipe Catalog Search](#recipe-catalog-search)
- [AI & Model Layer](#ai--model-layer)
- [Model Stats](#model-stats)
- [Dietary Restrictions](#dietary-restrictions)
- [Meal Planner](#meal-planner)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Local Development](#local-development)

---

## Try It Out

> The hosted app is offline (see the status note above), so this account currently has nothing to sign in to. It works again after a redeploy, or when you run the app locally against the same Cognito pool.

A demo account is available so you can explore the app without creating your own credentials:

| Field        | Value                |
| ------------ | -------------------- |
| **Email**    | `testuser1@mail.com` |
| **Password** | `TestUserPassword1$` |

> This account is limited to **40 AI recipe generations** to prevent abuse of the underlying Bedrock and image generation APIs. All other features (browsing, saving, and deleting recipes) are fully accessible.

---

## What It Does

1. Sign in with an email and password, or with Google, through AWS Cognito
2. Enter the ingredients you have on hand and choose an AI model
3. The backend calls **AWS Bedrock** to generate exactly three recipes (title, description, ingredients, steps) as structured JSON. Generation requires your AI data-processing consent
4. When you click **Save Recipe**, the recipe is stored and an image generation model (Stability AI, OpenAI, or Google Gemini image models) produces professional food photography for it in the background
5. Photos are stored in S3 and served via presigned URLs; recipes are persisted in DynamoDB
6. Browse, search, view, and delete your saved recipe collection
7. Set your **dietary restrictions** in Account Settings — every recipe generated afterwards is prompted to comply with them
8. Browse a **catalog of ~2.2M existing recipes** with keyword and natural-language (semantic) search, filtered by your dietary restrictions
9. Visit the **Model Stats** page to see aggregated performance charts across all users — average image and text generation times per model, sample counts, and a 30-day trend line
10. Schedule saved or catalog recipes onto days and meal slots in the **Meal Planner**

---

## Architecture

The diagram below reflects the current deployment (self-hosted OpenSearch on Oracle Cloud, ECS in
private subnets behind a NAT gateway). It is a Mermaid diagram, which GitHub renders natively. A
fuller walkthrough with a legend is in [documents/architecture.md](documents/architecture.md).

```mermaid
flowchart TB
    user(["User / Browser"])
    dns["Route 53 DNS<br/>records managed outside Terraform"]
    gh["GitHub Actions<br/>OIDC role, no static keys"]
    operator(["Operator laptop<br/>admin IP only"])

    subgraph aws["AWS — us-east-1"]
        acm["ACM TLS cert"]
        waf["WAF Web ACL attached to the ALB<br/>per-IP rate limits: auth, recipe-gen, upload, global<br/>AWS managed: Bot Control, IP reputation,<br/>Common rules, Known bad inputs<br/>IP allow/block lists, geo-block off"]
        wafLogs[("S3 WAF logs<br/>90-day retention")]

        subgraph vpc["VPC 10.0.0.0/16 — no VPC endpoints, all egress via NAT"]
            direction TB
            subgraph public["Public subnets (2 AZs)"]
                alb["Application Load Balancer<br/>HTTPS 443, HTTP 80 redirects to 443"]
                nat["NAT Gateway<br/>single Elastic IP"]
            end
            subgraph private["Private subnets (2 AZs) — no public IPs"]
                fe["ECS Fargate ARM64<br/>Frontend Next.js<br/>session cookies + /api/backend proxy"]
                be["ECS Fargate ARM64<br/>Backend Spring Boot<br/>+ ADOT collector sidecar"]
            end
        end

        subgraph awssvc["AWS services"]
            ddb[("DynamoDB, 7 tables<br/>users, recipes, meal-plans, consent, audit-log,<br/>catalog 1.3K, catalog-full 2.23M<br/>catalog-full holds embeddings = source of truth")]
            s3[("S3<br/>recipe images")]
            bedrock["Bedrock<br/>Claude Haiku 4.5 / Sonnet 4.6<br/>Nova Micro / Lite, Llama 3.1 8B<br/>+ Titan Embeddings V2"]
            cognito["Cognito user pool<br/>email + password, Google IdP<br/>JWT"]
            secrets["Secrets Manager<br/>Stability, OpenAI, Google API keys<br/>+ OpenSearch password"]
            ecr[("ECR<br/>backend + frontend images")]
        end

        subgraph obs["Observability — opt-in, enabled in dev"]
            cw["CloudWatch<br/>logs, EMF app metrics, OpenSearch node health<br/>alarms: ECS, ALB, DynamoDB, NAT, Bedrock, WAF<br/>dashboard + budget"]
            xray["X-Ray<br/>traces + service map"]
            sns["SNS<br/>email alerts"]
        end
    end

    subgraph oci["Oracle Cloud — us-sanjose-1"]
        subgraph ocivcn["OCI VCN security list<br/>9200 from NAT Elastic IP and admin IP<br/>SSH 22 from admin IP"]
            os["OpenSearch 2.17.1 in Docker<br/>Ampere A1, 2 OCPU / 24 GB, fp16<br/>2.23M-doc k-NN + keyword index"]
        end
    end

    imggen["Stability AI / OpenAI<br/>Google Gemini image (Nano Banana 2)"]

    %% ingress: the WAF is attached to the ALB and inspects every request it receives
    user -->|HTTPS| dns
    dns --> alb
    waf -.->|inspects every request| alb
    waf -.->|request logs| wafLogs
    acm -.->|certificate| alb

    %% ALB path routing (listener rules)
    alb -->|"default, /api/auth/*,<br/>/api/backend/*"| fe
    alb -->|"all other /api/*"| be

    %% frontend reaches the backend through the public domain, so the call leaves via the NAT
    %% and re-enters through the ALB
    fe -->|"BACKEND_URL = public domain"| nat
    nat -.->|"proxied /api/backend/* re-enters<br/>and matches /api/*"| alb

    %% browser talks to two AWS services directly
    user -.->|"Hosted UI sign-in<br/>Google"| cognito
    user -.->|"presigned image URLs"| s3

    %% backend and frontend egress all flows through the NAT
    be --> nat
    nat -->|"sign-in, token exchange + refresh<br/>JWKS, AdminDeleteUser"| cognito
    nat -->|"InvokeModel + Titan embeddings"| bedrock
    nat -->|"all app tables"| ddb
    nat -->|"upload, delete, presign"| s3
    nat -->|"at task start: inject API keys + password"| secrets
    nat -->|"image pull"| ecr
    nat -->|"HTTPS basic auth<br/>k-NN + keyword search"| os
    nat -->|"async image generation"| imggen
    nat -->|"awslogs + EMF metrics"| cw
    nat -->|"OTLP traces via ADOT"| xray
    cw --> sns

    %% operator-run tasks (not part of the request path)
    operator -.->|"reindex: read embeddings<br/>no re-embedding"| ddb
    operator -.->|"bulk index + verify"| os

    %% CI/CD
    gh -.->|"push images"| ecr
    gh -.->|"force new deployment"| fe
    gh -.->|"force new deployment"| be

    classDef edge fill:#f4f4f4,stroke:#888;
    classDef awsbox fill:#eef6ff,stroke:#3b82f6;
    classDef ocibox fill:#fff3e0,stroke:#f59e0b;
    class user,dns,imggen,gh,operator edge;
    class alb,nat,fe,be,ddb,s3,bedrock,cognito,secrets,ecr,acm,waf,wafLogs,cw,xray,sns awsbox;
    class os ocibox;
```

### Request Flow

```
POST /api/recipes/generate
  └─ Browser → ALB → Frontend (/api/backend/* proxy) → public domain → ALB → Backend ECS service
      └─ RecipeController.generateRecipes()
          ├─ 403 if the account is pending deletion or AI_DATA_PROCESSING consent is missing
          ├─ demo account: enforces the generation limit (40 calls)
          └─ BedrockService.generateRecipes()          [up to 3 attempts, 1 s apart]
              └─ BedrockRuntimeClient.invokeModel(selectedModel, ingredientPrompt)
                  └─ Parse JSON → List<GenerateRecipeResponse>
          └─ DietaryTagger tags each recipe; the recipes are returned (nothing is saved yet)

POST /api/recipes  (the user clicks "Save Recipe")
  └─ RecipeService.saveRecipe()
      ├─ RecipeRepository.save(recipe)                  ← immediate, imageUrl=null
      ├─ StatsService.recordTextGeneration()            ← atomic counter update
      └─ AsyncImageService [background thread]
          └─ ImageGenerationService.generateAndUploadImage() [up to 3 attempts, 2s/4s backoff]
              └─ Stability AI / OpenAI / Google Gemini image → base64 PNG
              └─ S3Service.uploadImage() → S3 object
          ├─ RecipeRepository.save(recipe)              ← updates imageUrl
          ├─ StatsService.recordImageGeneration()       ← atomic counter update
          └─ ImageSseService.notifyImageReady()         ← fires SSE event to waiting frontend

GET /api/stats/stream  (SSE)
  └─ StatsController.streamStats()
      ├─ aggregate exists and is backfilled
      │   └─ StatsSseService.sendToEmitter()            ← immediate stats-ready event
      └─ no backfilled aggregate yet (first run only)
          └─ StatsService.computeAndNotifyAsync()       ← @Async background thread
              └─ StatsRepository.scanAllRecipes()       ← one-time full DynamoDB scan
              └─ StatsRepository.seedAggregateIfAbsent()← writes the STATS#MODEL_AGGREGATE item
              └─ StatsSseService.broadcastStats()       ← fires stats-ready to all waiting clients
```


---

## Infrastructure

The entire AWS environment is defined in Terraform under [`/infrastructure`](infrastructure/) using a modular structure.

### AWS Services

| Service                       | Role                                                                                                                                                   |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **VPC networking**            | Custom VPC with public + **private** subnets across 2 AZs. ECS tasks run in the **private subnets** (no public IPs); a **NAT gateway** (single Elastic IP) provides their outbound egress. The ALB is the only public entry point. |
| **ECS Fargate**               | Runs backend and frontend containers (ARM64, no EC2 to manage) in private subnets behind the ALB; deployment circuit breaker auto-rolls-back a bad release |
| **Application Load Balancer** | HTTPS termination, HTTP→HTTPS redirect, path-based routing; the sole internet-facing entry point (public subnets)                                       |
| **DynamoDB**                  | Serverless NoSQL; `PAY_PER_REQUEST` billing; GSI on `userId` for per-user recipe queries; recipe catalog tables (small + full ~2.2M) — system of record for catalog text + embeddings |
| **OpenSearch (self-hosted, Oracle Cloud)** | Single-node OpenSearch on an Ampere A1 VM for the full ~2.2M catalog (keyword + k-NN + dietary filter), basic auth over HTTPS; opt-in (`enable_oci_opensearch`). Replaces the deleted AWS OpenSearch Serverless collection (idle-OCU cost). The AWS Serverless module remains opt-in (`enable_opensearch`) but disabled. |
| **Bedrock (Titan Embeddings)**| Titan Text Embeddings V2 for catalog semantic search — recipes embedded at ingestion (batch for the 2.2M load), query embedded at search time            |
| **S3**                        | Image storage with SSE-AES256 encryption and versioning off. Images are kept for the life of the recipe and deleted with it; the lifecycle rule only aborts incomplete multipart uploads after 7 days |
| **Cognito**                   | User pool with email + password sign-in and Google as a federated identity provider; JWT-based sessions                                                |
| **ECR**                       | Private container registries for backend and frontend images                                                                                           |
| **Secrets Manager**           | Stores `STABILITY_API_KEY`, `OPENAI_API_KEY`, `GOOGLE_API_KEY`, and the self-hosted OpenSearch password; injected into ECS task definitions at runtime — never in code or environment files |
| **ACM**                       | TLS certificates for the load balancer                                                                                                                 |
| **Route 53**                  | DNS for the domain, resolving to the Application Load Balancer                                                                                          |
| **CloudWatch**                | Container log groups (30-day retention) plus an opt-in monitoring suite: SNS-backed alarms (ECS, ALB, DynamoDB, NAT gateway, Bedrock, self-hosted OpenSearch node), a single consolidated dashboard (incl. an X-Ray service-map widget), and a cost budget — see [Monitoring & Observability](#monitoring--observability) |
| **X-Ray (opt-in)**            | Distributed tracing via an ADOT collector sidecar + OpenTelemetry Java agent; ServiceLens service map across ALB → ECS → Bedrock/DynamoDB/S3/OpenSearch. Behind `enable_xray`, off by default |

### Terraform Module Structure

```
infrastructure/
├── main.tf                  # Module orchestration
├── providers.tf             # S3 remote state + DynamoDB lock table
├── environments/
│   ├── dev.tfvars
│   └── prod.tfvars
└── modules/
    ├── networking/          # VPC, public/private subnets, IGW, NAT gateway + EIP, route tables, security groups
    ├── alb/                 # ALB, target groups, HTTPS listener, path-based rules
    ├── ecs/                 # Cluster, task definitions, Fargate services
    ├── iam/                 # ECS execution role, ECS task role, GitHub Actions OIDC role
    ├── dynamodb/            # Users, Recipes (GSI), Catalog (+ full ~2.2M), Consent, Audit tables
    ├── cognito/             # User pool, Google IdP, app client, hosted UI
    ├── s3/                  # Image bucket, encryption, lifecycle
    ├── ecr/                 # Backend and frontend repositories
    ├── opensearch/          # AWS Serverless VECTORSEARCH collection, policies, OCU cap, budget alarm (opt-in, disabled)
    ├── oci-opensearch/      # Self-hosted OpenSearch on Oracle Cloud Ampere A1 (VCN, security list, cloud-init Docker) (opt-in)
    ├── waf/                 # AWS WAF Web ACL, IP sets, rate limits, logging, monitoring
    └── monitoring/          # CloudWatch suite: SNS alarms (ECS/ALB/DynamoDB/NAT/Bedrock + OCI-node health), single dashboard, budget (opt-in)
```

**Remote state:** Terraform state is stored in S3 (`recipe-ai-terraform-state`) with DynamoDB (`recipe-ai-terraform-locks`) for concurrency-safe locking.

### Security Design

- **Network isolation (private subnets + NAT):** ECS tasks run in **private subnets with no public IPs** — the ALB is the only internet-facing component. Outbound traffic (Bedrock, DynamoDB, S3, ECR pulls, Secrets Manager, and the self-hosted OpenSearch node) egresses through a **NAT gateway** with a single stable Elastic IP. That fixed egress IP is also what the OpenSearch node's firewall whitelists, so the search port is never exposed to the public internet.
- **Scoped IAM actions:** The ECS task role is limited to specific actions: `bedrock:InvokeModel` and `InvokeModelWithResponseStream`, item-level DynamoDB actions (Get, Put, Query, Scan, Delete, Update), S3 object Get/Put/Delete, SSM parameter reads, and `cognito-idp:AdminDeleteUser`/`AdminDisableUser` on the app's user pool only. Apart from the Cognito grant, these statements use `Resource = "*"` rather than naming individual tables, buckets, or models, so tightening them to specific ARNs is a known follow-up.
- **No static credentials:** GitHub Actions authenticates to AWS via OIDC — no long-lived access keys anywhere.
- **Secrets at runtime:** API keys are pulled from Secrets Manager by the ECS execution role and injected as environment variables; they never touch application code or version control.
- **JWT validation:** Spring Security validates Cognito-issued JWTs on every protected endpoint using the Cognito JWKS endpoint.
- **Application-level limits:** on top of the WAF, the backend applies per-user token-bucket rate limits (Bucket4j: 60 requests/min in general, 5/hour for account deletion, 1/hour for data export), per-IP limits (20/min) for unauthenticated requests, and a 1 MB request-size cap.
- **Secret hygiene:** a pre-commit hook ([`.githooks/pre-commit`](.githooks/pre-commit)) blocks commits containing real API keys or AWS access keys (and inline secrets in `*.tfvars`), so credentials can't slip into version control. `*.tfvars` files reference secrets only by Secrets Manager/SSM ARN. Enable per clone with `git config core.hooksPath .githooks`.
- **Privacy & compliance (GDPR/CCPA):** users can grant/revoke **consent** (IP- and version-audited), **export their data** (JSON, or an async ZIP), and **delete their account** (scheduled deletion with a cancel window). These are backed by dedicated `Consent` and `AuditLog` DynamoDB tables and a nightly scheduled-deletion job; every action writes an audit record. Endpoints under `/api/consent` and `/api/account/*` (see the API reference).

---

### AWS WAF (Web Application Firewall)

A regional WAF Web ACL is attached to the ALB, inspecting every inbound HTTP request before it reaches the application. The WAF module lives at [`infrastructure/modules/waf/`](infrastructure/modules/waf/) and deploys as part of the main Terraform root.

**Protection layers (evaluated in priority order):**

| Priority | Rule | What it does |
|----------|------|-------------|
| 0 | IP Allow-List | Bypass all rules for trusted IPs (IPv4 + IPv6) |
| 1 | IP Block-List | Immediately reject known-bad IPs |
| 2 | Health Endpoint Bypass | `GET /api/health` always passes through |
| 3 | Geo Restriction | Block entire countries (disabled by default) |
| 4 | Bot Control (AWS Managed) | Identifies and blocks unverified bots, scrapers, and automated tools |
| 5 | Auth Rate Limit | 100 req/5 min per IP on `POST /api/auth/*` — brute-force protection |
| 6 | Recipe Gen Rate Limit | 100 req/5 min per IP on `POST /api/recipes/generate` — cost abuse prevention |
| 7 | Image Upload Rate Limit | 100 req/5 min per IP on `POST /api/images/upload` — storage abuse prevention |
| 8 | Global Rate Limit | 1000 req/5 min per IP across all endpoints |
| 9 | IP Reputation (AWS Managed) | Auto-blocks IPs from known botnets, scanners, and malicious hosts |
| 10 | Common Rule Set (AWS Managed) | Blocks SQLi, path traversal, and other OWASP Top 10 attacks. Three body rules (`SizeRestrictions_BODY`, `CrossSiteScripting_BODY`, `GenericRFI_BODY`) run in count mode, so they log but do not block |
| 11 | Known Bad Inputs (AWS Managed) | Blocks Log4j, Spring4Shell, and other known exploit payloads |

**Key design decisions:**
- Rate-based rules use `FORWARDED_IP` (X-Forwarded-For header) so clients behind proxies are correctly identified
- Managed rule groups auto-update — no version pinning — so new threat signatures apply immediately
- Blocked and allowed requests are both logged to S3 (`aws-waf-logs-recipe-ai-{env}`) with 90-day retention
- CloudWatch alarm fires when blocked requests spike above threshold
- IP allow/block lists and geo-restrictions are configurable via `tfvars` without code changes

---

### Monitoring & Observability

A consolidated **Amazon CloudWatch** observability layer gives one place to see the health of the
whole system — and a chosen alternative to a third-party vendor on cost (est. **~$5–15/mo**, largely
free-tier, vs **~$180–200/mo** for a Datadog-style per-host + APM setup). The module lives at
[`infrastructure/modules/monitoring/`](infrastructure/modules/monitoring/) and is **opt-in**
(`enable_monitoring`, default off, so the standard deployment provisions nothing extra).

It ships in three independently-valuable layers:

- **Infra layer (pure Terraform, zero app changes):** an SNS topic + email subscription as the
  alarm channel, and metric alarms across **ECS** (CPU/memory), **ALB** (target/ELB 5XX, unhealthy
  hosts, p95 latency), **DynamoDB** (per-table throttling), **Bedrock** (invocation errors), and
  the **NAT gateway** — the single egress chokepoint for every outbound call. Two log-metric
  filters turn existing log lines into signals (image-generation final failures, Bedrock
  retry-exhaustion), a single **templated dashboard** renders everything on one page, and a
  **budget** guards spend. The pre-existing WAF alarm is rewired to this SNS topic so it finally
  has a live destination.
- **App layer (opt-in, non-blocking):** the backend publishes custom metrics to the
  `RecipeAiFinder/App` namespace via **CloudWatch Embedded Metric Format (EMF) over logs** — no new
  IAM, since logs already flow through `awslogs`, and a metrics failure can never affect a request.
  Signals include Bedrock/image/search latency and failures, embed-fallbacks, and SSE emitter
  counts.
- **Distributed tracing (opt-in, `enable_xray`):** an **AWS Distro for OpenTelemetry (ADOT)**
  collector sidecar plus the OpenTelemetry Java agent (auto-attached at JVM startup — no code
  changes) send end-to-end traces to **AWS X-Ray**. This yields a per-request waterfall and a
  **ServiceLens service map** of ALB → ECS → Bedrock / DynamoDB / S3 / OpenSearch, embedded as a
  widget on the same dashboard. Off by default; effectively free at this scale (well within the
  100k-traces/month free tier). The base suite is fully usable without it.

**Watching the off-AWS search node:** the live catalog-search backend runs on Oracle Cloud, which
native CloudWatch cannot reach. A lightweight scheduled health probe in the backend calls the
node's cluster-health API and pushes `OpenSearchNodeUp` / `OpenSearchClusterStatus` /
`OpenSearchHealthProbeLatencyMs` into CloudWatch — the only way to observe that node — with an alarm
on it going unreachable.

**Enable, verify, and roll back:** see
**[documents/RUNBOOK-cloudwatch-monitoring.md](documents/RUNBOOK-cloudwatch-monitoring.md)**.

---

## Cost & Reliability Engineering

A defining engineering decision in this project was **migrating catalog search off Amazon
OpenSearch Serverless to a self-hosted OpenSearch node on Oracle Cloud** — a deliberate
cost-optimization exercise with real reliability and security upside.

- **The problem:** the 2.2M-vector search index had to stay resident in memory, so OpenSearch
  Serverless held **~6 OCUs (≈36 GB RAM) warm around the clock** — an estimated **several hundred to
  ~$1,000+/month** at $0.24/OCU-hour, for a low-traffic hobby app with a ~$15/month budget. "Scale
  to zero" never applied to a large always-resident index.
- **The fix:** delete the serverless collection and re-host the identical index on a single
  fixed-price **Oracle Cloud Ampere A1 VM** (2 OCPU / 24 GB, `fp16` quantization), dropping the
  recurring cost to **~$0–13/month** — a **~99% reduction** — with no change to search behavior.
- **Why it was safe:** DynamoDB holds the embeddings and is the source of truth, so the index was
  **rebuilt with no re-embedding**, and the app was made transport-portable (`opensearch.auth`
  selects AWS SigV4 or self-hosted basic auth) so the swap was a config change, not a rewrite.
  Rollback is a one-line flip back to the in-app backend.
- **Reliability + security bonus:** the fixed-capacity node reindexed **2,231,142 docs with zero
  failures** (vs. constant throttling drops on serverless), and the cutover moved ECS into
  **private subnets behind a NAT gateway**, so app containers have no public IPs and the search
  port is reachable only from the NAT's fixed Elastic IP.

**Full write-up (decision log, verified cost math, network hardening):**
[documents/MIGRATION-aws-to-oracle-opensearch.md](documents/MIGRATION-aws-to-oracle-opensearch.md).

---


## CI/CD Pipeline

**File:** [.github/workflows/deploy.yml](.github/workflows/deploy.yml)

```
Trigger: push to main  OR  manual dispatch (select: dev | prod)
    │
    ├─ Configure AWS credentials via OIDC (no static keys)
    │
    ├─ Docker Buildx (linux/arm64)
    │   ├─ Build backend image  → ECR  :latest + :<git-sha>
    │   └─ Build frontend image → ECR  :latest + :<git-sha>
    │
    └─ Force new ECS deployment
        ├─ recipe-ai-{env}-backend
        └─ recipe-ai-{env}-frontend
```

---

## Recipe Catalog Search

Alongside AI generation, the app offers a **"Look for Existing Recipes"** tab (`/browse`) that searches a catalog of pre-made recipes ingested from open datasets. It supports keyword search, natural-language semantic search, and dietary filtering that reuses the same restrictions as the AI feature.

The catalog search supports keyword (`multi_match`), semantic (k-NN over 1,024-dim Titan V2 vectors), hybrid, and dietary-tag filtering over the **full ~2.2 million-recipe RecipeNLG dataset**. It runs behind a `CatalogSearchService` seam so the backend is swappable with no controller, DTO, or frontend changes.

> **Search backend — migrated off AWS for cost (2026-09):** the catalog was initially served by
> **Amazon OpenSearch Serverless**. For a large, always-resident, low-traffic vector index that
> proved very expensive — keeping the 2.2M-vector graph warm held **~6 OCUs (≈36 GB RAM) around the
> clock**, an estimated **several hundred to ~$1,000+/month** at $0.24/OCU-hour, against a ~$15/month
> hobby budget. We **deleted the collection** and re-hosted the identical index on a **single
> self-hosted OpenSearch node on Oracle Cloud** (Ampere A1, basic auth over HTTPS), dropping the
> recurring cost to **~$0–13/month**. DynamoDB is the source of truth, so the index rebuilt with no
> re-embedding, and the app stays portable (a config flip selects the transport). **The cutover is
> complete** — live search runs against the Oracle node.
>
> The full reasoning, cost breakdown, and the network hardening that came with it are documented in
> **[documents/MIGRATION-aws-to-oracle-opensearch.md](documents/MIGRATION-aws-to-oracle-opensearch.md)**
> (see also the [runbook](documents/RUNBOOK-oracle-opensearch.md)).

> **Deep-dive & post-mortem:** the full AWS OpenSearch implementation — architecture, the 2.2M batch-embed + reindex, every serverless gotcha (throttling, no-upsert, PIT reconciliation, client timeouts), and the dev cutover — is documented in [documents/opensearch-implementation.md](documents/opensearch-implementation.md).

### Datasets

The catalog is built from open recipe datasets, normalized into a common schema and tagged for dietary restrictions at ingestion. Each recipe records its `sourceName`, `sourceUrl`, and `sourceLicense` for attribution.

| Source | Recipes | Style | Format |
| ------ | ------- | ----- | ------ |
| TheMealDB (Kaggle export) | ~300 | International (34 countries) | XLSX |
| Better Recipes / AllRecipes (Kaggle) | ~1,090 | American home cooking | CSV |
| RecipeNLG (full set) | **~2,231,142** | Mixed | CSV |

The **full ~2,231,142-recipe RecipeNLG dataset** (embedded with Titan V2) is stored in DynamoDB and indexed into OpenSearch (`fp16` on a 24 GB host, or `byte`/disk-based on a 12 GB host). The smaller ~1,261-recipe catalog remains in a separate DynamoDB table for the in-app fallback. This is a non-commercial project; dataset licenses are respected accordingly.

### Semantic search with Bedrock embeddings

At ingestion, each recipe is embedded with **Amazon Bedrock Titan Text Embeddings V2** (`amazon.titan-embed-text-v2:0`, 1,024 dimensions). At query time the search string is embedded once and compared against the stored vectors by cosine similarity. Three modes are configurable:

| Mode | Behavior |
| ---- | -------- |
| `keyword` | Term matching over title/description/ingredients (title weighted higher) |
| `semantic` | Vector similarity only — finds recipes by meaning, e.g. "something warm for a rainy day" |
| `hybrid` (default) | Blends keyword and semantic scores; a recipe matches on a keyword hit **or** a strong semantic score |

If a query embedding call fails, search degrades gracefully to keyword-only rather than erroring. Embedding vectors are cached in memory as primitive `float[]` to keep the footprint small.

### Swappable search backend

All search runs behind a [`CatalogSearchService`](backend/src/main/java/io/asbun/backend/search/CatalogSearchService.java) interface, selected by the `catalog.search.backend` property. The implementations coexist:

| Backend | `catalog.search.backend` | Scale | Role |
| ------- | ------------------------ | ----- | ---- |
| OpenSearch | `opensearch` | ~2.2M recipes | **Currently serving** (self-hosted node on Oracle Cloud). Full-scale keyword + k-NN + dietary filter. Transport selectable by `opensearch.auth`: `sigv4` (Amazon OpenSearch) or `basic` (self-hosted) |
| In-app (JVM memory) | `inapp` | ≤ ~50K recipes | Instant rollback — loads the small catalog into memory and ranks it there |

The OpenSearch client transport is pluggable: `opensearch.auth=sigv4` uses a SigV4-signed `opensearch-java` client (Amazon OpenSearch); `opensearch.auth=basic` uses an HTTPS basic-auth client for a self-hosted node. Because dietary tags and embeddings are **persisted in DynamoDB** (the system of record), the OpenSearch index is derived and rebuildable: [`CatalogReindexRunner`](backend/src/main/java/io/asbun/backend/search/CatalogReindexRunner.java) bulk-indexes from DynamoDB with **no re-embedding** (vectors are read from the table, never recomputed). Switching backends is a single config flip with no API, DTO, or frontend changes. All OpenSearch infrastructure is opt-in; the default deployment provisions none and serves search from the in-app backend.

**Key files:**

- [backend/.../search/OpenSearchCatalogSearchService.java](backend/src/main/java/io/asbun/backend/search/OpenSearchCatalogSearchService.java) — OpenSearch query translation + response mapping
- [backend/.../config/OpenSearchConfig.java](backend/src/main/java/io/asbun/backend/config/OpenSearchConfig.java) — pluggable transport: SigV4 (AWS) or basic auth (self-hosted)
- [backend/.../search/CatalogReindexRunner.java](backend/src/main/java/io/asbun/backend/search/CatalogReindexRunner.java) — DynamoDB → OpenSearch bulk reindex (no re-embedding)
- [backend/.../search/InAppCatalogSearchService.java](backend/src/main/java/io/asbun/backend/search/InAppCatalogSearchService.java) — in-memory fallback
- [documents/opensearch-implementation.md](documents/opensearch-implementation.md) — full implementation + post-mortem

### Dietary tagging

Recipes are tagged at ingestion by a deterministic [`DietaryTagger`](backend/src/main/java/io/asbun/backend/ingest/DietaryTagger.java) using per-restriction disqualifier keyword lists with word-boundary matching. The tagging is intentionally conservative:

- Recipes with missing/unknown ingredients receive **no** tags (absence of disqualifiers is not evidence of safety).
- **HALAL and KOSHER are not inferred** from ingredient text — they require certification/provenance that ingredients cannot establish — so they are only present when a source supplies them explicitly.

Filtering at query time is then a simple tag match. The browse UI defaults its filter chips to the user's saved dietary restrictions; toggling them applies a per-search override without changing the saved account settings. Deselecting every chip explicitly searches with no dietary filter (distinct from never touching the filters, which uses saved restrictions).

### API

| Method | Path | Description |
| ------ | ---- | ----------- |
| `GET` | `/api/catalog/search` | Search the catalog (`q`, repeated `tags`, `filtersApplied`, `page`, `pageSize`); returns paginated results |
| `GET` | `/api/catalog/{id}` | Get a single catalog recipe (404 if not found) |

`filtersApplied=true` treats the request's `tags` as an explicit override (including an empty list = "no filter"); when absent/false, the user's saved restrictions apply. Invalid dietary tags are rejected with a `400`.

### Ingestion

Ingestion is a one-off, profile-guarded job (`catalog.ingest.enabled=true`) that never runs on normal boot. It parses each dataset behind a common [`RecipeSource`](backend/src/main/java/io/asbun/backend/ingest/RecipeSource.java) abstraction, tags dietary restrictions, embeds, and persists to the catalog table. It is idempotent (deterministic `catalogRecipeId` + skip-if-already-embedded), so re-running is safe and resumable. Two embedding strategies: a paced (RPM-limited) **synchronous** path for small catalogs (≤50K), and a **`BatchEmbeddingStrategy`** (Bedrock Batch Inference, JSONL to S3, streamed back) used to embed the full ~2.2M set (~$8–15 one-time). For the OpenSearch cutover, ingestion + reindex runbook and the full post-mortem live in [documents/opensearch-implementation.md](documents/opensearch-implementation.md) and [.kiro/specs/opensearch-catalog-backend/RUNBOOK.md](.kiro/specs/opensearch-catalog-backend/RUNBOOK.md).

**Key files:**

- [backend/.../search/InAppCatalogSearchService.java](backend/src/main/java/io/asbun/backend/search/InAppCatalogSearchService.java) — in-memory keyword + semantic ranking
- [backend/.../service/EmbeddingService.java](backend/src/main/java/io/asbun/backend/service/EmbeddingService.java) — Bedrock Titan V2 embeddings
- [backend/.../controller/CatalogController.java](backend/src/main/java/io/asbun/backend/controller/CatalogController.java) — search & detail endpoints
- [backend/.../ingest/CatalogIngestionRunner.java](backend/src/main/java/io/asbun/backend/ingest/CatalogIngestionRunner.java) — ingestion pipeline
- [frontend/app/(protected)/browse/page.tsx](<frontend/app/(protected)/browse/page.tsx>) — search UI

---

## AI & Model Layer

### Foundation Model Inference — AWS Bedrock

Recipe generation runs entirely through **AWS Bedrock Runtime**. The model is selected per-request from the frontend, allowing users to trade off speed vs. quality.

| Model             | Bedrock ID                                    | Characteristics                 |
| ----------------- | --------------------------------------------- | ------------------------------- |
| Claude Haiku 4.5  | `us.anthropic.claude-haiku-4-5-20251001-v1:0` | Fastest, lowest cost            |
| Claude Sonnet 4.6 | `us.anthropic.claude-sonnet-4-6`              | Best reasoning, highest quality |
| Amazon Nova Micro | `amazon.nova-micro-v1:0`                      | Ultra-fast AWS-native           |
| Amazon Nova Lite  | `amazon.nova-lite-v1:0`                       | Fast AWS-native with vision     |
| Meta Llama 3.1 8B | `us.meta.llama3-1-8b-instruct-v1:0`           | Open-source alternative         |

**How it works:**

- Each model family gets a tailored prompt format: Anthropic models use the Messages API format; Nova/Titan models use the generic messages format; Llama 3.1 uses its special `<|begin_of_text|>` token syntax.
- The system prompt instructs the model to return a JSON array of exactly three recipe objects. A fallback parser strips any prose the model prepends or appends before JSON deserialization.
- AWS SDK v2 `BedrockRuntimeClient` calls the selected model. A failed generation is retried up to 3 times, 1 second apart. The 90-second read timeout applies to the image-provider HTTP calls, not to Bedrock.

**Key file:** [backend/src/main/java/io/asbun/backend/service/BedrockService.java](backend/src/main/java/io/asbun/backend/service/BedrockService.java)

### Image Generation

When you save a recipe, the backend produces a food photography image for it. Four image models from three providers are supported; the user selects one per request.

| Provider                 | Model ID                       | Notes                             |
| ------------------------ | ------------------------------ | --------------------------------- |
| **Stability AI Core**    | `stable-image/generate/core`   | 1:1 aspect ratio                  |
| **OpenAI**               | `gpt-image-1.5`                | 1024×1024; high quality           |
| **Google Nano Banana 2**      | `gemini-3.1-flash-image`      | 1:1 aspect ratio; Gemini native image generation (Interactions API) |
| **Google Nano Banana 2 Lite** | `gemini-3.1-flash-lite-image` | 1:1 aspect ratio; lowest latency / cost |

All models receive the same prompt template:

```
A beautiful food photography photo of {RECIPE_TITLE}, professional lighting, high quality, restaurant style
```

**Image lifecycle:**

1. Base64 PNG returned by the provider
2. Decoded and uploaded to S3 (`recipe-ai-{env}-recipe-images`)
3. Presigned URL (1-hour TTL) generated on read and served once the image is available
4. Images stay in S3 for the life of the recipe and are deleted when the recipe is deleted. The bucket lifecycle rule only aborts incomplete multipart uploads. If a saved recipe is opened without an image, the backend retriggers generation, at most once every 5 minutes per recipe
5. Image generation runs asynchronously in a background thread — recipes are saved immediately with `imageUrl: null`, which is populated once generation completes. Generation is retried up to 3 times with exponential backoff (2 s, 4 s) before giving up; if all attempts fail, the recipe remains accessible without an image.
6. The frontend opens a **Server-Sent Events** connection to `GET /api/recipes/{id}/image-stream` immediately after saving. The backend holds the connection open via `SseEmitter` and fires an `image-ready` event as soon as the image URL is written to DynamoDB, at which point the frontend fetches the updated recipe and renders the image — no polling required.

**Key file:** [backend/src/main/java/io/asbun/backend/service/ImageGenerationService.java](backend/src/main/java/io/asbun/backend/service/ImageGenerationService.java)

---

## Model Stats

The `/model-stats` page surfaces aggregated performance data across all users, visualized with three [Recharts](https://recharts.org) charts:

| Chart                              | What it shows                                                          |
| ---------------------------------- | ---------------------------------------------------------------------- |
| **Image Generation Time by Model** | Average `imageGenerationMs` per image model (bar chart, 4 bars)        |
| **Text Generation Time by Model**  | Average `textGenerationMs` per Bedrock model (bar chart, 5 bars)       |
| **Image Generation Trend**         | Daily average image generation time over the last 30 days (line chart) |

Each bar tooltip also shows the sample count (number of recipes) used to compute the average.

### Data pipeline

Stats are kept as a single aggregate item in the `Recipes` DynamoDB table (`recipeId = STATS#MODEL_AGGREGATE`). When a recipe is saved, and when its image finishes generating, the backend applies one atomic `UpdateItem` (`ADD`) that increments the per-model sums and counts and the daily bucket for the recipe's creation date. Older days outside the 30-day window are pruned in the same update. DynamoDB applies the increments server-side, so concurrent generations need no locking and no scan.

The full table scan happens only once, to seed the aggregate from existing recipes when no backfilled aggregate exists yet. After that, averages are derived from the stored sums and counts.

### SSE-based delivery

The page uses **Server-Sent Events** rather than a blocking fetch, so it never shows an error on a first load or while the aggregate is being seeded. Connected pages also receive a new `stats-ready` event whenever a generation updates the numbers:

```
Browser → GET /api/backend/api/stats/stream (EventSource)
    │
    └─ Next.js proxy injects Authorization: Bearer <token> from session cookie
        └─ StatsController.streamStats()
            ├─ aggregate backfilled → StatsSseService.sendToEmitter()  ← stats arrive immediately
            └─ no aggregate yet     → StatsService.computeAndNotifyAsync() [@Async]
                                         └─ one-time DynamoDB full scan → seed aggregate
                                         └─ StatsSseService.broadcastStats() ← pushes to all waiting clients

Later, on every saved recipe / finished image:
    └─ atomic UpdateItem (ADD) → StatsSseService.broadcastStats() ← live update to open pages
```

The frontend renders three pulsing skeleton cards while waiting and swaps them for the live charts the moment the `stats-ready` SSE event arrives — no polling, no page reload required.

**Key files:**

- [backend/.../service/StatsService.java](backend/src/main/java/io/asbun/backend/service/StatsService.java)
- [backend/.../service/StatsSseService.java](backend/src/main/java/io/asbun/backend/service/StatsSseService.java)
- [backend/.../repository/StatsRepository.java](backend/src/main/java/io/asbun/backend/repository/StatsRepository.java)
- [frontend/app/(protected)/model-stats/ModelStatsLoader.tsx](<frontend/app/(protected)/model-stats/ModelStatsLoader.tsx>)
- [frontend/app/(protected)/model-stats/ModelStatsChart.tsx](<frontend/app/(protected)/model-stats/ModelStatsChart.tsx>)

---

## Dietary Restrictions

Users can save a set of dietary restrictions to their profile, and every recipe generated afterwards is prompted to comply with them. Restrictions are managed at `/account/dietary` and surfaced on the dashboard so they're always visible.

### Supported restrictions

Ten restrictions are supported. The canonical list lives in the backend enum ([`DietaryRestriction`](backend/src/main/java/io/asbun/backend/model/enums/DietaryRestriction.java)) and is mirrored on the frontend ([`lib/dietary.ts`](frontend/lib/dietary.ts)):

| Value          | Label       |
| -------------- | ----------- |
| `GLUTEN_FREE`  | Gluten-Free |
| `KETO`         | Keto        |
| `VEGAN`        | Vegan       |
| `VEGETARIAN`   | Vegetarian  |
| `DAIRY_FREE`   | Dairy-Free  |
| `NUT_FREE`     | Nut-Free    |
| `PALEO`        | Paleo       |
| `LOW_CARB`     | Low-Carb    |
| `HALAL`        | Halal       |
| `KOSHER`       | Kosher      |

### Persistence & API

Restrictions are stored as a `List<String>` on the `User` item in DynamoDB and exposed through the account API:

| Method | Path                                | Description                                        |
| ------ | ----------------------------------- | -------------------------------------------------- |
| `GET`  | `/api/account/dietary-restrictions` | Return the current user's saved restrictions       |
| `PUT`  | `/api/account/dietary-restrictions` | Replace the saved restrictions with a new list     |

The `PUT` payload is validated on both sides:

- **Server:** [`UpdateDietaryRestrictionsRequest`](backend/src/main/java/io/asbun/backend/dto/UpdateDietaryRestrictionsRequest.java) enforces `@NotNull` and `@Size(max = 10)`; the controller rejects values outside the supported enum with a `400`, and de-duplicates the list before saving.
- **Client:** the selector at `/account/dietary` only offers the ten supported values, and the dashboard shows the active restrictions (or a "None set" state) with a link to edit.

The current user's restrictions are also included in the profile response (`GET /api/account/profile`), which the dashboard uses to render its badges.

### AI enforcement

When restrictions are set, they are injected into the Bedrock prompt so the model is constrained at generation time — not filtered afterwards. On `POST /api/recipes/generate`, [`RecipeController`](backend/src/main/java/io/asbun/backend/controller/RecipeController.java) loads the user's saved restrictions and passes them to [`BedrockService.generateRecipes()`](backend/src/main/java/io/asbun/backend/service/BedrockService.java), which:

1. Adds an explicit dietary-constraints clause listing the restrictions by display name and instructing the model that every recipe **must** fully comply.
2. Qualifies the "pantry staples" permission (flour, butter, soy sauce, etc.) so that any dietary restriction always overrides it — preventing contradictory instructions such as suggesting flour to a gluten-free user.

When a user has no restrictions, the clause is omitted entirely and generation behaves exactly as before.

**Key files:**

- [backend/.../controller/AccountController.java](backend/src/main/java/io/asbun/backend/controller/AccountController.java) — dietary restriction endpoints
- [backend/.../service/BedrockService.java](backend/src/main/java/io/asbun/backend/service/BedrockService.java) — prompt injection & enforcement
- [backend/.../model/enums/DietaryRestriction.java](backend/src/main/java/io/asbun/backend/model/enums/DietaryRestriction.java) — supported values
- [frontend/app/(protected)/account/dietary/page.tsx](<frontend/app/(protected)/account/dietary/page.tsx>) — restriction selection UI
- [frontend/lib/dietary.ts](frontend/lib/dietary.ts) — shared restriction types & labels

---

## Meal Planner

The `/meal-plans` page schedules recipes onto days and meal slots (`BREAKFAST`, `LUNCH`, `DINNER`, `SNACK`). Plans are stored in the `meal-plans` DynamoDB table.

- **Plans and entries:** a plan has a name, a start and end date, and a default serving count. Each entry has a date, a slot, a length in days (`spanDays`), a serving count, and a reference to a recipe.
- **Recipe references:** an entry stores the recipe's source (a saved recipe or a catalog recipe) and its ID, not a copy. The recipe content is resolved when the plan is read, so edits and deletions of the underlying recipe show up in the plan.
- **Limits:** up to 100 plans per user and 500 entries per plan (`MEALPLANS_MAX_PER_USER`, `MEALPLANS_MAX_ENTRIES_PER_PLAN`), which keeps each plan item well under DynamoDB's 400 KB item limit.
- **Concurrent edits:** plan items carry a DynamoDB version attribute. If two tabs edit the same plan, the second write fails its version check and the service reloads the plan and re-applies the change.
- **Ownership:** a plan you do not own is reported as not found, so its existence is not disclosed.
- **Privacy:** meal plans are included in the account data export and in account deletion.

**Key files:**

- [backend/.../controller/MealPlanController.java](backend/src/main/java/io/asbun/backend/controller/MealPlanController.java)
- [backend/.../service/MealPlanService.java](backend/src/main/java/io/asbun/backend/service/MealPlanService.java)
- [backend/.../repository/MealPlanRepository.java](backend/src/main/java/io/asbun/backend/repository/MealPlanRepository.java)
- [frontend/app/(protected)/meal-plans/page.tsx](<frontend/app/(protected)/meal-plans/page.tsx>)

---

## Tech Stack

| Layer              | Technology                            | Version |
| ------------------ | ------------------------------------- | ------- |
| Backend language   | Java (Amazon Corretto)                | 21      |
| Backend framework  | Spring Boot                           | 4.0.5   |
| Frontend framework | Next.js                               | 16.2.1  |
| Frontend library   | React                                 | 19.2.4  |
| Styling            | Tailwind CSS                          | 4       |
| Charts             | Recharts                              | 3       |
| AI inference       | AWS Bedrock                           | —       |
| Catalog search     | OpenSearch (`opensearch-java`; AWS SigV4 or self-hosted basic auth) | 3.9.0 |
| Image generation   | Stability AI + OpenAI + Google Gemini image | —       |
| Authentication     | AWS Cognito (email + password, Google OAuth2) | —       |
| Database           | AWS DynamoDB                          | —       |
| Object storage     | AWS S3                                | —       |
| Container runtime  | AWS ECS Fargate (ARM64)               | —       |
| Load balancer      | AWS ALB                               | —       |
| Web firewall       | AWS WAF v2                            | —       |
| IaC                | Terraform                             | 1.7+    |
| CI/CD              | GitHub Actions (OIDC)                 | —       |
| AWS SDK            | AWS SDK for Java v2                   | 2.28.29 |

---

## Project Structure

```
recipe-ai-finder-v2/
├── backend/                          # Spring Boot 4 service
│   └── src/main/java/io/asbun/backend/
│       ├── config/                   # AwsConfig, DynamoDbConfig, SecurityConfig, CorsConfig, AsyncConfig, JacksonConfig, CatalogSearchConfig, OpenSearchConfig/Properties, rate-limit & request-size filters
│       ├── controller/               # RecipeController, ImageController, AuthController, AccountController, ConsentController, StatsController, CatalogController, MealPlanController, HealthController
│       ├── service/                  # BedrockService, ImageGenerationService, S3Service, AsyncImageService, ImageSseService, RecipeService, StatsService, StatsSseService, EmbeddingService, MealPlanService, ConsentService, AuditService, AccountDeletionService, DataExportService
│       ├── search/                   # CatalogSearchService (in-app + OpenSearch impls), saved-recipe search, OpenSearchIndexProvisioner, CatalogReindexRunner, query/result types
│       ├── ingest/                   # RecipeSource parsers, DietaryTagger, embedding strategies, CatalogIngestionRunner
│       ├── metrics/                  # MetricsService (CloudWatch EMF or no-op), OpenSearchHealthProbe
│       ├── repository/               # RecipeRepository, UserRepository, StatsRepository, CatalogRecipeRepository, MealPlanRepository, ConsentRepository, AuditRepository (DynamoDB)
│       └── model/                    # Recipe, User, CatalogRecipe, MealPlan, Consent, DTOs, enums (BedrockModel, ImageModel, DietaryRestriction, MealSlot)
├── frontend/                         # Next.js 16 app
│   └── app/
│       ├── (auth)/                   # login, signup, confirm, forgot/reset-password, privacy, terms
│       ├── (protected)/dashboard/    # Ingredient input + model selection
│       ├── (protected)/generate/     # Generated recipe display
│       ├── (protected)/recipes/      # Saved recipe gallery + detail view
│       ├── (protected)/browse/       # Catalog search + recipe detail (keyword + semantic)
│       ├── (protected)/meal-plans/   # Meal planner
│       ├── (protected)/account/      # Profile, dietary restrictions, settings (export/delete)
│       ├── (protected)/model-stats/  # Model performance charts (SSE-loaded)
│       └── api/                      # Auth routes (email sign-in, Google callback, session, logout) and health check
├── infrastructure/                   # Terraform IaC
│   └── modules/                      # networking, alb, ecs, iam, dynamodb, cognito, s3, ecr, opensearch, oci-opensearch, waf, monitoring
├── docker/
│   ├── backend.Dockerfile            # Multi-stage Maven → Corretto 21 Alpine
│   └── frontend.Dockerfile           # Multi-stage Node.js → Next.js standalone
├── scripts/                          # deploy.sh, teardown.sh (destroys everything, see below), catalog ingest/reindex scripts
├── documents/                        # architecture, OpenSearch/Oracle migration + runbooks, monitoring runbook
├── .githooks/pre-commit              # Secret-scanning pre-commit hook
└── .github/workflows/deploy.yml      # GitHub Actions CI/CD
```

---

## Local Development

### Prerequisites

- Java 21 (Amazon Corretto recommended)
- Node.js 22
- Maven 3.9+
- AWS CLI configured with credentials that have Bedrock, DynamoDB and S3 access (`aws sts get-caller-identity` should succeed)
- An AWS Cognito User Pool and app client (for auth). The Terraform-managed app client already allows `http://localhost:3000/api/auth/callback` and `http://localhost:3000/login` as callback/logout URLs.
- The DynamoDB tables and S3 images bucket (`recipe-ai-dev-*`). These are the stateful resources that stay in AWS when the rest of the stack is torn down (see [Running while the AWS stack is offline](#running-while-the-aws-stack-is-offline)).

### Backend

```bash
cd backend

# Create your local config, then fill it in:
#   src/main/resources/application-local.properties
```

Put these in `application-local.properties`. The table-name defaults in `application.properties` (`Users`, `Recipes`, ...) are **not** the deployed table names, so set them explicitly:

```properties
COGNITO_ISSUER_URI=https://cognito-idp.us-east-1.amazonaws.com/<user-pool-id>
cognito.user-pool-id=<user-pool-id>

dynamodb.users-table=recipe-ai-dev-users
dynamodb.recipes-table=recipe-ai-dev-recipes
dynamodb.consent-table=recipe-ai-dev-consent
dynamodb.audit-table=recipe-ai-dev-audit-log
dynamodb.meal-plans-table=recipe-ai-dev-meal-plans
# dynamodb.catalog-table defaults to recipe-ai-dev-catalog (the ~1,261-recipe table)

S3_BUCKET=recipe-ai-dev-recipe-images

STABILITY_API_KEY=
OPENAI_API_KEY=
GOOGLE_API_KEY=
```

Leave `CATALOG_SEARCH_BACKEND` unset. It defaults to `inapp`, which needs no OpenSearch (see below).

```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=local
# Runs on http://localhost:8080
```

### Frontend

```bash
cd frontend

# Create .env.local with the required variables:
# COGNITO_DOMAIN=
# COGNITO_CLIENT_ID=

npm install
npm run dev
# Runs on http://localhost:3000
```

Open http://localhost:3000 and sign in through Cognito. Run the backend and frontend at the same time.

### Running while the AWS stack is offline

The compute, network, WAF, monitoring and OpenSearch layers can be destroyed to save cost while the DynamoDB tables, Cognito pool, S3 bucket, and Terraform state stay in place. The app still runs locally against those:

| Feature | Local, AWS stack offline |
| ------- | ------------------------ |
| Sign-in (Cognito / Google) | Works |
| AI recipe generation (Bedrock) | Works (pay per call) |
| Image generation (Stability / OpenAI / Google) | Works (pay per call; images go to the S3 bucket) |
| Saved recipes, dietary restrictions, account settings, consent, export/delete | Works |
| Meal planner | Works |
| Model stats page | Works |
| Catalog search over the small catalog (~1,261 recipes, keyword + semantic + dietary filter) | Works, using the in-app backend (`catalog.search.backend=inapp`, the default) |
| Catalog search over the full ~2.2M recipes | Needs the OpenSearch node (see below) |
| WAF, CloudWatch dashboards and alarms, X-Ray | Not available (deployed infrastructure only) |

Do not destroy the Cognito pool or the S3 images bucket, or sign-in and image storage stop working locally.

**Do not use `scripts/teardown.sh` to take the app offline.** It empties the ECR repositories and the images bucket, then runs `terraform destroy -auto-approve` on the whole environment. That deletes the DynamoDB tables (including the ~2.2M-item catalog with its embeddings, which cost about $8–15 and ~17 hours to regenerate) and the Cognito pool. To keep the data, destroy only the cost-bearing modules, and read the plan first:

```bash
cd infrastructure
TARGETS="-target=module.ecs -target=module.alb -target=module.waf -target=module.monitoring -target=module.networking -target=module.oci_opensearch"
terraform plan -destroy -var-file=environments/dev.tfvars $TARGETS   # confirm no dynamodb, cognito, or s3 resources are listed
terraform destroy -var-file=environments/dev.tfvars $TARGETS
```

Leaving out `module.oci_opensearch` keeps the search node (about $13/month) so search comes back instantly; including it means a ~7-hour reindex later.

**Bringing back full-catalog search:** the 2.2M embeddings stay in DynamoDB (`recipe-ai-dev-catalog-full`), so the OpenSearch index can be rebuilt without re-embedding (no Bedrock cost). Run `terraform apply` for the `oci_opensearch` module, then `./scripts/run-oracle-catalog-reindex.sh` (about 7 hours; see [documents/RUNBOOK-oracle-opensearch.md](documents/RUNBOOK-oracle-opensearch.md)). Then set `CATALOG_SEARCH_BACKEND=opensearch`, `OPENSEARCH_AUTH=basic`, `OPENSEARCH_ENDPOINT`, `OPENSEARCH_USERNAME`, `OPENSEARCH_PASSWORD`, `OPENSEARCH_TLS_VERIFY=false` and `OPENSEARCH_KNN_QUANTIZATION=fp16`. The node's port 9200 only accepts your admin IP (`oci_admin_cidr`), so a local backend must run from that IP.

**Redeploying to AWS:** `terraform apply -var-file=environments/dev.tfvars`, then run the GitHub Actions deploy workflow to push the images to ECR (ECS tasks cannot start without them), then point the Route 53 records at the new ALB.

### API Endpoints

| Method   | Path                             | Description                                                                                           |
| -------- | -------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `GET`    | `/api/health`                    | Health check (used by ALB)                                                                            |
| `POST`   | `/api/auth/user`                 | Upsert user from JWT claims                                                                           |
| `POST`   | `/api/recipes/generate`          | Generate 3 recipes via Bedrock                                                                        |
| `POST`   | `/api/recipes`                   | Save a recipe to DynamoDB                                                                             |
| `GET`    | `/api/recipes`                   | List current user's saved recipes, newest first (`q`, `page`, `pageSize`); paginated                  |
| `GET`    | `/api/recipes/{id}`              | Get single recipe                                                                                     |
| `GET`    | `/api/recipes/{id}/image-stream` | SSE stream — fires `image-ready` event when image generation completes                                |
| `DELETE` | `/api/recipes/{id}`              | Delete recipe                                                                                         |
| `POST`   | `/api/images/upload`             | Upload image to S3                                                                                    |
| `GET`    | `/api/account/profile`           | Get current user's profile (includes saved dietary restrictions)                                     |
| `GET`    | `/api/account/dietary-restrictions` | Get current user's saved dietary restrictions                                                      |
| `PUT`    | `/api/account/dietary-restrictions` | Replace the current user's dietary restrictions (max 10, validated)                                |
| `POST`   | `/api/account/delete`            | Schedule account deletion (GDPR/CCPA); `POST /api/account/cancel-deletion` cancels it                 |
| `GET`    | `/api/account/export?format=json`| Export the user's data as JSON; `POST .../export?format=zip` starts an async ZIP; `GET .../export/status` polls it |
| `POST`   | `/api/consent`                   | Grant a consent (type + version, IP-audited); `GET /api/consent` lists; `DELETE /api/consent/{type}` revokes |
| `GET`    | `/api/catalog/search`            | Search the recipe catalog (`q`, `tags`, `filtersApplied`, `page`, `pageSize`); paginated results     |
| `GET`    | `/api/catalog/{id}`              | Get a single catalog recipe (404 if not found)                                                       |
| `GET`    | `/api/meal-plans`                | List the user's meal plans; `POST /api/meal-plans` creates one; `GET /api/meal-plans/default` returns the default plan |
| `GET`    | `/api/meal-plans/{id}`           | Get a plan; `PUT` updates it, `DELETE` removes it                                                     |
| `POST`   | `/api/meal-plans/{id}/entries`   | Add an entry; `PUT .../entries/{entryId}` updates it, `DELETE .../entries/{entryId}` removes it      |
| `GET`    | `/api/stats/models`              | Return model performance stats (JSON), seeding the aggregate from a one-time scan if none exists      |
| `GET`    | `/api/stats/stream`              | SSE stream — fires `stats-ready` with full stats JSON, now and on every new generation                |
