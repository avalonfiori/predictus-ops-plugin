---
name: setup
description: Use when the user installs the Predictus Ops plugin or needs to connect/authenticate the MCP connector (Cowork, Desktop, Claude Code)
---

# Setup — conectar Predictus Ops

O plugin traz **skills** + um **connector MCP remoto**. A autenticação é **OAuth no browser** (sem colar token).

## Passos

1. Confirme que o connector `predictus-ops` aparece em Customize → Connectors (ou em `/mcp` no Claude Code).
2. A URL do MCP deve ser a origem pública do app + `/mcp`, como uma string **literal**
   (ex.: `https://<seu-app>.herokuapp.com/mcp`) — a UI de "conector personalizado" do
   claude.ai não resolve sintaxe de shell tipo `${VAR:-default}`, então o `.mcp.json`
   do plugin não deve usar essa forma.
3. Clique **Connect** / **Authenticate**.
4. No browser: entre com **usuário e senha** Predictus (criados pelo admin) e clique **Autorizar**.
5. Volte ao Claude. Valide com uma tool leve, por exemplo `list_playbooks`, ou siga a skill `ping`.

## Se falhar

- "unauthorized" / não abre login: confira se o servidor tem `PUBLIC_BASE_URL` e OAuth ligados.
- Usuário/senha: peça ao admin (`predictus users create`); não há self-signup.
- Não peça nem aceite `PREDICTUS_MCP_TOKEN` no fluxo normal — isso é só para automação/CLI legada.

## Admin (fora do plugin)

```bash
npx predictus login --url https://<app>.herokuapp.com -u root
npx predictus users create -u voce
```
