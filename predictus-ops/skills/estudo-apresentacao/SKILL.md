---
name: estudo-apresentacao
description: Use para renderizar a APRESENTAÇÃO (slides) de um Estudo de Mercado Predictus como Artifact branded (o usuário exporta PDF). Mesma narrativa do relatório em formato de slides com KPIs grandes e gráficos.
---

# Template — Apresentação do Estudo de Mercado

Renderiza a **apresentação em slides** do estudo como **Artifact HTML branded**. Mesma narrativa
do relatório, formato de deck. Usa o **mesmo design system Predictus** descrito na skill
`estudo-relatorio` (logo de `assets/logo.svg`, verde `#12d68a`, base editorial, rodapé "Predictus —
Big Data Jurídico", âmbar `#d98a2b`). Gráficos via **`dataviz`**; carregue **`artifact-design`** antes.

**Branding:** a fonte é a **Predictus — Big Data** (maior base de processos judiciais do Brasil,
630M+ ações), **nunca** "data lake". Logo Predictus no slide de capa. Inclua um slide de **quem são
as empresas rés** (razão social + concentração, do MarvinCompanies) quando o dataset trouxer
`empresasRes`.

## Formato

- **Slides 16:9** empilhados verticalmente (cada `section` = 1 slide, `aspect-ratio: 16/9`,
  `max-width` confortável), para o usuário rolar e **exportar em PDF** (1 slide por página).
- **1 ideia por slide.** KPI grande (número dominante) + uma frase de leitura. Nada de parágrafo
  denso — o texto corrido é o relatório, não o deck.
- Gráfico ou tabela enxuta por slide; título curto no topo com régua verde.

## Roteiro (espelha a apresentação de referência)

1. **Título** + linha-fina + "Maio de 2026" (ou a data do estudo).
2. **Em síntese** — grade de 4-6 KPIs (o número + o rótulo curto).
3. **Como foi feito** — fonte, método, % de confiança (se houve IA).
4. **Uma sequência de slides por dimensão** (tempo, mapa, valor, veredito; motivo/vulnerável só
   com IA): 1 slide de gráfico + 1 de leitura estratégica quando a dimensão pedir.
5. **Recomendações** — 3-4 frentes, uma por card.
6. **Ficha técnica** — método, base, confiança, fontes.

## Dados e regras

- Mesmas fontes da skill `estudo-relatorio`: buckets de `predictuslake_aggregate` (sessão) ou o
  `EstudoDataset` do playbook.
- Nunca invente número; dimensão não computada → slide omitido. Cite universo + fonte; ano parcial
  marcado. O entregável é o Artifact — o usuário exporta PDF.
