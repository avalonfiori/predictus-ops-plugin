---
name: estudo-apresentacao
description: Use para renderizar a APRESENTAÇÃO (slides) de um Estudo de Mercado Predictus como Artifact branded (o usuário exporta PDF). Mesma narrativa do relatório em formato de slides com KPIs grandes e gráficos.
---

# Template — Apresentação do Estudo de Mercado

Renderiza a **apresentação em slides** do estudo como **Artifact HTML branded**. Mesma narrativa
do relatório, formato de deck. Usa o **mesmo design system Predictus** definido na skill
`estudo-relatorio`: **logo** `assets/logo.png` embutida como **data URI** (nunca `<img src>` externo);
fontes Google `Fraunces`/`Source Serif 4`/`Archivo`; tokens de cor theme-aware; rodapé "Predictus —
Big Data Jurídico". Gráficos via **`dataviz`**; carregue **`artifact-design`** antes.

**Regras (iguais ao relatório):** fonte = **Predictus — Big Data** (maior base de processos
judiciais do Brasil, 770M+), **nunca** "data lake"; **todo número com N absoluto E %**; **NUNCA
inferir/especular** (voz BBC/NYT ancorada no dado). Logo no slide de capa. Inclua um slide de **quem
são as empresas** (razão social + setor + concentração, do MarvinCompanies) quando houver.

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

**Antes de publicar, rode a skill `estudo-revisao` (OBRIGATÓRIA)** — barra % > 100%, base errada, especulação e desvios de branding/tema.
