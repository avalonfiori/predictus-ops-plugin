---
name: estudo-revisao
description: OBRIGATÓRIA antes de entregar/publicar qualquer Estudo de Mercado Predictus (relatório, apresentação ou dossiê). Revisa consistência dos números, base dos percentuais, ancoragem (sem especular), branding e design. Se algo falhar, corrige e revisa de novo ANTES de publicar.
---

# Revisão obrigatória do Estudo (gate de qualidade)

**Rode esta checklist ANTES de publicar** qualquer artefato de estudo (relatório/apresentação/dossiê).
Não é opcional. Uma única inconsistência (ex.: "104,6% do total") invalida o estudo. Se qualquer
item falhar: **conserte, e rode a revisão de novo.** Só publique com todos os itens ✓.

> **Defesa em profundidade.** O playbook `estudo_mercado` já roda um **validador determinístico**
> (`assertEstudoValido`) sobre o dataset e **falha a execução** se um número violar invariantes
> (contagem > total, partição somando além do universo, percentis fora de ordem etc.) — a garantia
> que não depende de memória. Esta checklist é a camada da **apresentação e da prosa**, que o código
> não vê: rótulos, bases nomeadas, colapso de guarda-chuva, ausência de especulação.

## 1. Percentuais e bases (a causa do erro mais comum)

- [ ] **Nenhum percentual passa de 100%.** Se aparecer, a base está errada.
- [ ] **Toda % tem base nomeada** ("% do total de N processos", "% das ações com valor informado",
      "% das N empresas enriquecidas"). Nunca uma % solta.
- [ ] **A base da % é SIGNIFICATIVA para o leitor** — não uma base arbitrária. Erro comum a barrar:
      numa **série temporal** (por ano/mês), NÃO mostrar "% da soma de todos os anos" (fatia do total
      plurianual não significa nada). Numa série anual, use **valor absoluto + variação ano a ano**;
      numa série mensal de um ano, o % pode ser "% do ano". Nunca compare período parcial com período
      cheio como se fossem equivalentes (ex.: variação de 2026 parcial vs. 2025 inteiro) — marque
      "parcial".
- [ ] **Dimensão multivalorada usa processos distintos** (`reverse_nested`) — assuntos, partes,
      julgamentos: um processo tem vários. Nunca % de nós/ocorrências sobre o total de processos.
- [ ] **Dimensão NÃO-EXCLUSIVA é rotulada como tal.** Se os itens se sobrepõem (um processo conta em
      vários), o cabeçalho diz **"% dos processos em que aparece"** (não "% do total") e há **nota de
      que NÃO somam 100%**. Listar itens sobrepostos como se particionassem o total é erro — mesmo
      que cada um seja ≤ 100%, a tabela fica "estranha".
- [ ] **Categorias guarda-chuva quase universais são colapsadas, não listadas como achado.** Em
      hierarquia (ex.: `assuntosCNJ` = área › tema › assunto), os níveis-topo que aparecem em ~todos
      os processos do recorte (por definição do recorte) não informam — mencione em uma linha e
      mostre na tabela apenas os assuntos que **diferenciam** os processos.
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
