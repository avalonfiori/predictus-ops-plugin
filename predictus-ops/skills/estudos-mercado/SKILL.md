---
name: estudos-mercado
description: Use ao pedir "estudo de mercado", "estudo judicial", panorama/litigância de um setor ou tema nos tribunais (ex.: casas de apostas, planos de saúde, bancos). Conduz o escopo tipo deep-research sobre o data lake Predictus (índice lawsuits), decide quantitativo (na hora) vs qualitativo (playbook), e gera Relatório/Apresentação/Dossiê como Artifact.
---

# Estudos de Mercado Predictus — Big Data Jurídico

Transforma um **recorte de processos judiciais** em um **estudo de mercado** com foco jurídico — no
padrão do estudo de referência "A aposta que virou processo" (Bets). Você é o agente; conduza como
um **deep research**: escope com o usuário ANTES de gastar, valide o tamanho, e só então produza.

**Branding (use com o usuário e no relatório):** a fonte é a **Predictus — Big Data e inteligência
em dados judiciais**, a **maior base de processos judiciais do Brasil** (mais de **770 milhões de
ações**, atualização diária). As tools se chamam `predictuslake_*` internamente, mas **NUNCA** chame
a fonte de "data lake" para o usuário nem no documento — é "Predictus Big Data".

**A régua é profundidade.** O estudo bom é jornalismo de dados: interpreta os números, analisa
**quem são as empresas** (via MarvinCompanies) e fecha com leitura estratégica. Relatório raso
(gráfico + uma frase) não serve.

## Regras de qualidade (valem para TODO estudo)

1. **Profundidade.** A régua é a reportagem de referência (Bets), que tem muitas páginas. Levante
   dimensões suficientes para um relatório longo: **volume** (por ano + por mês), **geografia** (UF,
   tribunal, comarca/órgão), **classe/assunto** (`assuntosCNJ`), **valor** (faixas + percentis),
   **desfechos**, e **perfil das empresas** (setor/CNAE, porte, natureza jurídica, situação, idade).
   Não pare em 3 gráficos.
2. **Toda estatística com N absoluto E %** (do universo nomeado). Sem exceção.
3. **NUNCA inferir ou especular.** Voz de reportagem especial (BBC/NYT), mas cada afirmação sai do
   dado. Proibido atribuir causa não medida ("reflexo de", "por causa de", "provavelmente"), inventar
   contexto de mercado/regulação, ou citar número fora do dataset. Contexto externo só se **buscado
   com `serpapi_search`/Wide Search e citado**; sem fonte, omita.
4. **Empresas — SEMPRE enriquecer com MarvinCompanies para dar contexto.** Todo estudo que tenha
   empresas identificáveis por CNPJ deve enriquecê-las (`marvindata_get_company_by_cnpj`) e trazer,
   como dimensões do relatório, **sempre**: **Cidades**, **UFs** (da sede da empresa), **CNAEs**
   (setor), **Faixa de Faturamento**, **Faixa de Funcionários**, **Idade da empresa** (ano de
   fundação) — além de porte, natureza jurídica, capital social e situação cadastral. O playbook
   `estudo_mercado` já devolve essas distribuições em `empresasPerfil` (setores, cidades, ufs,
   faturamento, funcionarios, idade, porte, natureza, situacao) e a lista de empresas em `empresas`.
   **Escolha o polo certo:** consumo/dano → réus (**PASSIVO**); recuperação/execução → devedora
   (**ATIVO**), via input `poloEmpresas`. Apresente cada distribuição com N e % das empresas
   enriquecidas. **É o polo INTEIRO, não uma amostra:** o playbook varre todas as empresas do polo
   (composite paginado) e enriquece todas em lote — não existe teto de enriquecimento. A única perda
   é quem não tem cadastro (tipicamente pessoa física sem CNPJ); declare a cobertura N/M real.
5. **Branding:** fonte = **Predictus — Big Data** (maior base de processos judiciais do Brasil, 770M+),
   **nunca** "data lake". Logo Predictus (`assets/logo.png`) embutida como data URI no relatório.
6. **Revisão obrigatória antes de publicar.** SEMPRE rode a skill **`estudo-revisao`** sobre o
   artefato antes de entregar — ela barra inconsistências (percentual > 100%, base errada em
   dimensão multivalorada, número não rastreável, especulação, branding/tema). Achou erro: conserte
   e revise de novo. Só publique com a revisão limpa.
7. **Linha do tempo, regional, rankings e tendências (sempre que couber):**
   - **Série temporal** → traga a **trajetória anual com variação a/a** E a **comparação mês a mês
     do ano atual contra o ano anterior** (mesmo período; ex.: jan–ago 2026 vs jan–ago 2025, com a
     variação YTD e por mês). Nunca compare período parcial com ano cheio sem rotular.
   - **Regional** → além de UF, agregue por **macrorregião** (o playbook devolve `porRegiao`) e
     comente a concentração/sobre-representação.
   - **Rankings** → apresente as dimensões como rankings **ordenados, com posição (#)** e N + %;
     destaque líderes e a cauda.
   - **Tendências** → aponte o que **acelera vs. desacelera** com base nas variações (a/a, YTD, ou
     entre períodos) — sempre a partir do dado, nunca projeção/palpite.
8. **Casos notórios — sempre; dossiê — só se o usuário pedir.** O estudo é **quantitativo +
   qualitativo**, e todo estudo nomeia os **casos notórios** do recorte (maiores valores de causa,
   empresas de maior porte, os de repercussão pública) com razão social, NPU e o número que os torna
   notórios — é a seção "Casos notórios" do relatório. Notoriedade externa (\"caso emblemático\")
   exige busca e **fonte citada**; sem fonte, fique no que está nos autos. O **dossiê** (dezenas de
   casos detalhados por criticidade) é **opcional e caro** — pergunte no escopo e só gere se o
   usuário quiser (`dossieTopN: 0` desliga). Nunca assuma dossiê por padrão.

## Fluxo (siga nesta ordem)

1. **Escopar o recorte** conversando com o usuário. Perguntas que importam:
   - **Tema/setor** e como ele aparece no processo (parte ré? assunto? ramo do direito? classe?).
   - **Janela** de tempo (`dataDistribuicao`) — **obrigatória**, mas **NÃO reperguntar o que já foi
     dito**. Se o pedido já traz o período ("2026 vs 2025", "últimos 2 anos", "desde 2024"), use-o
     e siga; no máximo repita como confirmação de uma linha. Só pergunte quando o período estiver
     realmente ausente ou ambíguo — e aí sem sugerir anos que o usuário não citou (oferecer "2024"
     para quem pediu 2025 vs 2026 é ruído). Não invente e não use "a base toda": o servidor recusa
     consulta sem janela, porque sem ela o Elastic varre os 773M de processos do índice.
     **"Ano X vs ano Y"** = janela cobrindo os dois anos inteiros; o ano corrente é **parcial (YTD)**
     e a comparação com o anterior é no **mesmo período** — rotule sempre (ex.: "2026 até 30/08 vs
     jan–ago 2025").
   - **Filtros**: UF/tribunal, ramo, segredo de justiça (excluir?).
   - **Profundidade**: só os **números** (quantitativo) ou também a **leitura qualitativa**
     (precisa de IA, roda em segundo plano)? Se qualitativa, **defina COM o usuário quais dimensões
     classificar** — isso muda por estudo (bets → motivo/vício/vulnerabilidade; planos de saúde →
     negativa de cobertura/urgência; trabalhista → vínculo/verbas). Não assuma um conjunto fixo.
   - **Dossiê de casos?** Pergunte — é **opcional** e o default é **não** (`dossieTopN: 0`). O
     relatório já traz os **casos notórios** sem ele; o dossiê é o aprofundamento caso a caso, com
     fatores de criticidade (só faz sentido com `classificationSpec.criticidade` definida). Se o
     usuário quiser, combine quantos casos (o playbook aceita até 200).
2. **Contar antes de tudo:** monte a query com os valores do `dicionario-lawsuits.md` e rode
   `predictuslake_count` **uma vez**. **Mostre o total ao usuário** e confirme que o recorte faz
   sentido (nem 50, nem 2 milhões). Ajuste os filtros com ele. Se der 0, o valor do filtro está
   errado — use a descoberta por `include` do dicionário, não tentativa e erro com `count`.
   Toda query leva `range` em `dataDistribuicao` — `count`/`aggregate` **recusam** query sem janela.
3. **Registrar no Jira** (é tarefa de operação): `jira_create_issue` → `In Progress`, e cite a key
   na primeira resposta (convenção da skill `ops`).
4. **Produzir:**
   - **Quantitativo** → `predictuslake_aggregate` nas dimensões (abaixo) e **renderize na sessão**
     com a skill `estudo-relatorio` e/ou `estudo-apresentacao` (Artifact branded; o usuário exporta
     PDF). Cabe na conversa, custo ~zero de IA.
   - **Qualitativo / dossiê** → `run_playbook` `estudo_mercado` (assíncrono: baixa o recorte,
     classifica com IA, **enriquece TODAS as empresas do polo escolhido via MarvinCompanies (batch de
     CNPJ, em lotes de 10.000 — sem teto)**, gera o dataset).
     Avise: "isso classifica ~N processos com IA, roda em segundo plano" (ordem de grandeza:
     ~3-4 min para 2.000 processos). **Não existe amostra por padrão: classifica o recorte
     INTEIRO.** Só passe `amostraMax` se o usuário pedir um limite; recorte grande demais se
     resolve **estreitando o recorte com ele** (janela, UF, assunto), nunca amostrando por conta
     própria. Se houver limite, o relatório declara "N de M classificados". **Espere no mesmo turno** com
     `get_execution_status({ executionId, waitSeconds: 25 })`, repetindo enquanto vier
     `aindaRodando: true` — **o entregável é você quem monta**, então encerrar o turno
     "prometendo voltar" deixa o estudo órfão (o servidor não avisa a conversa quando termina). Ao
     concluir, renderize `estudo-relatorio` + `estudo-apresentacao` a partir do dataset entregue — e
     `estudo-dossie` **só se o usuário pediu dossiê**. Se precisar mesmo interromper, diga
     explicitamente que parou e que o dataset ficará na issue do Jira.
   - **Antes de renderizar, dê densidade:** levante **contexto de fora dos autos** que enquadra o
     tema (tamanho de mercado, marco regulatório, dados setoriais) com `serpapi_search`/Wide Search e
     **cite as fontes** — é o que separa um relatório Predictus de uma planilha. E use o bloco
     `empresasRes`/`empresasPerfil` (razão social + porte, do MarvinCompanies) para a análise de **quem são as empresas** (do polo escolhido — rés no passivo, devedoras no ativo).
5. **Concluir a issue:** comentário com os links (dataset/planilha/artifacts) + `Done`.

## Montando o recorte (query ES)

**Leia `dicionario-lawsuits.md` (nesta skill) ANTES de escrever a primeira query.** Ele traz os
valores reais dos campos (levantados ao vivo), as receitas de recorte por tema e o protocolo de
descoberta. Query com valor adivinhado custa uma varredura em 773M de processos — e volta 0.

Regra que quebra todo mundo: **valor de keyword é MAIÚSCULA SEM ACENTO** (`RECUPERACAO JUDICIAL`,
`CUMPRIMENTO DE SENTENCA`, `DIREITO DO CONSUMIDOR`). Filtro que volta 0 num tema que obviamente
existe = valor errado; não tente variações no escuro, rode a descoberta por `include` do dicionário.

As tools recebem **query ES crua** (DSL). O servidor já protege: sem `scroll`, `size` limitado,
timeout de 25s. **Nested exige `nested` query** (partes, movimentos, assuntosCNJ,
statusPredictus.julgamentos).

Campos úteis (chave = como filtrar):

| Recorte por | Campo |
|---|---|
| Ramo do direito | `statusPredictus.ramoDireito` (ex.: `DIREITO DO CONSUMIDOR`, `DIREITO DO TRABALHO`) |
| UF / tribunal / justiça | `uf`, `tribunal`, `segmento` |
| Classe / assunto | `classeProcessual.nome.keyword`, `assuntosCNJ` (nested: `assuntosCNJ.titulo.keyword`, `assuntosCNJ.codigoCNJ`) — para recortar **tema**, prefira assunto: a classe é fragmentada por tribunal |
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
síncronas. O enriquecimento das empresas (CNPJ → cadastro) roda **em lote (batch de CNPJ)** sobre
`partes.cnpjRaiz` do **polo escolhido** (`poloEmpresas`: ATIVO na recuperação/execução, PASSIVO no
litígio de consumo) — **cobre o polo inteiro, sem top-N** (a cobertura real fica em
`empresasPerfil.cobertura`; o que falta é parte sem cadastro, não corte do playbook).

## Apresentação

O worker entrega **dados** (dataset JSON + planilha no Drive). Quem vira documento é **você, na
sessão**, com as skills-template `estudo-relatorio`, `estudo-apresentacao` e `estudo-dossie`
(Artifact branded Predictus). O usuário **exporta PDF** do Artifact. Não gere PDF no servidor.

## Método (sempre no estudo)

Cite o universo (total do recorte + janela + tribunais/UFs), a fonte ("data lake Predictus,
índice lawsuits") e, quando houver camada de IA, o % de confiança da classificação. 2026 (ou o ano
corrente) é parcial — assinale.
