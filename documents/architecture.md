# Architecture

Current deployment architecture for the Recipe AI Finder, including the self-hosted OpenSearch node
on Oracle Cloud and the NAT-gateway / private-subnet networking. This diagram is **Mermaid**, which
GitHub renders natively — edit the text below and the picture updates, no image regeneration needed.

## System diagram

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

## How to read it

- **Only the ALB is internet-facing.** User traffic enters via Route 53 → ALB (in the public
  subnets). The **WAF Web ACL is attached to the ALB** and inspects every request it receives —
  per-IP rate limits, AWS managed rule groups (Bot Control, IP reputation, Common rules,
  Known bad inputs), and IP allow/block lists. Blocked and allowed requests are logged to S3.
- **ALB routing:** the default action and the `/api/auth/*` and `/api/backend/*` rules go to the
  **frontend**. Every other `/api/*` request goes to the **backend**.
- **The browser never calls the backend directly.** It calls `/api/backend/*`, which the frontend
  (Next.js) proxies to `BACKEND_URL`, the public domain. That call leaves the VPC through the NAT
  and re-enters through the ALB, where `/api/*` routes it to the backend. The frontend also talks
  to Cognito (sign-in, token exchange, refresh). It makes no calls to DynamoDB, S3, or Bedrock.
- **The browser talks to two AWS services directly:** Cognito's Hosted UI for Google sign-in, and
  S3 for recipe images through presigned URLs that the backend generates.
- **ECS tasks run in private subnets with no public IPs.** There are no VPC endpoints, so all of
  their outbound traffic egresses through the **NAT gateway's single stable Elastic IP**. For the
  backend, that covers Bedrock, DynamoDB, S3, Cognito (JWKS, `AdminDeleteUser`), image-generation
  APIs, and the self-hosted OpenSearch node. Both services use the NAT for ECR pulls and
  CloudWatch logs. Secrets Manager values are injected into the backend task at startup.
- **Observability is opt-in and enabled in dev:** CloudWatch logs, EMF app metrics, alarms, a
  dashboard and a budget; SNS email alerts; and X-Ray traces from an ADOT collector sidecar on the
  backend task. A scheduled probe in the backend reports the Oracle node's health to CloudWatch.
- **CI/CD:** GitHub Actions assumes an OIDC role, pushes images to ECR, and forces a new ECS
  deployment of both services.
- **The OpenSearch node lives on Oracle Cloud**, reached over HTTPS basic auth. Its firewall
  (OCI security list) only allows port 9200 from the NAT gateway's Elastic IP (plus the operator's
  admin IP), so the search port is never open to the public internet.
- **DynamoDB is the source of truth.** The OpenSearch vector index is derived from it and rebuilt by
  reading the persisted embeddings — no re-embedding — which is what made the AWS→Oracle migration
  cheap and reversible. The reindex runs from the operator's laptop (admin IP), not from ECS.

## Why this shape (cost + security)

- **Cost:** catalog search moved off Amazon OpenSearch Serverless (a large, always-resident vector
  index that held ~6 OCUs / ~36 GB RAM warm 24/7, an estimated several hundred to ~$1,000+/month) to
  a single fixed-price Oracle Ampere A1 VM (~$0–13/month). Full reasoning:
  [MIGRATION-aws-to-oracle-opensearch.md](MIGRATION-aws-to-oracle-opensearch.md).
- **Security:** moving ECS into private subnets behind a NAT gateway means the app containers have
  no public IPs (ALB-only exposure) and reach the internet from one known Elastic IP — which is also
  what locks down access to the Oracle search port.
