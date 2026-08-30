---
name: estudo-dossie
description: Use para renderizar o DOSSIÊ de casos de um Estudo de Mercado Predictus como Artifact branded (o usuário exporta PDF). Consome as linhas classificadas do dataset e monta índice por criticidade + perfis caso a caso.
---

# Template — Dossiê de Casos do Estudo

Renderiza o **dossiê** (material complementar ao relatório) como **Artifact HTML branded**, a partir
das linhas classificadas do `EstudoDataset` (campo `dossie`, produzido pelo playbook `estudo_mercado`
quando o estudo é qualitativo com `criticidade`). Usa o **mesmo design system Predictus** da skill
`estudo-relatorio`: **logo** `assets/logo.png` como **data URI**, fontes Google
`Fraunces`/`Source Serif 4`/`Archivo`, tokens theme-aware, rodapé "Predictus — Big Data Jurídico".
Antes de escrever o Artifact, carregue **`artifact-design`**.

**Regras:** fonte = **Predictus — Big Data** (maior base de processos judiciais do Brasil), nunca
"data lake"; **NUNCA inferir/especular** (só o que está nos autos/dataset); números com N e %. Logo na capa.

## Estrutura (espelha o dossiê de referência)

1. **Capa** — título, "CONFIDENCIAL" se aplicável, o que é (N casos curados entre M da base).
2. **Como ler / uso responsável** — processos públicos, mas tema sensível; confirmar nos autos;
   LGPD; checar segredo de justiça antes de citar.
3. **Como medimos a criticidade** — a fórmula da `classificationSpec.criticidade` (fatores + pesos)
   usada neste estudo; faixas (ex.: Crítico / Alto / Médio).
4. **Índice-resumo** — tabela ordenada por criticidade: #, índice, tier, autor/objeto, UF, NPU,
   valor.
5. **Perfis caso a caso** — para cada caso do `dossie`: NPU, partes, tribunal, data, valor, advogado
   (se houver), **"por que é crítico"** (os fatores presentes) e um resumo em 2-4 linhas.
6. **Roteiro de apuração** (se fizer sentido) + **nota de conteúdo sensível** (ex.: CVV 188 quando o
   tema envolver sofrimento psíquico).

## Dados

Fonte: `EstudoDataset.dossie` = lista `{ npu, criticidade, classificacao }` já ordenada por
criticidade (top-N). Os detalhes de partes/valor/tribunal vêm do próprio processo (o playbook pode
incluí-los na classificação/snapshot). Não invente fatos — só o que veio no dataset; se um campo não
veio, omita.

## Regras

- Tema sensível: aplique o tom da seção "uso responsável"; nunca exponha dado além do que os autos
  públicos e o dataset trazem.
- Cite o universo (N de M) e a fonte. O entregável é o Artifact — o usuário **exporta PDF**.

**Antes de publicar, rode a skill `estudo-revisao` (OBRIGATÓRIA)** — barra % > 100%, base errada, especulação e desvios de branding/tema.
