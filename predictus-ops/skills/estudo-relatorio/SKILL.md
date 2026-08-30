---
name: estudo-relatorio
description: Use para renderizar o RELATÓRIO de um Estudo de Mercado Predictus como Artifact branded (o usuário exporta PDF). Consome o dataset/agregações e produz um relatório analítico PROFUNDO, no padrão editorial do estudo de referência "A aposta que virou processo" (Bets).
---

# Template — Relatório do Estudo de Mercado (padrão editorial Predictus)

Renderiza o **relatório analítico** de um estudo como **Artifact HTML branded**. O usuário exporta
PDF. Gráficos via **`dataviz`**; carregue **`artifact-design`** antes de escrever o Artifact.

> **A régua é o estudo de referência** `A aposta que virou processo` (Bets). Não é um dump de
> tabelas: é **jornalismo de dados** — narrativa que interpreta os números, traz contexto de fora
> dos autos, nomeia anomalias e termina com leitura estratégica. Se o resultado parecer "raso"
> (gráfico + uma frase por seção), está errado.

## Marca e identidade (obrigatório)

- **Nome correto:** **Predictus — Big Data e inteligência em dados judiciais**, "a **maior base de
  processos judiciais do Brasil**, com mais de **630 milhões de ações** mapeadas e atualização
  diária". **NUNCA** escreva "data lake" no relatório.
- **Logo:** inclua a logo da Predictus no cabeçalho — **inline o SVG de `assets/logo.svg`** (raiz do
  plugin). Se não conseguir ler o arquivo, use o wordmark **PREDICTUS** em caixa-alta na cor da marca.
- **Design system:** verde Predictus **`#12d68a`** como acento (régua de seção, logo, destaques);
  base editorial (fundo off-white `#faf9f7`, tinta `#1a1a1a`, cinza `#6b6b6b`); **serifada** nos
  títulos (Georgia/Playfair), sans no corpo; medida ~64ch; muito respiro. Âmbar **`#d98a2b`** como
  acento secundário (ex.: interior vs capital). **Rodapé em toda página:** "Predictus — Big Data
  Jurídico" + `predictus.inf.br`. Tabelas zebradas, números à direita. Theme-aware e responsivo
  (`artifact-design`); tabelas/gráficos largos rolam no próprio container.

## Voz editorial

- **Abra com um gancho concreto** — um único número/fato que resume a história (como "Em fevereiro
  de 2018, um processo; em março de 2026, 1.004"). Nada de "Este relatório apresenta...".
- **Interprete, não descreva.** Cada número vem com leitura: o que significa, por que importa, o que
  é anômalo ("não é aceleração, é mudança de regime"; z-scores; sazonalidade; sobre-representação).
- **Frases curtas e afirmativas**, tom de investigação séria. Português.
- Feche com um parágrafo **ressonante** que amarra o achado central.

## Estrutura (espelha o relatório de referência)

1. **Cabeçalho** — logo Predictus + kicker "Estudo Exclusivo / Big Data Jurídico" + **título** forte
   + linha-fina (o que N processos revelam) + a assinatura da base (630M+, atualização diária).
2. **Em síntese** — parágrafo/box denso com os 5-7 achados-chave em números (não bullets soltos).
3. **A abertura narrativa** — o gancho + por que isso chegou aos tribunais.
4. **Como este estudo foi feito** — recorte, método (agregação para o quantitativo; classificação por
   LLM em modo estrito para o qualitativo, com **% de confiança**), universo, e o `*` de ano parcial.
5. **Contexto — antes de virar processo** *(quando fizer sentido)*: traga **dados de fora dos autos**
   que enquadram o fenômeno (tamanho de mercado, regulação, dados setoriais/sanitários/econômicos).
   Use `serpapi_search`/Wide Search para fundamentar e **cite as fontes**. É o que dá densidade.
6. **As dimensões** — uma seção CADA, com figura + tabela + **análise interpretativa** (2-4 parágrafos):
   - **O tempo** — série por ano/mês; nomeie a virada, a aceleração, sazonalidade, o paradoxo.
   - **O mapa** — macrorregião/UF/tribunal; epicentros, sobre/sub-representação, capital × interior;
     destaque a presença da **Justiça do Trabalho** (TRTs) se relevante.
   - **O valor** — faixas de `valorCausa.valor`; base pulverizada × cauda de alto valor; geografia do valor.
   - **O veredito** — de `julgamentos.tipoJulgamento` × polo; **declare a premissa** (autor no polo
     ATIVO); taxa de êxito, acordos, o passivo "sem julgamento" como fila em formação.
   - **Dimensões qualitativas** *(se houve IA)* — uma seção por dimensão da `classificationSpec`
     (motivo, vulnerabilidade, modalidade…): o que domina, **o que acelera vs. o que amadurece**.
7. **As empresas rés (via MarvinCompanies)** — quem são os maiores réus: razão social (do CNPJ),
   **concentração** (top-N respondem por X% das ações), porte/situação cadastral. Ver seção abaixo.
8. **Temas transversais** *(quando emergirem)* — fraude, publicidade, responsabilização de terceiros, etc.
9. **Leitura estratégica / recomendações** — 3-4 frentes que os próprios dados apontam.
10. **Fecho** — o parágrafo ressonante.
11. **Ficha técnica** — estudo, base, método, confiança, fontes de contexto, observação do ano parcial.

## As empresas rés — enriquecimento MarvinCompanies

O dataset traz `empresasRes` = top réus por raiz de CNPJ (polo PASSIVO), já enriquecidos com o
cadastro (`marvindata_get_company_by_cnpj`: razão social, CNPJ, porte, situação). No relatório:
- **Nomeie** as maiores rés pela razão social (não só o CNPJ).
- Mostre a **concentração**: quantas empresas concentram a maior parte das ações.
- Traga o perfil cadastral quando revelador (ex.: empresa recém-aberta, baixada, capital, sede).
- Se `cadastro` vier vazio para alguma, use o CNPJ e siga (best-effort).

## Dados de entrada

- **Quantitativo (sessão):** buckets de `predictuslake_aggregate` (por_ano, por_uf, por_tribunal,
  por_ramo, faixas_valor, veredito, por_re). Normalize antes de plotar.
- **Com dataset (playbook):** o `EstudoDataset` JSON — traz agregações + classificações + `empresasRes`
  enriquecidas + dossiê. Consuma direto.

## Regras

- Nunca invente número — só o que veio das agregações/dataset. Dimensão não computada → **omita a
  seção** (não a preencha). Contexto externo deve ser **fundamentado e com fonte**.
- Profundidade é o critério de aceite: cada dimensão com análise real, não legenda de gráfico.
- Cite sempre o universo e a base. Ano corrente é parcial (`*`). O entregável é o Artifact — diga ao
  usuário que ele pode **exportar em PDF**.
