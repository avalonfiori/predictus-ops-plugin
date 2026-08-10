# Predictus Ops — plugin Claude

Distribuição pública do plugin **predictus-ops** (skills + connector MCP).
Código-fonte da plataforma: repositório privado da Predictus.

## Instalar

**Claude Code**

```
/plugin marketplace add avalonfiori/predictus-ops-plugin
/plugin install predictus-ops@predictus
```

**Cowork / Claude Desktop**

Customize → Plugins → Add marketplace → `avalonfiori/predictus-ops-plugin` → Install **predictus-ops**.

Depois clique **Connect** no connector `predictus-ops`: o browser abre o login Predictus
(usuário criado pelo admin — não há self-signup). Autorize e as skills + tools ficam ativas.

Este repositório não contém segredo algum: o acesso às tools é autorizado por **OAuth 2.1**
no servidor da Predictus.

Versão: 0.1.0 — gerado por `scripts/publish-plugin.mjs` no repo privado. Não edite aqui.
