---
name: estudo-relatorio
description: Use para renderizar o RELATÓRIO de um Estudo de Mercado Predictus como Artifact branded (o usuário exporta PDF). Consome o dataset/agregações do data lake judicial e produz o relatório analítico multi-dimensão, no estilo do estudo das "Bets".
---

# Template — Relatório do Estudo de Mercado

Renderiza o **relatório analítico** de um estudo (dados vindos das tools `predictuslake_aggregate`
ou do dataset do playbook `estudo_mercado`) como **Artifact HTML branded**. O usuário exporta PDF.
Para gráficos, use a skill **`dataviz`**. Antes de escrever o Artifact, carregue **`artifact-design`**.

## Design system Predictus (use em relatório, apresentação e dossiê)

- **Marca:** verde Predictus **`#12d68a`** como acento (títulos de seção, régua, destaques). Rodapé
  em toda página: **"Predictus — Big Data Jurídico"** + numeração. Logo em `oauth/public/logo.svg`
  (se não acessível no Artifact, use o wordmark "PREDICTUS" em caixa-alta).
- **Base editorial sóbria:** fundo off-white (`#faf9f7`), texto quase-preto (`#1a1a1a`), cinza de
  apoio (`#6b6b6b`). Serifada para títulos (ex.: Georgia/"Playfair Display"), sans para corpo e
  tabelas (system-ui). Muito respiro, medida de leitura ~70ch.
- **Tabelas:** linhas zebradas discretas, cabeçalho com régua verde, números alinhados à direita.
- **Gráficos (`dataviz`):** paleta categórica acessível; use o verde da marca para a série
  principal e um **âmbar** (`#d98a2b`) para o destaque secundário (ex.: interior vs capital).
  Sempre com fonte "Fonte: Predictus" na legenda.
- **Theme-aware** e responsivo (ver `artifact-design`). Tabelas e gráficos largos rolam no próprio
  container; a página nunca rola na horizontal.

## Estrutura (espelha o relatório de referência)

1. **Capa/título** + linha-fina (o que o estudo revela) + selo do universo (N processos, UFs,
   tribunais, janela).
2. **Em síntese** — 4-6 números-chave em destaque.
3. **Como este estudo foi feito** — fonte (data lake Predictus, índice `lawsuits`), método do
   recorte, e (se houve IA) o % de confiança da classificação. 2026/ano corrente parcial → `*`.
4. **As dimensões** (uma seção cada, com figura + tabela + leitura):
   - **Tempo** — série por ano/mês (`date_histogram`); aponte a virada/aceleração.
   - **Mapa** — por macrorregião/UF/tribunal; capitais vs interior.
   - **Valor** — faixas de `valorCausa.valor` (já clampado no servidor); caudas de alto valor.
   - **Veredito** — de `statusPredictus.julgamentos.tipoJulgamento`; **declare a premissa**:
     autor (polo ATIVO) venceu quando procedente/parcial; é derivação, não IA.
   - **Dimensões qualitativas** *(só com camada de IA)* — uma seção por dimensão que a
     `classificationSpec` do estudo definiu (ex.: motivo, vulnerabilidade, modalidade…). Não há
     conjunto fixo: renderize as que vieram no dataset.
5. **Leitura estratégica / recomendações** — o que os dados apontam.
6. **Ficha técnica** — método, base, confiança, fontes de contexto.

## Dados de entrada

- **Quantitativo (sessão):** os buckets de `predictuslake_aggregate` (por_ano, por_uf,
  por_tribunal, por_ramo, faixas_valor, veredito). Normalize antes de plotar.
- **Com dataset (playbook):** o `EstudoDataset` JSON entregue no Drive — já traz agregações +
  classificações; consuma-o direto.

## Regras

- Nunca invente número — só o que veio das agregações/dataset. Se uma dimensão não foi computada
  (ex.: motivo sem IA), **omita a seção**, não a preencha.
- Cite sempre o universo e a fonte. Marque o ano parcial.
- O Artifact é o entregável; diga ao usuário que ele pode **exportar em PDF** pelo Artifact.
