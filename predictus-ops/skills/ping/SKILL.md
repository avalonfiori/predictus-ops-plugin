---
name: ping
description: Use when the user asks to "ping" the Predictus platform or verify it end-to-end — runs the ping procedure (HubSpot read + Jira issue) exactly like the platform's ping playbook
---

# Ping — prova ponta-a-ponta pelo canal Claude

Procedimento (mesmo do playbook `ping` do worker):

1. `jira_create_issue` — título: `Ping — canal Claude`, descrição: quem pediu e quando.
2. `jira_transition_issue` → `In Progress`.
3. `hubspot_list_contacts` com `limit: 1` (leitura inofensiva; prova o guardrail read-only).
4. `jira_comment_issue` — `pong — HubSpot respondeu (1 contato lido, read-only).`
5. `jira_transition_issue` → `Done`.
6. Responda ao usuário: `pong` + link da issue.

Se qualquer passo falhar: comente o erro na issue, transition → `Blocked`,
e reporte o erro ao usuário com o link.
