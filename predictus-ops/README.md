# Predictus Ops — Plugin (Cowork / Desktop / Claude Code)

Pacote com **skills** + **connector MCP remoto**. Auth do connector: **OAuth no browser** (login Predictus).

> **Distribuição:** este diretório é a fonte da verdade, mas o cliente instala pelo repo
> **público** `PredictusOps/predictus-ops-plugin` (só o plugin, sem segredo).
> Sincronize com `npm run publish:plugin -- --push` após qualquer alteração aqui.

## Instalar (cliente)

### Cowork / Claude Desktop
1. Customize → Plugins → Add marketplace → `PredictusOps/predictus-ops-plugin`
2. Install **predictus-ops**
3. **Connect** no connector MCP → browser abre login Predictus → Autorizar
4. Skills (`ops`, `ping`, `setup`) + tools ficam disponíveis

### Claude Code
```
/plugin marketplace add PredictusOps/predictus-ops-plugin
/plugin install predictus-ops@predictus
```
A URL do MCP já vem embutida no `.mcp.json` (`https://predictus-agent-ops-7a6959015ef9.herokuapp.com/mcp`) —
o cliente não configura nada. Só autentica quando o Claude pedir Connect/Authenticate.

Para apontar para outro ambiente (dev/staging), edite `url` em `.mcp.json` diretamente
(a UI de "conector personalizado" do claude.ai não resolve sintaxe de shell tipo
`${VAR:-default}` — precisa ser uma URL literal começando com `https://`).

### Conta de usuário
Admin cria o usuário (sem self-signup):
```bash
npx predictus login --url https://predictus-agent-ops-7a6959015ef9.herokuapp.com -u root
npx predictus users create -u voce
```

## Desenvolvimento / automação (PAT)
O CLI ainda emite token pessoal (`pot_*`) via `predictus login` para scripts e admin API.  
**Não** é o caminho principal do plugin no Cowork.

## Aplicações conectadas (via MCP no servidor)

| App | Modo |
|---|---|
| HubSpot | Leitura |
| Gmail / Drive / Sheets / Docs | Leitura/escrita (sem exclusão) |
| Leads WhatsApp | Leitura (opcional) |
| Predictus Wide Search | Leitura (opcional) |
| CompaniesHub / Marvin-Data / MarvinContacts | Leitura (opcional) |
| Jira | Controle |
| Web Search | Leitura |

Guardrails (policy-guard) rodam **no servidor** em toda tool-call.
