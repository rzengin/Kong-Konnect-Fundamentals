# Módulo IA 06: MCP — APIs REST como tools, bundling e ACL por agente

**Mensagem do módulo:** as APIs que o banco **já tem** são publicadas como **tools MCP sem escrever servidores MCP**. Cada agente vê e executa **apenas** as tools que seu perfil permite, e cada invocação fica auditada.

---

## 1. Conceitos

### 1.1 MCP em 2 minutos

O **Model Context Protocol (MCP)** é o padrão com o qual os agentes (Claude, Cursor, Copilot, agentes próprios) descobrem e executam ferramentas. Sobre HTTP (*Streamable HTTP*) ele fala **JSON-RPC 2.0**:

| Método | Para quê |
| :--- | :--- |
| `initialize` | Abre a sessão (devolve `Mcp-Session-Id`) |
| `tools/list` | Quais ferramentas tenho disponíveis? (nome, descrição, esquema de parâmetros) |
| `tools/call` | Executa uma ferramenta com argumentos |

O problema: se cada equipe escrever seu próprio servidor MCP, repetem-se os erros dos primeiros anos das APIs (sem autenticação, sem catálogo, sem auditoria). O AI Gateway resolve isso **na borda**.

### 1.2 Tipos de servidor MCP no AI Gateway 2.x

| `type` | O que faz | Uso típico |
| :--- | :--- | :--- |
| `conversion-only` | Converte uma **API REST** em tools MCP (cada tool define método, path e parâmetros). Não expõe rota própria | Fonte para um *listener* |
| `conversion-listener` | Igual ao anterior, mas com rota própria | Um servidor MCP por API |
| `listener` + `sources` | **MCP Server Bundling**: um único endpoint que agrega as tools de vários servidores | Um MCP corporativo por domínio ou por perfil de agente |
| `passthrough-listener` | Publica um servidor MCP **externo** atrás do gateway com autenticação, ACL e credencial do upstream | MCP de terceiros, Konnect MCP Server |
| `upstream-server` | Registra um servidor MCP externo apenas como *source* (sem rota nem auth próprias) | Fonte para um *listener* |

```mermaid
flowchart LR
  classDef agent fill:#f8fafc,stroke:#64748b,stroke-width:2px,color:#0f172a,rx:20,ry:20;
  classDef kong fill:#d1fae5,stroke:#059669,stroke-width:2px,color:#064e3b,rx:10,ry:10;
  classDef mcp fill:#ccfbf1,stroke:#0d9488,stroke-width:2px,color:#115e59;
  classDef rest fill:#f1f5f9,stroke:#475569,stroke-width:2px,color:#0f172a,rx:5,ry:5;
  classDef deny fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d;

  A1(["agente-copilot<br/>agentes-operaciones"]):::agent
  A2(["agente-consulta<br/>agentes-lectura"]):::agent

  subgraph GW ["AI Gateway · /mcp/banco (listener)"]
    L{"banco-mcp<br/>auth + ACL por tool<br/>audits"}:::mcp
    S1["core-cuentas<br/>consultar_cuenta<br/>listar_transacciones"]:::mcp
    S2["core-operaciones<br/>bloquear_cuenta"]:::mcp
    S3["mercado<br/>tipo_de_cambio"]:::mcp
  end
  GW:::kong

  R["APIs REST do core<br/>WireMock"]:::rest
  X["bloquear_cuenta invisível<br/>e 403 ao invocá-la"]:::deny

  A1 -->|"4 tools"| L
  A2 -->|"3 tools"| L
  L --> S1
  L --> S2
  L --> S3
  S1 --> R
  S2 --> R
  S3 --> R
  A2 -.-> X
```

### 1.3 Governança de tools

- `access.auth_strategies`: quem pode se conectar ao endpoint MCP (o mesmo key-auth dos modelos).
- `access.acl_attribute_type: consumer` + `default_tool_acls`: grupos habilitados para **todas** as tools do bundle.
- `tools[].access.acls`: ACL **por tool**; substitui a ACL padrão (por exemplo, `bloquear_cuenta` apenas para `agentes-operaciones`).
- Uma tool não autorizada **não aparece** em `tools/list` e sua execução é rejeitada.
- `annotations` (`read_only_hint`, `destructive_hint`, `title`): informam o agente e o humano que aprova a ação.
- `logging: {payloads: true, audits: true}`: cada *tool call* fica registrada no Analytics.

### 1.4 Catálogo e plataforma (AI Summit 2026)

| Anúncio | Status | Relação com este módulo |
| :--- | :--- | :--- |
| **Context Mesh** (APIs existentes → servidores MCP bem projetados, *code mode*) | GA | Complementa a conversão REST→MCP que aqui declaramos no AI Gateway |
| **Konnect Catalog** (registro de modelos, APIs, MCP, eventos) | GA | Onde são descobertas as APIs publicadas como tools |
| **AI Registry** | GA (novo) | Registro de ativos de IA no Konnect |
| **Agent & MCP Registry** | Coming soon (sem mudança de status em 14/12/2026) | — |
| **Token Vault** (agentes sem credenciais de longa duração) | Lançado em 04/11/2026 (parte do Kong Identity, runtime 2.3) | Ver 1.5 |

!!! note "Catálogo de APIs para IDEs (Konnect MCP Server atrás do gateway)"
    O Demo Track publica o Konnect MCP Server com um `passthrough-listener` (identidade e ACL do gateway, credencial do upstream no vault). Até o AI Gateway 2.2, a injeção de um *bearer token* por usuário para o upstream não era suportada, e esse cenário devolvia `401` do MCP do Konnect. **Com a 2.3 e o Token Vault** o `passthrough-listener` pode resolver a credencial do upstream de cada usuário (ver 1.5). No curso isso é explicado, não demonstrado: exige Kong Identity e um provedor OAuth.

### 1.5 Novidades do AI Gateway 2.3: Token Vault e governança de tools

O **Token Vault** (lançado em 04/11/2026, parte do Kong Identity) resolve o problema das credenciais dos agentes:

1. O agente chama um MCP atrás do gateway. O gateway autentica quem chama (OIDC do IdP corporativo ou Kong Identity) e o resolve para um *principal*.
2. Se esse principal ainda não tem credencial para o provedor upstream (GitHub, Slack, Atlassian, Salesforce...), o gateway devolve um link de cadastro e o usuário conclui o consentimento OAuth do provedor.
3. O gateway cifra o token com uma chave que só os Data Planes têm e o guarda no Kong Identity. O Konnect armazena o envelope cifrado, mas não consegue abri-lo.
4. A partir daí, em cada chamada autorizada o gateway aplica as policies, decifra a credencial em memória e a injeta na requisição. **O agente nunca vê o token**, e revogar o acesso de um usuário é imediato porque a policy é avaliada antes.

No runtime 2.3 isso é implementado pelo `ai-mcp-proxy` (bloco `auth.token_vault`) e pelos plugins `token-vault-callback-handler`, `token-vault-exchange` e `token-vault-credential-manager` (console *self-service* onde cada usuário conecta ou desconecta suas contas). No kongctl (≥ 1.22.0) a declaração é assim (exemplo oficial `docs/examples/declarative/ai-gateway/token-vault.yaml` do repositório do kongctl):

```yaml
ai_gateways:
  - ref: support
    name: support
    display_name: Support
    min_runtime_version: "2.3"
    datastores:
      - ref: credential-store
        name: credential-storage
        display_name: Credential storage
        type: token-vault
        config:
          directory: support-credentials
          current_version: v1
          keys:
            - version: v1
              key: !secret {source: !env TOKEN_VAULT_ENCRYPTION_KEY}
    mcp_servers:
      - ref: support-mcp
        name: support-mcp
        display_name: Support MCP
        type: passthrough-listener
        config:
          url: https://mcp.example.com/mcp
          route:
            paths: [/support-mcp]
        datastores:
          - name: !ref credential-store#name
        token_vault:
          provider: upstream-credentials
```

Outras novidades da 2.3 para MCP:

- **ACL condicionais:** `allow_when` / `deny_when` com expressões CEL em `default_acl` e na ACL de cada tool (atributos do principal, consumer groups, headers).
- **Rate limiting por método e por tool** (`rate_limiting`, janelas de 1 s, 60 s, 1 h ou 1 dia) nos listeners `conversion-listener` e `passthrough-listener`.
- **OpenID Connect com *Protected Resource Metadata* (RFC 9728):** os clientes MCP descobrem sozinhos o servidor de autorização.

!!! warning "Fora dos labs"
    O Token Vault precisa do Kong Identity, de um IdP e de apps OAuth nos provedores upstream; por isso é mostrado como conceito e configuração, não como laboratório. Em um PoC com um banco, planeje-o com a equipe de identidade desde o início.

---

## 2. Configuração (kongctl)

Arquivo: `workshop-assets/dia-4/config/lab_06_mcp.yaml` (trecho).

```yaml
ai_gateway_mcp_servers:
  - ref: core-operaciones
    ai_gateway: !ref lab-ai-gw#id
    type: conversion-only
    name: core-operaciones
    display_name: Core bancario — operaciones
    config:
      url: http://wiremock:8080
    tools:
      - name: bloquear_cuenta
        description: Bloquea preventivamente una cuenta y suspende las transferencias salientes.
        method: POST
        path: /core/v1/cuentas/{cuenta_id}/bloqueo
        annotations: {title: Bloquear cuenta, read_only_hint: false, destructive_hint: true}
        access:
          acls:
            allow: [agentes-operaciones]
        parameters:
          - {name: cuenta_id, in: path, required: true, description: Número de cuenta, schema: {type: string}}

  - ref: banco-mcp                           # bundling
    ai_gateway: !ref lab-ai-gw#id
    type: listener
    name: banco-mcp
    display_name: Banco Demo — MCP corporativo
    sources: [core-cuentas, core-operaciones, mercado]
    access:
      acl_attribute_type: consumer
      auth_strategies: [!ref lab-key-auth#name]
      default_tool_acls:
        allow: [agentes-operaciones, agentes-lectura]
    config:
      route:
        paths: [/mcp/banco]
        methods: [GET, POST, DELETE]
      logging: {payloads: true, audits: true}
```

---

## 3. Roteiro de Demonstração (Passo a Passo)

```bash
./workshop-assets/dia-4/scripts/aplicar.sh 06
source ~/.kong-workshop/aigw-lab/.env.generated
MCP=http://localhost:8010/mcp/banco
mcp() { python3 workshop-assets/dia-4/scripts/mcp_client.py "$@"; }   # cliente MCP mínimo (stdlib)
```

Ou tudo guiado: `./run_all_demos_dia3.sh` → opção **Módulo IA 06**.

### Demonstração 1: A API original NÃO é MCP (3 min)

```bash
curl -s http://localhost:8089/core/v1/cuentas/1001 | jq .
```

É REST puro (o WireMock simula o core bancário). Ninguém escreveu um servidor MCP.

### Demonstração 2: Endpoint MCP protegido (2 min)

```bash
mcp $MCP "" list
# {"http": 401, ...}
```

### Demonstração 3: Bundling + visibilidade por perfil (10 min)

```bash
mcp $MCP "$AIGW_KEY_AGENTE_COPILOT" list
# {"http": 200, "tools": ["consultar_cuenta", "listar_transacciones", "bloquear_cuenta", "tipo_de_cambio"]}
mcp $MCP "$AIGW_KEY_AGENTE_CONSULTA" list
# {"http": 200, "tools": ["consultar_cuenta", "listar_transacciones", "tipo_de_cambio"]}
```

**O que mostrar:** um único endpoint agrega 3 servidores (4 tools). O agente somente leitura **não vê** a tool destrutiva.

### Demonstração 4: Execução governada (10 min)

```bash
mcp $MCP "$AIGW_KEY_AGENTE_CONSULTA" call listar_transacciones '{"cuenta_id":"1001"}' | jq -r '.result.content[0].text'
mcp $MCP "$AIGW_KEY_AGENTE_CONSULTA" call bloquear_cuenta '{"cuenta_id":"1001"}'     # rejeitada
mcp $MCP "$AIGW_KEY_AGENTE_COPILOT"  call bloquear_cuenta '{"cuenta_id":"1001"}'     # 200: BLOQUEADA
```

Konnect → **Analytics**: cada *tool call* com consumer, tool, latência e payload (auditoria).

### Demonstração 5: Conectar um cliente MCP real (5 min)

Qualquer cliente MCP com transporte HTTP usa a URL do gateway e a API key do agente. Exemplos:

```bash
# Claude Code
claude mcp add --transport http banco http://localhost:8010/mcp/banco --header "apikey: $AIGW_KEY_AGENTE_CONSULTA"
```

```json
{
  "mcpServers": {
    "banco": {
      "url": "http://localhost:8010/mcp/banco",
      "headers": { "apikey": "<API key del agente>" }
    }
  }
}
```

---

## 4. O que destacar (bancos e serviços financeiros)

!!! success "Mensagens-chave"
    - **Agência controlada (OWASP LLM06):** as ações destrutivas (bloquear contas, movimentar fundos) ficam restritas a agentes autorizados e marcadas como `destructive_hint` para exigir aprovação humana no cliente.
    - **Reaproveitar o investimento em APIs:** o core já expõe APIs REST governadas; convertê-las em tools é configuração, não um projeto novo com seu próprio ciclo de segurança.
    - **Um MCP corporativo por perfil:** o *bundling* evita que cada agente se conecte a N servidores com N credenciais.
    - **Auditoria completa:** quem (agente/consumer) executou qual tool, com quais argumentos e quando: evidência para risco operacional e para o regulador.
    - **Roadmap da plataforma:** Konnect Catalog e Context Mesh (GA) para descobrir e projetar os MCP; Token Vault (lançado em novembro de 2026) para que os agentes não tenham credenciais de longa duração, e Agent & MCP Registry (coming soon) para o ciclo de vida deles.

---

➡️ Prática: [Lab IA 06 — MCP](../../dia-4-ai-gateway-labs/Lab_IA_06_MCP.md)
