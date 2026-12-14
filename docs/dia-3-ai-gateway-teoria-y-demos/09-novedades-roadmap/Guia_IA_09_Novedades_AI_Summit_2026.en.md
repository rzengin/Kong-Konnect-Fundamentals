# AI Module 09: What's new in AI Gateway 2.3, AI Management in Konnect and roadmap

**Module message:** what was announced, **what status it is in** (GA, tech preview, early access, private beta, coming soon) and where we saw it in the course. Status as of **December 14, 2026** (previous version of this module: October 5, 2026).

!!! warning "Rule for discussing the roadmap with customers"
    Only what is marked as **GA** can be proposed for production. *Tech preview*, *early access* and *private beta* are for controlled testing; *coming soon* is product intent with no committed date. Do not present any feature that does not appear in these tables.

---

---

## 1. Kong AI Gateway 2.3 (the course version)

AI Gateway **2.3.0** was released on **November 4, 2026**, with patches 2.3.1 (Nov 10), 2.3.2 (Nov 19) and **2.3.3** (Nov 30). Course image: `kong/kong-ai-gateway:2.3.3`. Requires `kongctl` ≥ 1.22.0 (recommended: the latest, 1.32.0 as of 2026-12-14). The **2.2** branch remains *stable* with patch **2.2.3**; **do not use 2.2.0**: patches 2.2.1 to 2.2.3 fix, among others, CVE-2026-92443 (the semantic cache could serve authenticated responses to other callers), CVE-2026-125092 (the `#` fragment could affect routing and plugin selection), CVE-2026-125019 and CVE-2026-125088 (Admin API privileges) and CVE-2026-111497 (Brotli).

| New feature | Version | Status | Where it appears in the course |
| :--- | :---: | :--- | :--- |
| **Token Vault**: per-user upstream credentials the agent never sees (`ai-mcp-proxy` `auth.token_vault`, `token-vault-*` plugins) | 2.3 | GA (part of Kong Identity) | AI Module 06 (concept and configuration) |
| Policies per Kong Identity **principal** (`ai-rate-limiting-advanced` `principal` match, `custom_key` with CEL; `rate-limiting-advanced` `identifier: principal`) | 2.3 | GA | AI Module 02 (concept) |
| **`access-policy-engine`** plugin (principal's Cedar policies; `CallModel`, `CallTool`) | 2.3 | GA | AI Module 02 (concept) |
| MCP tool ACLs with `allow_when` / `deny_when` (CEL) and **per-method and per-tool rate limiting** | 2.3 | GA | AI Module 06 |
| **Dynamic pricing** (`dynamic_pricing`), provider tool costs, `ai-cost-*` tags | 2.3 | GA | AI Module 08 |
| `failover_criteria`: `http_5xx` and specific 4xx codes | 2.3 | GA | AI Module 01 · AI Lab 01 (`chat-resiliente`) |
| Providers: Baseten, Bedrock Runtime native APIs, Bedrock Mantle, Gemini/Vertex Interactions passthrough, Bedrock `vpc_endpoint` | 2.3 | GA | AI Module 01 (mention) |
| `log_blocked_content` in guardrails and `log_sanitization` in logging plugins | 2.3 | GA | AI Module 03 · AI Lab 03 (optional extension) |
| OIDC: *actor token*, Entra ID On-Behalf-Of, *Protected Resource Metadata* (RFC 9728) | 2.3 | GA | AI Modules 06 and 07 |
| OpenTelemetry: `metrics.enable_credential_attribute` / `enable_principal_attribute` | 2.3 | GA | AI Module 08 |
| Images on Ubuntu 26.04 and RHEL 10 (replacing Ubuntu 24.04 and RHEL 9) | 2.3 | — | AI Lab 00 (DP image) |
| **Breaking changes:** `ai-nvidia-nemo-guardrail` (empty default auth prefix) and `graphql-proxy-cache-advanced` (`cache_control: true` by default) | 2.3 | — | AI Module 03 (NeMo) |

---

## 2. What came with AI Gateway 2.1 and 2.2 (still current)

| New feature | Version | Status | Where it appears in the course |
| :--- | :---: | :--- | :--- |
| Custom policies published from the Control Plane (`ai_gateway_custom_policies`, `type: streaming`) | 2.2 (in 2.1, plugin streaming) | GA (beta in kongctl) | AI Module 08, demo 4 |
| **Passthrough** mode (`formats: [{type: passthrough}]`) | 2.2 | GA | AI Module 01 · AI Lab 01 |
| **Headroom** compression (`ai-prompt-compressor`, `provider: headroom`) | 2.2 | Tech preview | AI Module 04, demo 3 (instructor) |
| `ai-rate-limiting-advanced`: match by **credential** and by service | 2.2 | GA | AI Module 02 · AI Lab 02 |
| Calendar windows and **cost**-based budget (`tokens_count_strategy: cost`) | 2.x | GA | AI Module 02 · AI Lab 02 |
| **Per-modality** pricing (`input_cost_list` with `modal: text/image/audio/video`), cache read/write | 2.1 | GA | AI Module 01 (`demo_20_modelos_comerciales.yaml`) |
| MCP Server **Bundling** (`type: listener` + `sources`) with per-tool ACLs | 2.x | GA | AI Module 06 · AI Lab 06 |
| `condition` policy (expressions) and `acl` policy with `allow_when` / `deny_when` (CEL) | 2.1 | GA | AI Module 02 (concept) |
| Multiple aliases per model (`route.model.values`) | 2.1 | GA | AI Lab 01 (exercise) |
| Skills API (OpenAI / Anthropic, `type: api`, `capabilities: [skills]`) | 2.2 | GA | — |
| Typesafe/Jev provider (`decisions` capability) | 2.2 | GA | — |
| Kimi, Microsoft Foundry (`azure` + `foundry`), SageMaker providers | 2.x | GA | AI Module 01 (mention) |
| AWS IAM / SigV4 for Bedrock AgentCore | 2.2 | GA | AI Module 07 (mention) |
| MCP `passthrough-listener` (proxy for an external MCP server with auth, ACLs and upstream credential) | 2.x | GA | AI Module 06 (concept and known limitation) |
| **Metering & Billing** policy (`metering-and-billing`, `meter_ai_token_usage`) | 2.x | GA (Konnect add-on) | AI Module 08, demo 5 (optional) |
| OpenTelemetry with mTLS (`client_certificate`) and OpenInference attributes | 2.2 | GA | AI Module 08 · AI Lab 08 (OTel without mTLS) |
| Distroless and FIPS 140-3 images (`-fips-140-3`) | 2.2 | GA | — |
| CP and DP must run **exactly** the same version | 2.2 | — | AI Module 00 · AI Lab 00 |

---

## 3. AI Management in Konnect and AI Summit 2026: updated status

On **November 4, 2026** Kong introduced **AI Management in Kong Konnect**: AI Cost Management, Token Vault, Context Mesh and basic AI observability, **included with Kong AI Gateway on Konnect, with no separate SKU**.

| Announcement | Status as of 2026-12-14 | How to show it |
| :--- | :--- | :--- |
| **Context Mesh** (existing APIs and MCP servers → governed MCP servers, *code mode*, *composites*) | GA, included with AI Gateway on Konnect | Complement to AI Module 06 |
| **Konnect Catalog** and **AI Registry** (APIs, MCP servers and AI assets) | GA | Konnect UI |
| **AI Cost Management** (price catalog, attribution by team/harness/app, budgets, dashboard) | Available since November 4, 2026; the *Opportunities* feature is still *coming soon* | AI Module 08 |
| **Token Vault** | Available since November 4, 2026 (Kong Identity) | AI Module 06 |
| **AI Observability** (dashboard, explorer and logs for AI traffic) | Available (basic observability included) | AI Module 08 |
| **Advanced AI Observability** (session- and turn-level tracing) | *Coming soon* in the November 4 announcement (expected late November or early December); no launch confirmation as of December 14 | Slide; today: OTel traces in OpenObserve / Phoenix |
| **Webhook Engine** (event-triggered agents) | Private beta (no change found) | Slide |
| **Agent & MCP Registry** | Coming soon (no change found) | Slide |

```mermaid
flowchart LR
  classDef ga fill:#d1fae5,stroke:#059669,stroke-width:2px,color:#064e3b,rx:8,ry:8;
  classDef pre fill:#fef9c3,stroke:#ca8a04,stroke-width:2px,color:#713f12,rx:8,ry:8;
  classDef soon fill:#f1f5f9,stroke:#64748b,stroke-width:2px,color:#0f172a,rx:8,ry:8,stroke-dasharray: 5 5;

  subgraph GA ["GA: propose for production"]
    direction TB
    G1["AI Gateway 2.3<br/>Token Vault · principal · Cedar<br/>dynamic pricing · 5xx failover"]:::ga
    G2["Context Mesh · Konnect Catalog · AI Registry<br/>Token Vault · AI Cost Management<br/>AI Observability (basic)"]:::ga
    G3["Metering & Billing<br/>(add-on)"]:::ga
  end
  subgraph PRE ["Preview: controlled testing"]
    direction TB
    P1["Headroom (tech preview)"]:::pre
    P3["Webhook Engine<br/>(private beta)"]:::pre
  end
  subgraph SOON ["Coming soon"]
    direction TB
    S1["Agent & MCP Registry"]:::soon
    S2["Advanced AI Observability<br/>AI Cost Opportunities"]:::soon
  end
  GA --> PRE --> SOON
```

---

## 4. Other platform news (for Q&A and wrap-up)

- **Kong Gateway 3.16** (September 15, 2026; the course uses 3.16.0.5 on Days 1–2): dynamic plugin fields with CEL, temporary log levels on hybrid Data Planes, Entitlement Enforcement (Konnect only), FIPS 140-3. Breaking change: the CEL engine for plugin conditions moved to `cel-cpp`.
- **Kong Operator 2.4** (November 24, 2026): AI Gateway and Event Gateway *on premises* on Kubernetes, AWS PrivateLink for API and AI Gateway, IPv6.
- **Kong Event Gateway 1.3** (October 27, 2026): rule-based validation of Kafka requests, field masking, Avro↔JSON transcoding, AWS IAM to MSK.
- **Dev Portal** (November 17, 2026): themes, page layouts and configurable navigation.
- **Insomnia 13.5** (November 2026): Konnect plugins per route and Konnect Debugger inside the client, OpenAPI 3.2.
- **Kong Mesh 3.0** (December 9, 2026).

!!! note "To confirm before each delivery"
    - Whether Konnect still offers creating AI Gateways on version 2.2 (for customers who must stay on the *stable* branch).
    - The status of **Advanced AI Observability**.
    - The current AI Gateway version: kongctl already has pre-release branches for a 2.4 version.

---

## 5. Day 3 wrap-up (instructor script, 10 min)

1. Go back to the AI Module 00 narrative: scattered keys, uncontrolled agents, ownerless invoices.
2. Review how each module addressed a problem: unified access (01), governance (02), security (03), optimization (04), knowledge (05), agents (06–07), visibility (08).
3. Show the tables in this module and clearly separate **what can be used today** from what is coming.
4. Introduce Day 4: participants will build **everything they have seen** on their own AI Gateway, with local models and no paid keys, and will finish with the **governed credit assistant challenge**.

---

## 6. Sources

- [Kong AI Gateway changelog](https://developer.konghq.com/ai-gateway/changelog/)
- [Introducing AI Management in Kong Konnect (04/11/2026)](https://konghq.com/blog/product-releases/ai-management-kong-konnect)
- [Introducing Kong Token Vault (04/11/2026)](https://konghq.com/blog/product-releases/kong-token-vault)
- [Introducing Kong AI Cost Management (04/11/2026)](https://konghq.com/blog/product-releases/kong-ai-cost-management)
- [AI Observability (04/11/2026)](https://konghq.com/blog/product-releases/kong-advanced-ai-observability)
- [Introducing Kong AI Gateway 2.2](https://konghq.com/blog/product-releases/kong-ai-gateway-2-2)
- [AI Summit 2026 launch recap](https://konghq.com/blog/news/ai-summit-2026-launch-recap)
- [AI Gateway 2.x concepts](https://developer.konghq.com/ai-gateway/ai-gateway-v2-concepts/)
- [Kong Gateway changelog](https://developer.konghq.com/gateway/changelog/) and [Kong Product Releases](https://konghq.com/blog/product-releases)
- kongctl v1.32.0: `docs/examples/declarative/ai-gateway/` (includes `token-vault.yaml`)

---

➡️ Next: [Day 4 — AI Lab 00: AI Gateway Setup](../../dia-4-ai-gateway-labs/Lab_IA_00_Setup.md)
