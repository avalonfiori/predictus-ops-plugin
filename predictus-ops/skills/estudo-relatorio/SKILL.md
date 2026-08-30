---
name: estudo-relatorio
description: Use para renderizar o RELATÓRIO de um Estudo de Mercado Predictus como Artifact branded (o usuário exporta PDF). Consome o dataset/agregações e produz um relatório analítico LONGO e PROFUNDO, no padrão editorial de reportagem especial (BBC/NYT), com o design system Predictus e a logo.
---

# Relatório do Estudo de Mercado — design system + padrão editorial Predictus

Renderiza o **relatório** como **Artifact HTML branded**. Carregue **`artifact-design`** antes de
escrever o Artifact; gráficos via **`dataviz`**.

> **Régua:** o estudo de referência `A aposta que virou processo` (Bets) tem **muitas páginas** de
> narrativa densa. Um relatório curto/raso (gráfico + uma frase por seção) **está errado**. O produto
> é uma **reportagem especial de dados** — profunda, longa, ancorada.

## 1. Design system Predictus (obrigatório — não improvisar outro)

**Logo.** No cabeçalho (masthead), **embuta a logo** `assets/logo.png` (raiz do plugin) como
**data URI** `data:image/png;base64,…` — a CSP do Artifact bloqueia imagem por URL externa, então
NUNCA use `<img src="https://…">`; leia o arquivo e inline em base64. Altura ~34–44px.

**Tipografia (Google Fonts — único host de fonte permitido):**
```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,500..900&family=Source+Serif+4:opsz,wght@8..60,400..600&family=Archivo:wght@500..800&display=swap">
```
- **Display/títulos:** `Fraunces` (serifada editorial, alto contraste) — h1/h2/números-manchete.
- **Corpo:** `Source Serif 4` (leitura de reportagem) — texto corrido, ~66ch.
- **Rótulos/eyebrows/tabelas/dados:** `Archivo` (grotesca) com `font-variant-numeric: tabular-nums`.
- Sempre com fallback real (`Fraunces, Georgia, serif` etc.). `text-wrap: balance` nos títulos.

**Paleta — tokens theme-aware (não é o default creme+serif+accent; é broadsheet de dados).**
Defina TODAS as cores como tokens no `:root` (claro), redefina no dark. Nunca declare cor só dentro
de media/[data-theme].
```css
:root{
  --paper:#f5f6f4; --ink:#16191c; --muted:#5a6167; --hair:#e2e4e0; --card:#ffffff;
  --accent:#0f9d63;        /* verde Predictus legível p/ texto/régua */
  --brand:#12d68a;         /* verde vivo p/ logo, barras, destaque */
  --amber:#b4601a;         /* 2ª série de dados, apenas */
}
:root:not([data-theme="light"]) @media (prefers-color-scheme: dark){ /* use o padrão do artifact-design */ }
:root[data-theme="dark"], :root:not([data-theme="light"]) { }
/* dark: --paper:#111417; --ink:#eef0ee; --muted:#9aa1a3; --hair:#262b2e; --card:#171b1e;
        --accent:#2ee39a; --brand:#2ee39a; --amber:#d98a2b; */
```
`body` pinta `background:var(--paper)` explícito. Régua de seção em `--accent`. Rodapé em toda a
extensão: **"Predictus — Big Data Jurídico" · predictus.inf.br**.

**Layout.** Coluna única de leitura (~66ch) para a prosa; blocos de dado full-width; masthead com
logo + eyebrow. Ritmo vertical generoso. Tabelas/gráficos largos rolam em container próprio
(`overflow-x:auto`); a página nunca rola na horizontal. Numeração de seção (01/02…) só se a ordem
significar algo — em geral use **eyebrows curtos**, não números.

## 2. Marca e nomenclatura

- Fonte = **Predictus — Big Data e inteligência em dados judiciais**, "a **maior base de processos
  judiciais do Brasil**, com mais de **630 milhões de ações** mapeadas e atualização diária".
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

1. **Masthead** — logo + eyebrow ("Estudo exclusivo · Big Data Jurídico") + **título** + linha-fina + assinatura da base (630M+).
2. **Em síntese** — parágrafo denso com 5–7 achados em números (N e %).
3. **Abertura** — o achado mais forte, em prosa, sem especular.
4. **Como este estudo foi feito** — recorte, método (agregação; classificação por LLM em modo estrito com **% de confiança**; enriquecimento cadastral MarvinCompanies), universo, `*` de ano parcial.
5. **Contexto** *(só se buscado e com fonte)* — dados de fora dos autos, citados. Sem fonte, pule.
6. **O volume** — série por ano + (quando houver) por mês; descreva a trajetória em números.
7. **A geografia** — por UF, por tribunal, por comarca/órgão (N e %); concentração.
8. **A matéria** — classe/assunto (`assuntosCNJ`), ramo do direito.
9. **O valor** — faixas + mediana/percentis (quando houver); concentração no topo/base.
10. **Os desfechos** — a partir de `julgamentos`/status; o que está em curso vs decidido.
11. **Perfil das empresas** *(via MarvinCompanies)* — por **setor (CNAE)**, **porte**, **natureza jurídica**, **situação cadastral**, **idade** — cada um com N e %.
12. **As maiores empresas** — nomeadas (razão social), com CNPJ, porte, capital, CNAE.
13. *(se qualitativo)* **Dimensões classificadas** — motivo/vulnerabilidade/etc. da `classificationSpec`.
14. **Leitura estratégica** — o que os dados apontam (sem extrapolar além deles).
15. **Ficha técnica** — base, método, confiança, fontes de contexto, observação do ano parcial.

## 6. Dados de entrada

- **Playbook:** o `EstudoDataset` JSON — agregações (com N), classificações, `empresas`/`empresasRes`
  enriquecidas (setor/porte/situação), distribuições. Consuma direto; calcule os % sobre os totais.
- **Sessão (quantitativo):** buckets de `predictuslake_aggregate`. Peça dimensões suficientes para as
  seções acima (volume, geografia, comarca, classe/assunto, valor, empresas) — não pare em 3 gráficos.

## 7. Regras finais

- Profundidade e ancoragem são o critério de aceite. Seção sem dado → **omita** (não preencha com
  suposição). Todo número com N e %. Ano corrente é parcial (`*`).
- O entregável é o Artifact (self-contained: CSS/logo/dados inline). Diga que o usuário pode
  **exportar em PDF**.
