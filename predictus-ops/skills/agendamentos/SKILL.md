---
name: agendamentos
description: Use when the user asks for a lead list — now, once in the future, or recurring ("toda segunda", "todo dia 1") — or asks about the status of a list they requested
---

# Agendamentos de lista

Toda solicitação de lista vira uma **config estruturada salva**. Você traduz o pedido em linguagem
natural, **confirma com o usuário** e só então cria. A rodada executa essa config — duas segundas
seguidas produzem o mesmo recorte.

## 1. Traduzir e confirmar

Antes de chamar `schedules_create`, mostre o que entendeu e peça confirmação:

```
Vou criar:
  Título:      Diretores de RH — varejo SP
  Quando:      toda segunda, 08:00 (UTC)
  Filtros:     cargo "Diretor de RH", indústria "Varejo", cidade "São Paulo"
  Máximo:      200 por rodada
  Não repetir: quem já está no HubSpot; quem já foi entregue ao time
  Entrega:     planilha + e-mail para você
Confirma?
```

Nunca invente filtros. Se o pedido não tem nenhum filtro substantivo (cargo, indústria, país,
cidade, empresa...), pergunte — a geração falha sem pelo menos um.

**Cargo entra expandido em variações**, nunca literal: português e inglês, gênero, sigla e
extenso, sinônimos. Como o agendamento roda por semanas, um filtro estreito custa caro — repete
o mesmo recorte pobre em toda rodada. Mostre a lista de variações na confirmação, para o usuário
cortar o que não quiser. Números e regras na skill `ops`.

## 2. Escolher o modo

| Usuário disse | `mode` | Campo |
|---|---|---|
| "quero agora", "me traz" | `now` | — (roda imediatamente, devolve `executionId`) |
| "sexta que vem", "dia 20" | `once` | `runAt` ISO 8601 |
| "toda segunda", "todo mês" | `recurring` | `cron` de 5 campos |

**Cron é UTC.** O Brasil é UTC−3: "toda segunda às 8h de Brasília" é `0 11 * * 1`. Diga o horário
local ao confirmar, para o usuário não ser surpreendido.

**Sempre devolva a issue do Jira junto da confirmação.** `schedules_create` responde só com o
agendamento — a issue de cada rodada nasce no worker, segundos depois. No modo `now`, use o
`executionId` retornado e faça o primeiro `marvincontacts_get_list` em ~10s: o `jiraUrl` já vem.
Nos modos `once`/`recurring`, diga qual é o próximo horário e que a issue aparece quando a rodada
começar — e cite o link assim que ela existir. Sem o número da issue o usuário não tem como
acompanhar nem cobrar; é ele que fecha o ciclo, não a planilha.

## 3. Regras de dedupe

Ligadas por padrão, e é isso que você deve recomendar:

- `skipIfInHubspot` — descarta quem já é contato no CRM
- `skipIfAlreadyDelivered` — descarta quem já foi entregue em **qualquer** lista do time

Só desligue se o usuário pedir explicitamente ("quero a lista completa, mesmo repetindo").

## 4. Ao entregar, mostre o funil

O resultado sempre traz o caminho, não só o total:

> 127 descobertos → 12 já entregues → 43 já no HubSpot → **72 novos**. Planilha: <link>

Isso é o que distingue "o filtro está estreito" de "o dedupe está funcionando". Nunca reporte só
o número final.

Se vier **0 novos**, não é erro: significa que tudo já era conhecido. Diga isso, e se o resumo
mencionar rodadas seguidas sem novidade, sugira revisar os filtros ou pausar.

## 5. Acompanhar

- `schedules_list` — o que existe, status e próxima execução
- `schedules_get` — detalhe de um
- `jira_search_issues` / `jira_get_issue` — status das rodadas; o resultado de cada uma fica
  como comentário na issue

Quando o usuário perguntar "como está minha solicitação?", use essas tools — não responda de
memória.

## 6. Editar, pausar, cancelar

- `schedules_update` — muda título, cron, filtros, teto, regras ou entrega. Mudar o cron
  recalcula a próxima execução. **Não** apaga a memória de entregas.
- `schedules_pause` / `schedules_resume` — para temporariamente, preservando a config
- `schedules_cancel` — encerra de vez

## Entrega por e-mail

Vai para o e-mail cadastrado do usuário. Se ele pedir outro destinatário, use
`delivery.emailTo` — funciona inclusive para quem não tem login. Avise que o destinatário fica
registrado na issue do Jira, porque é saída de dados da Predictus.

Se o usuário não tem e-mail cadastrado, a criação falha: peça ao admin
(`predictus users set-email -u <usuário> -e <email>`).
