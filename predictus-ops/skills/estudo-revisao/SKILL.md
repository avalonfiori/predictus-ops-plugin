---
name: estudo-revisao
description: OBRIGATÓRIA antes de entregar/publicar qualquer Estudo de Mercado Predictus (relatório, apresentação ou dossiê). Revisa consistência dos números, base dos percentuais, ancoragem (sem especular), branding e design. Se algo falhar, corrige e revisa de novo ANTES de publicar.
---

# Revisão obrigatória do Estudo (gate de qualidade)

**Rode esta checklist ANTES de publicar** qualquer artefato de estudo (relatório/apresentação/dossiê).
Não é opcional. Uma única inconsistência (ex.: "104,6% do total") invalida o estudo. Se qualquer
item falhar: **conserte, e rode a revisão de novo.** Só publique com todos os itens ✓.

## 1. Percentuais e bases (a causa do erro mais comum)

- [ ] **Nenhum percentual passa de 100%.** Se aparecer, a base está errada.
- [ ] **Toda % tem base nomeada** ("% do total de N processos", "% das ações com valor informado",
      "% das N empresas enriquecidas"). Nunca uma % solta.
- [ ] **Dimensão multivalorada não vira % do total de processos.** Assuntos (`assuntosCNJ`), partes,
      julgamentos — um processo tem vários — devem usar **contagem de processos distintos**
      (`reverse_nested`) para % do total; OU serem rotulados **"menções"** com % sobre o total de
      menções (nunca sobre o total de processos). Se a soma dos itens > total de processos, é sinal
      de que a base está errada.
- [ ] **N por dimensão de "share de processos" nunca excede o total.** Se `count > total`, revise.
- [ ] Somatórios que deveriam fechar ~100% fecham (com nota se houver "outros"/arredondamento).

## 2. Ancoragem — NUNCA inferir ou especular

- [ ] **Todo número sai do dataset.** Nenhum valor inventado, estimado "de cabeça" ou projetado.
- [ ] **Nenhuma relação de causa não medida** ("reflexo de", "por causa de", "devido à crise",
      "provavelmente"). Descreva o que os dados mostram, não o porquê presumido.
- [ ] **Contexto externo só com fonte citada** (`serpapi_search`/Wide Search). Sem fonte → remova.
- [ ] Projeção/anualização de ano parcial: **evite** (é inferência). Se usar, rotule explicitamente.

## 3. Apresentação dos números

- [ ] **Cada estatística com N absoluto E %** (base nomeada).
- [ ] Ano corrente marcado como **parcial (\*)**.
- [ ] Rótulos corretos (não confundir "processos" com "menções"/"ações"/"partes").
- [ ] Ressalvas metodológicas presentes quando o dado exige (ex.: polo ativo mistura devedora com
      administrador judicial; valor da causa ≠ passivo total; amostra qualitativa reduzida).

## 4. Branding e design

- [ ] **Logo Predictus** presente (data URI, `assets/logo.png`) — não `<img src>` externo.
- [ ] **Tema LIGHT** (documento impresso; `color-scheme: light`, sem blocos dark).
- [ ] Fontes reais (**EB Garamond + Inter**), paleta real (verde #45A874, dourado #B49F74, papel
      #F4F3EE). Rodapé "Predictus — Big Data Jurídico".
- [ ] **Nunca** "data lake" — é **Predictus Big Data**.

## 5. Profundidade

- [ ] Prosa longa (**~10k tokens**), 3–5 parágrafos de análise por dimensão + perfis nomeados das
      empresas. Relatório raso reprova.
- [ ] Nada de lorem/placeholder; nenhuma seção vazia (seção sem dado é omitida, não preenchida).

## Como reportar

Ao final, liste em uma linha cada item que **falhou e foi corrigido** (ex.: "corrigido: assuntos
usavam % do total → agora processos distintos via reverse_nested"). Só então publique. Se tudo passou
de primeira, diga "revisão: sem inconsistências".
