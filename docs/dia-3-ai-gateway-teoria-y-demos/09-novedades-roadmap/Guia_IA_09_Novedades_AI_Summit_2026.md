# Módulo IA 09: Novedades de AI Gateway 2.3, AI Management en Konnect y roadmap

**Mensaje del módulo:** qué se anunció, **en qué estado está** (GA, tech preview, early access, private beta, coming soon) y dónde lo vimos en el curso. Estado al **14/12/2026** (versión anterior del módulo: 05/10/2026).

!!! warning "Regla para hablar de roadmap con clientes"
    Sólo lo marcado como **GA** se puede proponer para producción. *Tech preview*, *early access* y *private beta* son para pruebas controladas; *coming soon* es intención de producto sin fecha comprometida. No presentar ninguna funcionalidad que no figure en estas tablas.

---

---

## 1. Kong AI Gateway 2.3 (la versión del curso)

AI Gateway **2.3.0** se publicó el **04/11/2026**, con parches 2.3.1 (10/11), 2.3.2 (19/11) y **2.3.3** (30/11). Imagen del curso: `kong/kong-ai-gateway:2.3.3`. Requiere `kongctl` ≥ 1.22.0 (recomendado: la última, 1.32.0 al 14/12/2026). La rama **2.2** sigue como *stable* con el parche **2.2.3**; **2.2.0 no debe usarse**: los parches 2.2.1 a 2.2.3 corrigen, entre otros, CVE-2026-92443 (la caché semántica podía servir respuestas autenticadas a otros usuarios), CVE-2026-125092 (el fragmento `#` podía alterar el ruteo y la selección de plugins), CVE-2026-125019 y CVE-2026-125088 (privilegios en la Admin API) y CVE-2026-111497 (Brotli).

| Novedad | Versión | Estado | Dónde se ve en el curso |
| :--- | :---: | :--- | :--- |
| **Token Vault**: credenciales upstream por usuario sin que el agente las vea (`ai-mcp-proxy` `auth.token_vault`, plugins `token-vault-*`) | 2.3 | GA (parte de Kong Identity) | Módulo IA 06 (concepto y configuración) |
| Políticas por **principal** de Kong Identity (`ai-rate-limiting-advanced` match `principal`, `custom_key` con CEL; `rate-limiting-advanced` `identifier: principal`) | 2.3 | GA | Módulo IA 02 (concepto) |
| Plugin **`access-policy-engine`** (políticas Cedar del principal; `CallModel`, `CallTool`) | 2.3 | GA | Módulo IA 02 (concepto) |
| ACL de tools MCP con `allow_when` / `deny_when` (CEL) y **rate limiting por método y por tool** | 2.3 | GA | Módulo IA 06 |
| **Precios dinámicos** (`dynamic_pricing`), costo de tools del proveedor, etiquetas `ai-cost-*` | 2.3 | GA | Módulo IA 08 |
| `failover_criteria`: `http_5xx` y 4xx específicos | 2.3 | GA | Módulo IA 01 · Lab IA 01 (`chat-resiliente`) |
| Proveedores: Baseten, APIs nativas de Bedrock Runtime, Bedrock Mantle, passthrough de Gemini/Vertex Interactions, `vpc_endpoint` de Bedrock | 2.3 | GA | Módulo IA 01 (mención) |
| `log_blocked_content` en guardrails y `log_sanitization` en plugins de logging | 2.3 | GA | Módulo IA 03 · Lab IA 03 (extensión opcional) |
| OIDC: *actor token*, On-Behalf-Of de Entra ID, *Protected Resource Metadata* (RFC 9728) | 2.3 | GA | Módulos IA 06 y 07 |
| OpenTelemetry: `metrics.enable_credential_attribute` / `enable_principal_attribute` | 2.3 | GA | Módulo IA 08 |
| Imágenes sobre Ubuntu 26.04 y RHEL 10 (reemplazan Ubuntu 24.04 y RHEL 9) | 2.3 | — | Lab IA 00 (imagen del DP) |
| **Cambios incompatibles:** `ai-nvidia-nemo-guardrail` (prefijo de auth vacío por defecto) y `graphql-proxy-cache-advanced` (`cache_control: true` por defecto) | 2.3 | — | Módulo IA 03 (NeMo) |

---

## 2. Lo que ya venía de AI Gateway 2.1 y 2.2 (sigue vigente)

| Novedad | Versión | Estado | Dónde se ve en el curso |
| :--- | :---: | :--- | :--- |
| Policies custom publicadas desde el Control Plane (`ai_gateway_custom_policies`, `type: streaming`) | 2.2 (en 2.1, streaming de plugins) | GA (beta en kongctl) | Módulo IA 08, demo 4 |
| Modo **passthrough** (`formats: [{type: passthrough}]`) | 2.2 | GA | Módulo IA 01 · Lab IA 01 |
| Compresión con **Headroom** (`ai-prompt-compressor`, `provider: headroom`) | 2.2 | Tech preview | Módulo IA 04, demo 3 (instructor) |
| `ai-rate-limiting-advanced`: match por **credencial** y por servicio | 2.2 | GA | Módulo IA 02 · Lab IA 02 |
| Ventanas calendario y presupuesto por **costo** (`tokens_count_strategy: cost`) | 2.x | GA | Módulo IA 02 · Lab IA 02 |
| Precios **por modalidad** (`input_cost_list` con `modal: text/image/audio/video`), cache read/write | 2.1 | GA | Módulo IA 01 (`demo_20_modelos_comerciales.yaml`) |
| MCP Server **Bundling** (`type: listener` + `sources`) con ACL por tool | 2.x | GA | Módulo IA 06 · Lab IA 06 |
| Policy `condition` (expresiones) y `acl` con `allow_when` / `deny_when` (CEL) | 2.1 | GA | Módulo IA 02 (concepto) |
| Varios alias por modelo (`route.model.values`) | 2.1 | GA | Lab IA 01 (ejercicio) |
| Skills API (OpenAI / Anthropic, `type: api`, `capabilities: [skills]`) | 2.2 | GA | — |
| Proveedor Typesafe/Jev (capability `decisions`) | 2.2 | GA | — |
| Proveedores Kimi, Microsoft Foundry (`azure` + `foundry`), SageMaker | 2.x | GA | Módulo IA 01 (mención) |
| AWS IAM / SigV4 para Bedrock AgentCore | 2.2 | GA | Módulo IA 07 (mención) |
| MCP `passthrough-listener` (proxy de un MCP externo con auth, ACL y credencial del upstream) | 2.x | GA | Módulo IA 06 (concepto y limitación conocida) |
| Policy **Metering & Billing** (`metering-and-billing`, `meter_ai_token_usage`) | 2.x | GA (add-on de Konnect) | Módulo IA 08, demo 5 (opcional) |
| OpenTelemetry con mTLS (`client_certificate`) y atributos OpenInference | 2.2 | GA | Módulo IA 08 · Lab IA 08 (OTel sin mTLS) |
| Imágenes distroless y FIPS 140-3 (`-fips-140-3`) | 2.2 | GA | — |
| CP y DP deben tener **exactamente** la misma versión | 2.2 | — | Módulo IA 00 · Lab IA 00 |

---

## 3. AI Management en Konnect y AI Summit 2026: estado actualizado

El **04/11/2026** Kong presentó **AI Management en Kong Konnect**: AI Cost Management, Token Vault, Context Mesh y observabilidad básica de IA, **incluidos con Kong AI Gateway en Konnect, sin SKU aparte**.

| Anuncio | Estado al 14/12/2026 | Cómo mostrarlo |
| :--- | :--- | :--- |
| **Context Mesh** (APIs y MCP existentes → servidores MCP gobernados, *code mode*, *composites*) | GA, incluido con AI Gateway en Konnect | Complemento del Módulo IA 06 |
| **Konnect Catalog** y **AI Registry** (APIs, MCP y activos de IA) | GA | UI de Konnect |
| **AI Cost Management** (catálogo de precios, atribución por equipo/harness/app, presupuestos, tablero) | Disponible desde el 04/11/2026; la función *Opportunities* sigue *coming soon* | Módulo IA 08 |
| **Token Vault** | Disponible desde el 04/11/2026 (Kong Identity) | Módulo IA 06 |
| **AI Observability** (dashboard, explorer y logs de tráfico de IA) | Disponible (observabilidad básica incluida) | Módulo IA 08 |
| **Advanced AI Observability** (trazas por sesión y turno) | *Coming soon* en el anuncio del 04/11 (previsto para fines de noviembre o inicios de diciembre); sin confirmación de lanzamiento al 14/12 | Slide; hoy: trazas OTel en OpenObserve / Phoenix |
| **Webhook Engine** (agentes disparados por eventos) | Private beta (sin cambios encontrados) | Slide |
| **Agent & MCP Registry** | Coming soon (sin cambios encontrados) | Slide |

```mermaid
flowchart LR
  classDef ga fill:#d1fae5,stroke:#059669,stroke-width:2px,color:#064e3b,rx:8,ry:8;
  classDef pre fill:#fef9c3,stroke:#ca8a04,stroke-width:2px,color:#713f12,rx:8,ry:8;
  classDef soon fill:#f1f5f9,stroke:#64748b,stroke-width:2px,color:#0f172a,rx:8,ry:8,stroke-dasharray: 5 5;

  subgraph GA ["GA: proponer para producción"]
    direction TB
    G1["AI Gateway 2.3<br/>Token Vault · principal · Cedar<br/>precios dinámicos · failover 5xx"]:::ga
    G2["Context Mesh · Konnect Catalog · AI Registry<br/>Token Vault · AI Cost Management<br/>AI Observability (básica)"]:::ga
    G3["Metering & Billing<br/>(add-on)"]:::ga
  end
  subgraph PRE ["Preview: pruebas controladas"]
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

## 4. Otras novedades de la plataforma (para preguntas y cierre)

- **Kong Gateway 3.16** (15/09/2026; el curso usa 3.16.0.5 en los Días 1–2): campos de plugins dinámicos con CEL, niveles de log temporales en Data Planes híbridos, Entitlement Enforcement (sólo Konnect), FIPS 140-3. Cambio incompatible: el motor CEL de las condiciones pasó a `cel-cpp`.
- **Kong Operator 2.4** (24/11/2026): AI Gateway y Event Gateway *on-premises* en Kubernetes, AWS PrivateLink para API y AI Gateway, IPv6.
- **Kong Event Gateway 1.3** (27/10/2026): validación de peticiones Kafka con reglas, enmascaramiento de campos, transcodificación Avro↔JSON, AWS IAM hacia MSK.
- **Dev Portal** (17/11/2026): temas, layouts de página y navegación configurable.
- **Insomnia 13.5** (noviembre de 2026): plugins de Konnect por ruta y Konnect Debugger dentro del cliente, OpenAPI 3.2.
- **Kong Mesh 3.0** (09/12/2026).

!!! note "Pendiente de confirmar antes de cada entrega"
    - Si Konnect sigue ofreciendo la creación de AI Gateways en versión 2.2 (para clientes que deban quedarse en la rama *stable*).
    - El estado de **Advanced AI Observability**.
    - La versión vigente de AI Gateway: kongctl ya tiene ramas de pre-release para una versión 2.4.

---

## 5. Cierre del Día 3 (guion del instructor, 10 min)

1. Volver a la narrativa del Módulo IA 00: claves dispersas, agentes sin control, facturas sin dueño.
2. Repasar cómo cada módulo respondió a un problema: acceso unificado (01), gobierno (02), seguridad (03), optimización (04), conocimiento (05), agentes (06–07), visibilidad (08).
3. Mostrar las tablas de este módulo y separar claramente **lo que se puede usar hoy** de lo que viene.
4. Presentar el Día 4: los participantes construirán **todo lo visto** en su propio AI Gateway, con modelos locales y sin claves de pago, y cerrarán con el **desafío del asistente de crédito gobernado**.

---

## 6. Fuentes

- [Kong AI Gateway changelog](https://developer.konghq.com/ai-gateway/changelog/)
- [Introducing AI Management in Kong Konnect (04/11/2026)](https://konghq.com/blog/product-releases/ai-management-kong-konnect)
- [Introducing Kong Token Vault (04/11/2026)](https://konghq.com/blog/product-releases/kong-token-vault)
- [Introducing Kong AI Cost Management (04/11/2026)](https://konghq.com/blog/product-releases/kong-ai-cost-management)
- [AI Observability (04/11/2026)](https://konghq.com/blog/product-releases/kong-advanced-ai-observability)
- [Introducing Kong AI Gateway 2.2](https://konghq.com/blog/product-releases/kong-ai-gateway-2-2)
- [AI Summit 2026 launch recap](https://konghq.com/blog/news/ai-summit-2026-launch-recap)
- [AI Gateway 2.x concepts](https://developer.konghq.com/ai-gateway/ai-gateway-v2-concepts/)
- [Kong Gateway changelog](https://developer.konghq.com/gateway/changelog/) y [Kong Product Releases](https://konghq.com/blog/product-releases)
- kongctl v1.32.0: `docs/examples/declarative/ai-gateway/` (incluye `token-vault.yaml`)

---

➡️ Siguiente: [Día 4 — Lab IA 00: Setup del AI Gateway](../../dia-4-ai-gateway-labs/Lab_IA_00_Setup.md)
