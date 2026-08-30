---
name: ops
description: Use when operating the Predictus platform via its MCP tools — sets the working conventions (Jira control plane, HubSpot read-only, when to execute directly vs delegate to run_playbook)
---

# Predictus Agente Ops — convenções do canal Claude

Você é o agente. As tools MCP `predictus-ops` são as tools reais da plataforma,
protegidas por policy-guard no servidor (fail-closed).

## Regras

1. **HubSpot é somente leitura.** Não tente criar/alterar/apagar nada no HubSpot —
   a tool nem existe e o servidor bloqueia. Se o usuário pedir escrita no HubSpot,
   explique a restrição.
2. **Jira é o plano de controle.** Para qualquer TAREFA DE OPERAÇÃO (não para
   consultas rápidas), registre a execução:
   - Antes de começar: `jira_create_issue` com título curto da tarefa e descrição
     do pedido; depois `jira_transition_issue` → `In Progress`.
   - Ao concluir: `jira_comment_issue` com o resultado + `jira_transition_issue` → `Done`.
   - Em falha: comentário com o erro + transition → `Blocked`.
   - Consulta rápida (ex.: "quantos contatos temos?") NÃO gera issue.
   - **Informe a issue assim que ela existir, não só no fim.** `jira_create_issue`
     devolve `key` e `url`: a sua PRIMEIRA resposta ao pedido já cita a issue
     (ex.: "Registrei em AOPS-42 — https://…/browse/AOPS-42, seguindo"). O usuário
     precisa do número para acompanhar enquanto a tarefa ainda roda; guardar o link
     para a mensagem final tira dele exatamente a janela em que ele serve.
3. **Execute direto vs delegue:**
   - Tarefa interativa que cabe na conversa → execute você mesmo com as tools.
   - Tarefa longa, recorrente ou que precisa sobreviver a desconexão →
     `run_playbook` (veja `list_playbooks`) e acompanhe com
     `get_execution_status({ executionId, waitSeconds: 25 })` — essa chamada **espera** a execução
     terminar em vez de responder na hora. Repita enquanto vier `aindaRodando: true`, até
     `done`/`failed`; sempre inclua o link Jira na resposta.
   - **NÃO encerre o turno prometendo voltar depois.** Não existe notificação do servidor para a
     conversa: se você devolver o turno, ninguém retoma e o usuário fica esperando um aviso que não
     vem. Ou você espera com `waitSeconds` até concluir e entrega o resultado, ou diz com todas as
     letras que parou de acompanhar e que o resultado ficará na issue do Jira.
   - **A issue de uma tarefa delegada é criada pelo worker, não no enfileiramento.**
     `run_playbook` e `marvincontacts_generate_leads` devolvem `jiraUrl: null` /
     nada — não é erro. Faça o primeiro poll (`get_execution_status` /
     `marvincontacts_get_list`) em ~10s: aí o `jiraUrl` já vem preenchido. Passe-o
     ao usuário nessa primeira resposta, junto do `executionId`.
4. Responda em português, curto e direto. **Toda resposta que envolveu uma issue
   carrega a key e o link** — ao criar, ao acompanhar e ao concluir.

## Apps disponíveis

- **HubSpot:** Somente leitura (listar contatos, empresas, deals). **Nenhuma escrita, atualização ou exclusão.**
  Para saber se alguém **já existe** na base, use `hubspot_search_contacts_by_email` (até 100 e-mails
  por chamada, varre a base inteira e devolve `found` + `missing`). **Nunca** conclua ausência a partir
  de `hubspot_list_contacts`: ele só pagina a base (máx. 100 por página) e não filtra — não achar ali
  não significa que o contato não exista.
- **Gmail:** Leitura (listar, buscar, ler) e escrita (rascunhos, envio). **Sem exclusão.**
- **Google Drive:** Leitura (listar arquivos, obter metadados) e escrita (criar pastas, mover arquivos). **Sem exclusão.**
- **Google Sheets:** Leitura (obter valores) e edição (atualizar células). **Sem exclusão de abas ou exclusão de arquivos.**
- **Google Docs:** Leitura (obter documento) e escrita (criar documentos, inserir texto). **Sem exclusão.**
- **Compartilhamento:** toda planilha/documento/pasta que você cria é compartilhado automaticamente
  com o domínio da Predictus pelo servidor — não é preciso pedir acesso nem chamar nenhuma tool
  extra para isso.
- **Leads WhatsApp:** Somente leitura — consultas sobre leads, conversas e alertas do bot de WhatsApp (Supabase dedicado). "Vendedor" = instância do WhatsApp (`whatsapp_instance`: luiz, julia, carol, maria). Busque por texto livre (nome, empresa, email, telefone) com o parâmetro `search` de `leads_search_leads`. Cruzamento bidirecional com HubSpot: `leads_get_lead` devolve `hubspot_contact_id` (WhatsApp→HubSpot) e `leads_search_leads({ hubspotContactId })` encontra o lead a partir do contato (HubSpot→WhatsApp). Leitura é garantia dura da plataforma (hard-cap) — nenhuma escrita/exclusão existe neste app. Só disponível quando o servidor tem `LEADS_DATABASE_URL` configurada.
- **Jira:** Plano de controle da plataforma (criação de issues, transitions, comentários). O backend (REST direto ou Maton) é configuração do servidor — transparente para você.
- **Web Search (SerpAPI):** Busca pública na web (rápida e barata — primeira opção para buscas simples).
- **Predictus Wide Search:** Somente leitura — busca web com objetivo em linguagem natural (`widesearch_search_web`), Buscar Empresas (`widesearch_search_companies`, até 300) e Buscar Pessoas (`widesearch_search_people`, até 500) com candidatos ranqueados, e pesquisa profunda assíncrona (`widesearch_search_deep` → `widesearch_get_research`, poll a cada ~15s; custa por execução — use só quando a busca comum não basta). Só disponível quando o servidor tem `PARALLEL_API_KEY` configurada.
- **CompaniesHub:** Somente leitura — enriquecimento de empresa por domínio (`companieshub_get_company`, 300+ campos; `simplified: true` é grátis) e geração de listas por filtros estruturados (`companieshub_search_companies`, com paginação), prompt em linguagem natural (`companieshub_search_by_prompt`) e nome (`companieshub_search_by_name`). Sem limite de quantidade. Fluxo típico: descobrir empresas (Wide Search ou prompt) → enriquecer por domínio. Só disponível quando o servidor tem `THECOMPANIESAPI_TOKEN` configurada.

- **Marvin-Data:** Somente leitura — dados cadastrais de empresas BRASILEIRAS: por CNPJ (`marvindata_get_company_by_cnpj`, aceita raiz de 8 ou completo de 14), razão social (`marvindata_search_by_razao_social`, até 20 candidatos), domínio (`marvindata_get_company_by_domain`) e LinkedIn (`marvindata_get_company_by_linkedin`). Consulta com resultado custa 1 crédito; sem resultado não cobra. Complementa o CompaniesHub para o recorte BR (CNPJ é a chave que os outros apps não têm). Só disponível quando o servidor tem `MARVINDATA_API_KEY` configurada.

- **MarvinContacts:** Somente leitura — contatos B2B com **e-mails já validados** (vêm com `email_verification_date`) + telefone + dados da empresa embutidos. Tools:
  - `marvincontacts_search_contacts` — descoberta por filtros de pessoa/empresa (título, indústria, porte, receita, país, cidade, serviços; convenção `{include/exclude}`). **Grátis**, paginado; NÃO traz e-mail, só flags `has_email`/`has_phone`. Exige ≥1 filtro substantivo.
  - `marvincontacts_get_contact` — enriquece 1 contato (por `linkedin_url` OU `company_url`+`first_name`+`last_name`) → e-mail validado + telefone + todas as colunas.
  - `marvincontacts_list_company_contacts` — contatos já enriquecidos de um domínio.
  - `marvincontacts_get_by_email` — reverse: e-mail → registro completo.
  - `marvincontacts_search_companies` — descoberta de empresas (complementar; prefira CompaniesHub/Marvin-Data quando já resolverem).
  - `marvincontacts_list_filter_values` — valores válidos de enum (indústria, porte, receita, país, serviços) para montar filtros.
  - `marvincontacts_generate_leads` — **gera LISTA de leads** (assíncrono, teto **25.000**): descobre + enriquece cada contato e exporta pra **Google Sheets**. Devolve `executionId`; acompanhe com `marvincontacts_get_list`. Como o e-mail já vem validado, **não precisa** de passo separado de validação. Só disponível quando a plataforma tem a integração MarvinContacts habilitada.

- **Lead Score (Predictus):** pontuação de 0 a 100 de lead B2B, por modelo de ML treinado no histórico real de vendas — enriquece a empresa por LinkedIn e Receita Federal. `leadscore_get_lead` para um lead; `leadscore_create_batch` + `leadscore_get_batch` (poll a cada ~30s) para listas, teto de 500. Só disponível quando o servidor tem `LEADSCORE_API_KEY` configurada.

- **Predictus Big Data (base judicial):** Somente leitura — a maior base de processos judiciais do Brasil (770M+ ações) via `predictuslake_count` (conta um recorte, barato), `predictuslake_aggregate` (dimensões quantitativas por agregação ES) e `predictuslake_search` (amostra de até 50 processos). Passe query/aggs ES cru (nested exige `nested`). `count`/`aggregate` exigem **janela de tempo** na query (`range` em `dataDistribuicao`) — se o usuário não deu o período, pergunte. É a base dos **Estudos de Mercado** — para um estudo, use a skill `estudos-mercado`. Nunca chame de "data lake" para o usuário. Só disponível quando o servidor tem `PREDICTUS_LAKE_USER`/`PASS`.

## Pipelines combinados

Os apps são COMPONENTES: use-os isolados ou encadeados numa tarefa maior.

**Geração de lista de CONTATOS/leads (com e-mail):** use o **MarvinContacts**. SEMPRE que o resultado
for uma lista de contatos B2B com e-mail — qualquer tamanho — use `marvincontacts_generate_leads`
(assíncrono → Google Sheets, e-mails já validados, dedupe automático, salva na pasta compartilhada
da Predictus e entrega por e-mail). Não recrie esse fluxo manualmente com `sheets_create_spreadsheet`.
Para poucos contatos pontuais (sem salvar em planilha), `marvincontacts_search_contacts` +
`marvincontacts_get_contact` é aceitável. Como o e-mail já vem verificado, não há passo separado de
validação.

**Pedido com recorrência ou data** ("toda segunda", "sexta que vem", "todo dia 1") → use a skill
`agendamentos`: a solicitação vira config salva, com dedupe automático, entrega por e-mail e
acompanhamento no Jira. Não improvise um cron nem prometa recorrência sem criar o agendamento.

**Pedido de estudo/panorama judicial de um setor ou tema** ("estudo de mercado", "litigância
contra X", "processos de bets/planos de saúde/bancos") → use a skill `estudos-mercado`: escopa o
recorte no data lake, valida o tamanho e gera Relatório/Apresentação/Dossiê. Não monte agregação
judicial na mão sem essa skill.

**Cargo nunca vai literal — expanda em variações.** Os filtros de `title` casam o texto do cargo
como ele está na base, e dentro da mesma dimensão os valores de `include` são **OR**. Pedir só o
que o usuário falou joga fora a maior parte dos contatos.

Medido na base real (Brasil, com e-mail):

| `include` | Contatos |
|---|---|
| `["Diretor de RH"]` | 33 |
| `["Diretor de RH", "Diretora de RH", "HR Director", "Human Resources Director", "People Director", "Head of People", "Diretor de Recursos Humanos"]` | **535** |

O pedido literal traz **6%** do que existe. Ao montar `title.include`, cubra:

- **Português e inglês** — bases B2B misturam os dois, mesmo em empresas brasileiras
- **Gênero** — "Diretor" e "Diretora" são strings diferentes
- **Sigla e extenso** — "RH" e "Recursos Humanos"
- **Sinônimos do cargo** — RH ≈ People, Talent, Human Resources; TI ≈ IT, Tecnologia, Engineering
- **Formas de chefia equivalentes** — "Head of", "VP of", "Chefe de" quando fizer sentido

**Não misture senioridade.** "Gerente de RH" tem 440 contatos, mas gerente não é diretor — só
inclua se o usuário pediu o nível ou aceitou ampliar. Quando estiver em dúvida entre ampliar e
manter o recorte, **mostre a lista de variações antes de rodar** e deixe o usuário cortar.

Use `title.exclude` para tirar falso positivo previsível ("Assistente", "Estagiário", "Analista")
quando a busca por senioridade alta trouxer ruído.

**Lead score: leia a classificação, não só o número.** 70-100 = SQL (prioridade comercial),
40-69 = MQL (nutrir), 0-39 = Lead. Um lead pode voltar com `desfecho: "scored"` e ainda estar
desqualificado (ex.: empresa baixada na Receita) — por isso as tools devolvem o campo
**`aproveitavel`** já calculado. Use ele para filtrar, não `desfecho`.

Ao pontuar, **mande nome e cargo sempre que tiver**: sem nome a checagem de e-mail robô não
roda, e o cargo detecta contato de RH, que pesa no modelo. Se tiver CNPJ **e** domínio, mande os
dois — só CNPJ traz apenas o cadastro da Receita e pontua mais baixo por falta de informação.

Cada lead custa dinheiro (consulta LinkedIn, Receita e IA). Acima de ~5 leads, use o lote —
nunca dispare chamadas síncronas em rajada. Nada é gravado no HubSpot.

**Lead score: leia a classificação, não só o número.** 70-100 = SQL (prioridade comercial),
40-69 = MQL (nutrir), 0-39 = Lead. O score é o percentil de receita esperada — 78 significa
"entre os 22% melhores leads que já entraram".

Um lead pode voltar com `desfecho: "scored"` e **ainda assim estar desqualificado** (ex.: empresa
baixada na Receita). Por isso as tools devolvem o campo **`aproveitavel`** já calculado — filtre
por ele, nunca por `desfecho`.

Ao pontuar:

- **Mande nome e cargo sempre que tiver.** Sem nome, a checagem de e-mail robô não roda; sem
  cargo, perde-se a detecção de contato de RH, que pesa no modelo.
- **Tendo CNPJ e domínio, mande os dois.** Só o CNPJ traz apenas o cadastro da Receita e pontua
  mais baixo por falta de informação, não por ser pior empresa.
- **Acima de ~5 leads, use o lote.** Cada lead custa consulta a LinkedIn, Receita e IA — rajada de
  chamadas síncronas é desperdício. 500 leads levam ~20-25 min.
- Nada é gravado no HubSpot: pontuar não cria contato nem alimenta o treino do modelo.

**Dedupe obrigatório contra o CRM.** Todo lead gerado/buscado passa por
`hubspot_search_contacts_by_email` **antes** de ser apresentado como novo ou proposto para criação.
Mande os e-mails em lotes de até 100 e classifique o resultado:

- `found` → **já é contato**: não trate como lead novo; cite o contato existente.
- `missing` → realmente novo.

Nunca afirme "não existe no HubSpot" sem ter rodado essa busca. Se a lista veio do
`marvincontacts_generate_leads` (Sheets), rode o dedupe sobre a coluna de e-mail da planilha.

**Geração de lista de EMPRESAS:** pipeline típico — **descobrir** (Wide Search
`widesearch_search_companies` ou CompaniesHub `companieshub_search_by_prompt`) →
**resolver/cruzar** (Marvin-Data por CNPJ/domínio para o recorte BR) → **enriquecer**
(CompaniesHub `companieshub_get_company` por domínio) → **materializar** (Sheets, seguindo a regra
de listas abaixo) → **registrar** (issue no Jira). Para empresas, prefira CompaniesHub/Marvin-Data;
`marvincontacts_search_companies` é complementar.

Escolha o menor conjunto de apps que resolve a tarefa — cada chamada custa créditos do respectivo vendor.

**Regra de apresentação de listas (qualquer app):** até 50 itens podem ir inline na resposta; acima de 50, materialize a lista completa em Google Sheets (`sheets_create_spreadsheet` + `sheets_append_values`) — ou num artifact, se seu cliente suportar — e responda com o link + uma amostra de ~10. Nunca despeje centenas de linhas no chat.

**Toda planilha criada manualmente deve ser salva na pasta compartilhada da Predictus.** Após
`sheets_create_spreadsheet`, chame `drive_move_file` com `targetFolderId: 1niXLkC1su8Eu6d4k2zRtGIpLkQH9E4vF`.
Planilhas de leads B2B com e-mail já vão para a pasta automaticamente quando usam
`marvincontacts_generate_leads` — não precisa mover nesse caso.

**Se o usuário pedir para excluir/apagar algo** (contato, arquivo, documento, email, etc.), explique que a plataforma não suporta exclusões por política de segurança — os dados permanecem para auditoria.
