---
name: estudos-mercado
description: Use ao pedir "estudo de mercado", "estudo judicial", panorama/litigância de um setor ou tema nos tribunais (ex.: casas de apostas, planos de saúde, bancos). Conduz o escopo tipo deep-research sobre o data lake Predictus (índice lawsuits), decide quantitativo (na hora) vs qualitativo (playbook), e gera Relatório/Apresentação/Dossiê como Artifact.
---

# Estudos de Mercado Predictus — data lake judicial

Transforma um **recorte de processos judiciais** (índice `lawsuits`, 773M+ processos, via tools
`predictuslake_*`) em um **estudo de mercado** com foco jurídico — como o estudo das "Bets".
Você é o agente; conduza como um **deep research**: escope com o usuário ANTES de gastar, valide o
tamanho, e só então produza.

## Fluxo (siga nesta ordem)

1. **Escopar o recorte** conversando com o usuário. Perguntas que importam:
   - **Tema/setor** e como ele aparece no processo (parte ré? assunto? ramo do direito? classe?).
   - **Janela** de tempo (`dataDistribuicao`).
   - **Filtros**: UF/tribunal, ramo, segredo de justiça (excluir?).
   - **Profundidade**: só os **números** (quantitativo) ou também a **leitura qualitativa**
     (precisa de IA, roda em segundo plano)? Se qualitativa, **defina COM o usuário quais dimensões
     classificar** — isso muda por estudo (bets → motivo/vício/vulnerabilidade; planos de saúde →
     negativa de cobertura/urgência; trabalhista → vínculo/verbas). Não assuma um conjunto fixo.
2. **Contar antes de tudo:** `predictuslake_count` com a query montada. **Mostre o total ao usuário**
   e confirme que o recorte faz sentido (nem 50, nem 2 milhões). Ajuste os filtros com ele.
3. **Registrar no Jira** (é tarefa de operação): `jira_create_issue` → `In Progress`, e cite a key
   na primeira resposta (convenção da skill `ops`).
4. **Produzir:**
   - **Quantitativo** → `predictuslake_aggregate` nas dimensões (abaixo) e **renderize na sessão**
     com a skill `estudo-relatorio` e/ou `estudo-apresentacao` (Artifact branded; o usuário exporta
     PDF). Cabe na conversa, custo ~zero de IA.
   - **Qualitativo / dossiê** → `run_playbook` `estudo_mercado` (assíncrono: baixa o recorte,
     classifica com IA, gera o dataset). Avise: "isso classifica ~N processos com IA, roda em
     segundo plano". Acompanhe com `get_execution_status` (~10s). Ao concluir, renderize
     `estudo-relatorio` + `estudo-apresentacao` + `estudo-dossie` a partir do dataset entregue.
5. **Concluir a issue:** comentário com os links (dataset/planilha/artifacts) + `Done`.

## Montando o recorte (query ES)

As tools recebem **query ES crua** (DSL). O servidor já protege: sem `scroll`, `size` limitado,
timeout de 25s. **Nested exige `nested` query** (partes, movimentos, assuntosCNJ,
statusPredictus.julgamentos).

Campos úteis (chave = como filtrar):

| Recorte por | Campo |
|---|---|
| Ramo do direito | `statusPredictus.ramoDireito` (ex.: `DIREITO DO CONSUMIDOR`, `DIREITO DO TRABALHO`) |
| UF / tribunal / justiça | `uf`, `tribunal`, `segmento` |
| Classe / assunto | `classeProcessual.nome.keyword`, `assuntosCNJ` (nested: `assuntosCNJ.titulo`, `assuntosCNJ.codigoCNJ`) |
| Janela de tempo | `dataDistribuicao` (range) |
| Segredo de justiça | `eSegredoJustica` (excluir com `must_not`) |
| Parte (empresa/pessoa) | `partes` (nested: `partes.nome`, `partes.cnpjRaiz`, `partes.cpf`, `partes.polo` ATIVO/PASSIVO) |
| Valor da causa | `valorCausa.valor` (numérico) |

**Recorte por parte** (ex.: "casas de apostas em um dos polos") = `nested` em `partes`, casando
`partes.nome`/`partes.cnpjRaiz` e opcionalmente `partes.polo`. Ex.:

```jsonc
{"bool":{"filter":[
  {"nested":{"path":"partes","query":{"bool":{"must":[
    {"terms":{"partes.cnpjRaiz":["45242914","..."]}}
  ]}}}},
  {"range":{"dataDistribuicao":{"gte":"2024-01-01"}}}
],"must_not":[{"term":{"eSegredoJustica":true}}]}}
```

## Dimensões quantitativas (`predictuslake_aggregate`)

Peça `aggs` para: **por ano** (`date_histogram` em `dataDistribuicao`), **por UF/tribunal**
(`terms`), **por ramo/classe** (`terms`), **faixas de valor** (`range` em `valorCausa.valor` —
o servidor já clampa lixo: valores negativos e sentinela gigante), **veredito** (`nested` em
`statusPredictus.julgamentos` → `terms` em `tipoJulgamento`).

**Veredito — premissa a explicitar no estudo:** `tipoJulgamento` dá `PROCEDENTE`/`PARCIALMENTE
PROCEDENTE`/`IMPROCEDENTE`/`ACORDO`/`EXTINTA`. O autor (polo **ATIVO**) costuma ser o consumidor;
então procedente/parcial ≈ "autor venceu", improcedente ≈ "réu venceu". É **derivação por
agregação, não IA** — diga isso na metodologia.

## Camada qualitativa (só via playbook, assíncrono)

Qualquer dimensão que **não** é campo do índice (motivo, modalidade, vulnerabilidade, criticidade,
etc.) sai de classificação por IA sobre o texto do processo. **Não existe schema fixo** — você
define as dimensões no escopo (passo 1) conforme a finalidade do estudo e as passa ao playbook como
`classificationSpec` (id + descrição + tipo/valores de cada dimensão; e, se houver dossiê, os
fatores de criticidade com pesos). Roda no `run_playbook` `estudo_mercado`, nunca nas tools
síncronas. Enriquecimento das empresas rés (CNPJ → cadastro) usa `marvindata_get_company_by_cnpj`
sobre `partes.cnpjRaiz` do polo PASSIVO.

## Apresentação

O worker entrega **dados** (dataset JSON + planilha no Drive). Quem vira documento é **você, na
sessão**, com as skills-template `estudo-relatorio`, `estudo-apresentacao` e `estudo-dossie`
(Artifact branded Predictus). O usuário **exporta PDF** do Artifact. Não gere PDF no servidor.

## Método (sempre no estudo)

Cite o universo (total do recorte + janela + tribunais/UFs), a fonte ("data lake Predictus,
índice lawsuits") e, quando houver camada de IA, o % de confiança da classificação. 2026 (ou o ano
corrente) é parcial — assinale.
