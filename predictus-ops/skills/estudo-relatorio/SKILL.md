---
name: estudo-relatorio
description: Use para renderizar o RELATÓRIO de um Estudo de Mercado Predictus como Artifact branded (o usuário exporta PDF). Consome o dataset/agregações e produz um relatório analítico LONGO e PROFUNDO, no padrão editorial de reportagem especial (BBC/NYT), com o design system Predictus e a logo.
---

# Relatório do Estudo de Mercado — design system + padrão editorial Predictus

Renderiza o **relatório** como **Artifact HTML branded**. Carregue **`artifact-design`** antes de
escrever o Artifact; gráficos via **`dataviz`**.

> **Régua de profundidade (não negociável):** o produto é uma **reportagem especial de dados** — do
> tamanho do estudo de referência `A aposta que virou processo` (Bets), que tem **muitas páginas**.
> Escreva **prosa longa: no mínimo ~10.000 tokens de texto** (não de código) — cada dimensão com
> **3–5 parágrafos** de análise ancorada, mais **perfis nomeados** das empresas (um parágrafo por
> grande devedora/ré), abertura com lide, boxes de método e ressalvas, e fecho. Um relatório curto
> (gráfico + uma frase por seção) **está errado** e será rejeitado. Densidade vem de: descrever os
> números em detalhe, explicar o rito/os termos jurídicos (fato público, não especulação), perfilar
> empresas uma a uma, e cruzar dimensões — **nunca** de inventar causa ou contexto sem fonte.

## 1. Design system Predictus (obrigatório — não improvisar outro)

**Logo.** No cabeçalho (masthead), **embuta a logo** `assets/logo.png` (raiz do plugin) como
**data URI** `data:image/png;base64,…` — a CSP do Artifact bloqueia imagem por URL externa, então
NUNCA use `<img src="https://…">`; leia o arquivo e inline em base64. Altura ~34–44px.

**Tipografia — as fontes REAIS da marca (mapeadas do site predictus.inf.br):**
```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=EB+Garamond:ital,wght@0,400..800;1,400..600&family=Inter:wght@400;500;600;700&display=swap">
```
- **Display/títulos + corpo:** `EB Garamond` (serifada, é a fonte de títulos da Predictus) — h1/h2 e
  o texto corrido de leitura (~66–68ch).
- **Rótulos/eyebrows/tabelas/dados/KPIs:** `Inter` (a fonte de UI da Predictus) com
  `font-variant-numeric: tabular-nums`.
- Fallbacks reais (`"EB Garamond",Georgia,serif` / `Inter,system-ui,sans-serif`). `text-wrap: balance` nos títulos.

**Paleta — as cores REAIS da Predictus (mapeadas do site). Documento é LIGHT fixo** (relatório
impresso — NÃO seguir o dark do viewer). Defina todas as cores no `:root`, adicione
`color-scheme: light`, e **não** crie blocos `@media (prefers-color-scheme: dark)` nem `[data-theme]`.
```css
:root{
  color-scheme: light;
  --paper:#F4F3EE;   /* off-white quente (fundo) */
  --surface:#ECF6F1; /* verde pálido (trilhos/realces suaves) */
  --card:#FFFFFF;
  --ink:#0E1612;     /* verde quase-preto (texto) */
  --deep:#21332C; --green:#2B5F4B;      /* verdes escuros (títulos) */
  --brand:#45A874; --brand-d:#37865D;   /* verde Predictus (régua, barras, acento) */
  --gold:#B49F74; --sand:#DCD2BD;       /* dourado/areia (2º acento) */
  --muted:#6f7a73; --hair:#e0ddd2;
}
```
`body` pinta `background:var(--paper)` explícito. Régua de seção em `--brand`. 2ª série de dados/
citações em `--gold`. Rodapé em toda página: **"Predictus — Big Data Jurídico" · predictus.inf.br**.

**Layout.** Coluna única de leitura (~66ch) para a prosa; blocos de dado full-width; masthead com
logo + eyebrow. Ritmo vertical generoso. Tabelas/gráficos largos rolam em container próprio
(`overflow-x:auto`); a página nunca rola na horizontal. Numeração de seção (01/02…) só se a ordem
significar algo — em geral use **eyebrows curtos**, não números.

## 2. Marca e nomenclatura

- Fonte = **Predictus — Big Data e inteligência em dados judiciais**, "a **maior base de processos
  judiciais do Brasil**, com mais de **770 milhões de ações** mapeadas e atualização diária".
- **NUNCA** escreva "data lake" no documento.

## 3. Voz editorial — BBC/NYT, mas SEM INFERIR OU ESPECULAR

Escreva como uma **reportagem especial de dados**: frases afirmativas, concretas, com ritmo; abra
cada seção com o achado. **MAS toda afirmação tem que sair do dado do estudo.**

**Proibido (regra dura):**
- Nenhuma **relação de causa** que não esteja medida ("reflexo do agro", "por causa da pandemia",
  "devido à crise" → PROIBIDO). Descreva o que os números mostram, não o porquê presumido.
- Nenhum **contexto externo inventado** (tamanho de mercado, regulação, motivação) a menos que você
  o tenha **buscado e cite a fonte** (`serpapi_search`/Wide Search). Sem fonte → omita.
- Nenhum adjetivo especulativo ("provavelmente", "deve refletir", "sugere que…"). 
- Nenhum número que não esteja no dataset.

**Permitido e desejado:** descrever, comparar e dimensionar os números com vividez ("São Paulo
concentra 239 ações — 19,5% do total"; "o passivo está no topo: X% das ações informadas passam de
R$ 1 milhão"). Contexto **factual e datado** só com fonte citada.

## 4. Toda estatística: valor absoluto **E** percentual

Regra sem exceção: cada número quantitativo aparece com **N absoluto e % do universo relevante**, e o
universo é nomeado (ex.: "% do total de N processos"; para valor, "% das ações com valor informado").
Tabelas têm coluna de N e coluna de %. Barras mostram o N e o % no rótulo.

## 5. Estrutura (longa — espelha a reportagem de referência)

Inclua todas as seções que o dataset suportar; cada uma com figura/tabela **+ 2–4 parágrafos de
análise ancorada**:

1. **Masthead** — logo + eyebrow ("Estudo exclusivo · Big Data Jurídico") + **título** + linha-fina + assinatura da base (770M+).
2. **Em síntese** — parágrafo denso com 5–7 achados em números (N e %).
3. **Abertura** — o achado mais forte, em prosa, sem especular.
4. **Como este estudo foi feito** — recorte, método (agregação; classificação por LLM em modo estrito com **% de confiança**; **enriquecimento cadastral em lote (batch de CNPJ) de todo o polo** — cite a cobertura N/M em %), universo, `*` de ano parcial.
5. **Contexto** *(só se buscado e com fonte)* — dados de fora dos autos, citados. Sem fonte, pule.
6. **O volume** — série por ano com **variação a/a** (não "% da soma dos anos") + **mês a mês do ano
   atual contra o anterior** (mesmo período, com variação YTD e por mês; período parcial rotulado).
7. **A geografia** — por UF, por **macrorregião** (`porRegiao`), por tribunal e por comarca/órgão,
   sempre como **ranking ordenado com posição (#)** e N + %; comente concentração e sobre-representação.
8. **A matéria** — classe/assunto (`assuntosCNJ`), ramo do direito. `assuntosCNJ` é **hierárquico e
   não-exclusivo** (um processo tem vários níveis): use processos distintos (`reverse_nested`),
   rotule "**% dos processos em que aparece**" com nota "não somam 100%", **colapse os guarda-chuva
   quase universais** (que por definição do recorte aparecem em ~todos) numa frase e mostre na tabela
   só os assuntos que **diferenciam** (estágios processuais: concurso de credores, administração
   judicial, etc.).
9. **O valor** — faixas + mediana/percentis (quando houver); concentração no topo/base.
10. **Os desfechos** — a partir de `julgamentos`/status; o que está em curso vs decidido.
11. **Perfil das empresas** *(via MarvinCompanies — SEMPRE)* — traga todas estas dimensões, cada uma com N e % das empresas enriquecidas: **Cidades**, **UFs** (sede), **CNAEs (setor)**, **Faixa de Faturamento**, **Faixa de Funcionários**, **Idade** (ano de fundação), além de **porte**, **natureza jurídica** e **situação cadastral**. Vêm prontas em `empresasPerfil` (`cidades`, `ufs`, `setores`, `faturamento`, `funcionarios`, `idade`, `porte`, `natureza`, `situacao`).
    - **Cobertura primeiro, e é quase total.** O enriquecimento roda em **lote (batch de CNPJ)** sobre **todo o polo**, não sobre um top-N — `empresasPerfil` traz `universo` (empresas distintas no polo), `enriquecidas` (com cadastro) e `cobertura`. Abra a seção declarando isso em N e % (ex.: "1.834 das 1.835 devedoras, 99,9%"); é retrato do **universo**, não de uma amostra dos maiores. As ausências são partes sem cadastro (tipicamente pessoa física sem CNPJ) — **nunca** um corte do playbook, que não tem teto de enriquecimento. Se a cobertura vier baixa, diga o número real e investigue; não maquie chamando de "amostra representativa".
    - **Base dos %.** Todo % do perfil é sobre `enriquecidas` (a base cadastral), **nunca** sobre o total de processos — são universos diferentes; nomeie qual você usa.
    - **Descreva o que a distribuição mostra, não o que você supõe.** Deixe os números definirem o retrato (porte, idade, setor): se a maioria fatura pouco e tem poucos funcionários, a devedora típica é **pequena/média** — diga isso, ainda que existam gigantes no topo. Não presuma "madura" nem "grande" sem a distribuição mandar.
12. **As maiores empresas** — nomeadas (razão social), com CNPJ, **cidade/UF**, **setor (CNAE)**, **faixa de faturamento e de funcionários**, **idade/capital** e situação. **Deixe explícito que são as maiores _por número de processos/ações_ (contadas por raiz de CNPJ)** — grandes grupos que levam várias sociedades ao juízo. Elas são a **exceção no topo**, não a empresa típica do perfil (seção 11); diga isso para o leitor não confundir o retrato dos maiores com o do conjunto.
13. **Casos notórios** *(SEMPRE — não depende do dossiê)* — o estudo não pode terminar sem **nomes e
    processos concretos**. Escolha os casos que o próprio dado destaca: **maiores valores de causa**,
    **empresas de maior porte/faturamento** do recorte e, quando houver, os de **repercussão pública**.
    Cada caso: razão social, NPU, valor, UF/tribunal, ano e a frase de uma linha que explica por que
    ele está aqui (o número que o torna notório).
    - **Notoriedade externa exige fonte.** Se for chamar um caso de conhecido/emblemático, busque com
      `serpapi_search`/Wide Search e **cite o link**. Sem fonte, apresente só o que está nos autos e
      chame-o pelo que ele é ("a maior causa do recorte"), nunca de "caso famoso" por suposição.
    - Sem dossiê, esta seção é o que dá rosto ao estudo; com dossiê, ela é a vitrine e o dossiê é o
      aprofundamento.
14. *(se qualitativo)* **Dimensões classificadas** — motivo/vulnerabilidade/etc. da `classificationSpec`.
15. **Leitura estratégica** — o que os dados apontam (sem extrapolar além deles).
16. **Ficha técnica** — base, método, confiança, fontes de contexto, observação do ano parcial.

## 6. Dados de entrada

- **Playbook:** o `EstudoDataset` JSON — agregações (com N), classificações, `empresas`/`empresasRes`
  enriquecidas (setor/porte/situação), distribuições. Consuma direto; calcule os % sobre os totais.
  O bloco `empresasPerfil` já traz `universo`, `enriquecidas`, `cobertura` e as distribuições prontas
  (`cidades`/`ufs`/`setores`/`faturamento`/`funcionarios`/`idade`/`porte`/`natureza`/`situacao`) — os %
  do perfil são sobre `enriquecidas`.
- **Sessão (quantitativo):** buckets de `predictuslake_aggregate`. Peça dimensões suficientes para as
  seções acima (volume, geografia, comarca, classe/assunto, valor, empresas) — não pare em 3 gráficos.

## 7. Regras finais

- Profundidade e ancoragem são o critério de aceite. Seção sem dado → **omita** (não preencha com
  suposição). Todo número com N e %. Ano corrente é parcial (`*`).
- O entregável é o Artifact (self-contained: CSS/logo/dados inline). Diga que o usuário pode
  **exportar em PDF**.
- **Antes de publicar, rode a skill `estudo-revisao` (OBRIGATÓRIA).** Ela barra % > 100%, base errada
  em dimensão multivalorada (assuntos/partes → use processos distintos, não nós), número não
  rastreável, especulação, e desvios de branding/tema. Corrija o que falhar e revise de novo.
