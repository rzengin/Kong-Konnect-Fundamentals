# Módulo IA 09: Novidades do AI Gateway 2.3, AI Management no Konnect e roadmap

**Mensagem do módulo:** o que foi anunciado, **em que status está** (GA, tech preview, early access, private beta, coming soon) e onde o vimos no curso. Status em **14/12/2026** (versão anterior deste módulo: 05/10/2026).

!!! warning "Regra para falar de roadmap com clientes"
    Apenas o que estiver marcado como **GA** pode ser proposto para produção. *Tech preview*, *early access* e *private beta* são para testes controlados; *coming soon* é uma intenção de produto sem data comprometida. Não apresentar nenhuma funcionalidade que não conste nestas tabelas.

---

---

## 1. Kong AI Gateway 2.3 (a versão do curso)

O AI Gateway **2.3.0** foi lançado em **04/11/2026**, com os patches 2.3.1 (10/11), 2.3.2 (19/11) e **2.3.3** (30/11). Imagem do curso: `kong/kong-ai-gateway:2.3.3`. Exige `kongctl` ≥ 1.22.0 (recomendado: a mais recente, 1.32.0 em 14/12/2026). A linha **2.2** continua como *stable* com o patch **2.2.3**; **não use a 2.2.0**: os patches 2.2.1 a 2.2.3 corrigem, entre outros, o CVE-2026-92443 (o cache semântico podia servir respostas autenticadas a outros usuários), o CVE-2026-125092 (o fragmento `#` podia alterar o roteamento e a seleção de plugins), os CVE-2026-125019 e CVE-2026-125088 (privilégios na Admin API) e o CVE-2026-111497 (Brotli).

| Novidade | Versão | Status | Onde aparece no curso |
| :--- | :---: | :--- | :--- |
| **Token Vault**: credenciais upstream por usuário sem que o agente as veja (`ai-mcp-proxy` `auth.token_vault`, plugins `token-vault-*`) | 2.3 | GA (parte do Kong Identity) | Módulo IA 06 (conceito e configuração) |
| Policies por **principal** do Kong Identity (`ai-rate-limiting-advanced` match `principal`, `custom_key` com CEL; `rate-limiting-advanced` `identifier: principal`) | 2.3 | GA | Módulo IA 02 (conceito) |
| Plugin **`access-policy-engine`** (políticas Cedar do principal; `CallModel`, `CallTool`) | 2.3 | GA | Módulo IA 02 (conceito) |
| ACL de tools MCP com `allow_when` / `deny_when` (CEL) e **rate limiting por método e por tool** | 2.3 | GA | Módulo IA 06 |
| **Preços dinâmicos** (`dynamic_pricing`), custo de tools do provedor, etiquetas `ai-cost-*` | 2.3 | GA | Módulo IA 08 |
| `failover_criteria`: `http_5xx` e 4xx específicos | 2.3 | GA | Módulo IA 01 · Lab IA 01 (`chat-resiliente`) |
| Provedores: Baseten, APIs nativas do Bedrock Runtime, Bedrock Mantle, passthrough do Gemini/Vertex Interactions, `vpc_endpoint` do Bedrock | 2.3 | GA | Módulo IA 01 (menção) |
| `log_blocked_content` nos guardrails e `log_sanitization` nos plugins de logging | 2.3 | GA | Módulo IA 03 · Lab IA 03 (extensão opcional) |
| OIDC: *actor token*, On-Behalf-Of do Entra ID, *Protected Resource Metadata* (RFC 9728) | 2.3 | GA | Módulos IA 06 e 07 |
| OpenTelemetry: `metrics.enable_credential_attribute` / `enable_principal_attribute` | 2.3 | GA | Módulo IA 08 |
| Imagens sobre Ubuntu 26.04 e RHEL 10 (substituem Ubuntu 24.04 e RHEL 9) | 2.3 | — | Lab IA 00 (imagem do DP) |
| **Mudanças incompatíveis:** `ai-nvidia-nemo-guardrail` (prefixo de auth vazio por padrão) e `graphql-proxy-cache-advanced` (`cache_control: true` por padrão) | 2.3 | — | Módulo IA 03 (NeMo) |

---

## 2. O que já vinha do AI Gateway 2.1 e 2.2 (continua vigente)

| Novidade | Versão | Status | Onde aparece no curso |
| :--- | :---: | :--- | :--- |
| Policies custom publicadas a partir do Control Plane (`ai_gateway_custom_policies`, `type: streaming`) | 2.2 (na 2.1, streaming de plugins) | GA (beta no kongctl) | Módulo IA 08, demo 4 |
| Modo **passthrough** (`formats: [{type: passthrough}]`) | 2.2 | GA | Módulo IA 01 · Lab IA 01 |
| Compressão com **Headroom** (`ai-prompt-compressor`, `provider: headroom`) | 2.2 | Tech preview | Módulo IA 04, demo 3 (instrutor) |
| `ai-rate-limiting-advanced`: match por **credencial** e por serviço | 2.2 | GA | Módulo IA 02 · Lab IA 02 |
| Janelas de calendário e orçamento por **custo** (`tokens_count_strategy: cost`) | 2.x | GA | Módulo IA 02 · Lab IA 02 |
| Preços **por modalidade** (`input_cost_list` com `modal: text/image/audio/video`), cache read/write | 2.1 | GA | Módulo IA 01 (`demo_20_modelos_comerciales.yaml`) |
| MCP Server **Bundling** (`type: listener` + `sources`) com ACL por tool | 2.x | GA | Módulo IA 06 · Lab IA 06 |
| Policy `condition` (expressões) e `acl` com `allow_when` / `deny_when` (CEL) | 2.1 | GA | Módulo IA 02 (conceito) |
| Vários alias por modelo (`route.model.values`) | 2.1 | GA | Lab IA 01 (exercício) |
| Skills API (OpenAI / Anthropic, `type: api`, `capabilities: [skills]`) | 2.2 | GA | — |
| Provedor Typesafe/Jev (capability `decisions`) | 2.2 | GA | — |
| Provedores Kimi, Microsoft Foundry (`azure` + `foundry`), SageMaker | 2.x | GA | Módulo IA 01 (menção) |
| AWS IAM / SigV4 para Bedrock AgentCore | 2.2 | GA | Módulo IA 07 (menção) |
| MCP `passthrough-listener` (proxy de um MCP externo com auth, ACL e credencial do upstream) | 2.x | GA | Módulo IA 06 (conceito e limitação conhecida) |
| Policy **Metering & Billing** (`metering-and-billing`, `meter_ai_token_usage`) | 2.x | GA (add-on do Konnect) | Módulo IA 08, demo 5 (opcional) |
| OpenTelemetry com mTLS (`client_certificate`) e atributos OpenInference | 2.2 | GA | Módulo IA 08 · Lab IA 08 (OTel sem mTLS) |
| Imagens distroless e FIPS 140-3 (`-fips-140-3`) | 2.2 | GA | — |
| CP e DP devem ter **exatamente** a mesma versão | 2.2 | — | Módulo IA 00 · Lab IA 00 |

---

## 3. AI Management no Konnect e AI Summit 2026: status atualizado

Em **04/11/2026** a Kong apresentou o **AI Management no Kong Konnect**: AI Cost Management, Token Vault, Context Mesh e observabilidade básica de IA, **incluídos com o Kong AI Gateway no Konnect, sem SKU à parte**.

| Anúncio | Status em 14/12/2026 | Como mostrar |
| :--- | :--- | :--- |
| **Context Mesh** (APIs e MCP existentes → servidores MCP governados, *code mode*, *composites*) | GA, incluído com o AI Gateway no Konnect | Complemento do Módulo IA 06 |
| **Konnect Catalog** e **AI Registry** (APIs, MCP e ativos de IA) | GA | UI do Konnect |
| **AI Cost Management** (catálogo de preços, atribuição por equipe/harness/app, orçamentos, painel) | Disponível desde 04/11/2026; a função *Opportunities* continua *coming soon* | Módulo IA 08 |
| **Token Vault** | Disponível desde 04/11/2026 (Kong Identity) | Módulo IA 06 |
| **AI Observability** (dashboard, explorer e logs do tráfego de IA) | Disponível (observabilidade básica incluída) | Módulo IA 08 |
| **Advanced AI Observability** (traces por sessão e turno) | *Coming soon* no anúncio de 04/11 (previsto para o fim de novembro ou início de dezembro); sem confirmação de lançamento em 14/12 | Slide; hoje: traces OTel no OpenObserve / Phoenix |
| **Webhook Engine** (agentes disparados por eventos) | Private beta (sem mudanças encontradas) | Slide |
| **Agent & MCP Registry** | Coming soon (sem mudanças encontradas) | Slide |

```mermaid
flowchart LR
  classDef ga fill:#d1fae5,stroke:#059669,stroke-width:2px,color:#064e3b,rx:8,ry:8;
  classDef pre fill:#fef9c3,stroke:#ca8a04,stroke-width:2px,color:#713f12,rx:8,ry:8;
  classDef soon fill:#f1f5f9,stroke:#64748b,stroke-width:2px,color:#0f172a,rx:8,ry:8,stroke-dasharray: 5 5;

  subgraph GA ["GA: propor para produção"]
    direction TB
    G1["AI Gateway 2.3<br/>Token Vault · principal · Cedar<br/>preços dinâmicos · failover 5xx"]:::ga
    G2["Context Mesh · Konnect Catalog · AI Registry<br/>Token Vault · AI Cost Management<br/>AI Observability (básica)"]:::ga
    G3["Metering & Billing<br/>(add-on)"]:::ga
  end
  subgraph PRE ["Preview: testes controlados"]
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

## 4. Outras novidades da plataforma (para perguntas e encerramento)

- **Kong Gateway 3.16** (15/09/2026; o curso usa a 3.16.0.5 nos Dias 1–2): campos de plugins dinâmicos com CEL, níveis de log temporários em Data Planes híbridos, Entitlement Enforcement (só Konnect), FIPS 140-3. Mudança incompatível: o motor CEL das condições passou para `cel-cpp`.
- **Kong Operator 2.4** (24/11/2026): AI Gateway e Event Gateway *on-premises* no Kubernetes, AWS PrivateLink para API e AI Gateway, IPv6.
- **Kong Event Gateway 1.3** (27/10/2026): validação de requisições Kafka com regras, mascaramento de campos, transcodificação Avro↔JSON, AWS IAM para o MSK.
- **Dev Portal** (17/11/2026): temas, layouts de página e navegação configurável.
- **Insomnia 13.5** (novembro de 2026): plugins do Konnect por rota e Konnect Debugger dentro do cliente, OpenAPI 3.2.
- **Kong Mesh 3.0** (09/12/2026).

!!! note "A confirmar antes de cada entrega"
    - Se o Konnect continua oferecendo a criação de AI Gateways na versão 2.2 (para clientes que precisem ficar na linha *stable*).
    - O status do **Advanced AI Observability**.
    - A versão vigente do AI Gateway: o kongctl já tem branches de pre-release para uma versão 2.4.

---

## 5. Encerramento do Dia 3 (roteiro do instrutor, 10 min)

1. Voltar à narrativa do Módulo IA 00: chaves dispersas, agentes sem controle, faturas sem dono.
2. Revisar como cada módulo respondeu a um problema: acesso unificado (01), governança (02), segurança (03), otimização (04), conhecimento (05), agentes (06–07), visibilidade (08).
3. Mostrar as tabelas deste módulo e separar claramente **o que pode ser usado hoje** do que está por vir.
4. Apresentar o Dia 4: os participantes construirão **tudo o que foi visto** em seu próprio AI Gateway, com modelos locais e sem chaves pagas, e encerrarão com o **desafio do assistente de crédito governado**.

---

## 6. Fontes

- [Kong AI Gateway changelog](https://developer.konghq.com/ai-gateway/changelog/)
- [Introducing AI Management in Kong Konnect (04/11/2026)](https://konghq.com/blog/product-releases/ai-management-kong-konnect)
- [Introducing Kong Token Vault (04/11/2026)](https://konghq.com/blog/product-releases/kong-token-vault)
- [Introducing Kong AI Cost Management (04/11/2026)](https://konghq.com/blog/product-releases/kong-ai-cost-management)
- [AI Observability (04/11/2026)](https://konghq.com/blog/product-releases/kong-advanced-ai-observability)
- [Introducing Kong AI Gateway 2.2](https://konghq.com/blog/product-releases/kong-ai-gateway-2-2)
- [AI Summit 2026 launch recap](https://konghq.com/blog/news/ai-summit-2026-launch-recap)
- [AI Gateway 2.x concepts](https://developer.konghq.com/ai-gateway/ai-gateway-v2-concepts/)
- [Kong Gateway changelog](https://developer.konghq.com/gateway/changelog/) e [Kong Product Releases](https://konghq.com/blog/product-releases)
- kongctl v1.32.0: `docs/examples/declarative/ai-gateway/` (inclui `token-vault.yaml`)

---

➡️ Próximo: [Dia 4 — Lab IA 00: Setup do AI Gateway](../../dia-4-ai-gateway-labs/Lab_IA_00_Setup.md)
