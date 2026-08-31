# Changelog

Mudanças visíveis para quem usa o plugin `predictus-ops`. Formato
[Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/); as datas são de publicação.

O plugin **não fixa `version`** no `plugin.json`: como a distribuição é por repo Git, o Claude
resolve a versão pelo commit e todo publish chega a quem já instalou. Este arquivo é a memória
legível dessas mudanças — agrupe por data de publicação, não por número de versão.

## [Não publicado]

### Corrigido

- **Fim da amostragem silenciosa na leitura qualitativa**: a classificação por IA cobre o recorte
  inteiro. Antes um teto de 2.000 processos entrava sozinho — num recorte de 4.869, o estudo saía
  com 41% classificado sem ninguém ter pedido amostra.
- **Menos pergunta repetida no escopo**: o período que você já deu no pedido é usado direto, sem
  virar pergunta de novo — e sem sugerir anos que você não citou. "2026 vs 2025" já define a janela
  (ano corrente parcial, comparado com o mesmo período do anterior).

## 2026-08-30

### Adicionado

- **Dicionário do índice judicial** (`skills/estudos-mercado/dicionario-lawsuits.md`): valores reais
  de cada campo (ramo do direito, status, segmento, veredito, tipo de parte), top de classes e
  assuntos com contagem, receitas de recorte por tema e o protocolo de descoberta de valor novo.
  Evita que cada estudo redescubra o vocabulário por tentativa e erro.
- **Estudos de mercado — regional, mês a mês e rankings**: macrorregião além de UF, comparação do
  ano corrente contra o anterior no mesmo período (YTD) e dimensões apresentadas como ranking
  ordenado com posição.
- **Skill `estudo-revisao`**: revisão obrigatória do artefato antes de publicar (barra percentual
  acima de 100%, base errada em dimensão multivalorada, número não rastreável, especulação).
- **Casos notórios em todo estudo**: o relatório passa a ter seção fixa nomeando os casos que o dado
  destaca (maiores valores, empresas de maior porte, repercussão pública com fonte citada).

### Alterado

- **Janela de tempo virou obrigatória** nas consultas à base judicial: o servidor recusa contagem
  ou agregação sem período, e a skill pergunta o período antes de consultar quando você não o
  definiu. Sem janela, a consulta varre a base inteira.
- **Base judicial: 630M+ → 770M+ ações** no texto dos estudos (medido: 773.392.159).
- **Enriquecimento cadastral sem teto**: o perfil passa a cobrir **todas** as empresas do polo, não
  as 400 maiores. Em um recorte de 30.793 devedoras, o teto antigo dava um "perfil das empresas"
  construído sobre 1,3% do universo — e enviesado para as maiores.
- Recorte por tema passa a preferir o **assunto CNJ** à classe processual, que é fragmentada por
  tribunal.
- **O Claude espera e entrega na mesma conversa.** Estudo com leitura qualitativa roda em segundo
  plano, mas quem monta o relatório é o Claude da sua sessão — agora ele aguarda a execução
  terminar em vez de encerrar a conversa prometendo voltar (não existia aviso automático de volta).
  A classificação também ficou ~3x mais rápida: cerca de 3 a 4 minutos para 2.000 processos.
- **Dossiê de casos virou opcional** — o agente pergunta no escopo em vez de gerar por padrão. O foco
  do estudo é quantitativo + qualitativo; casos concretos aparecem na seção de casos notórios do
  relatório, com ou sem dossiê.

### Corrigido

- Percentuais de assunto podiam passar de 100% (dimensão hierárquica contada por nó, não por
  processo).

## 2026-08-29

### Adicionado

- **Estudos de mercado judiciais**: skill `estudos-mercado` (fluxo deep-research: escopo →
  contagem → quantitativo ou qualitativo) e os templates `estudo-relatorio`,
  `estudo-apresentacao` e `estudo-dossie`, que renderizam o estudo como Artifact com a identidade
  visual da Predictus (você exporta o PDF).
- Classificação por IA **dirigida por spec**: as dimensões qualitativas são definidas no escopo de
  cada estudo, não fixas no código.

## 2026-08-13

### Alterado

- Teto de contatos por lista: 10.000 → **25.000**.
- Planilhas geradas passam a ser salvas na pasta compartilhada do time.

## 2026-08-11

### Adicionado

- Todo arquivo criado no Drive/Sheets/Docs é **compartilhado automaticamente** com o domínio da
  Predictus — ninguém precisa pedir acesso depois.

### Corrigido

- URL do servidor MCP literal no `.mcp.json` (a UI de conector do claude.ai não resolve sintaxe de
  shell).

## 2026-08-10

### Adicionado

- **Agendamento de listas** (skill `agendamentos`): agora, uma vez ou recorrente, com dedupe contra
  o HubSpot e contra o que o time já entregou.
- **Lead Score**: pontuação de 0 a 100 por modelo treinado no histórico real de vendas.
- Recuperação de senha por e-mail.

### Alterado

- A issue do Jira passa a ser informada **na primeira resposta**, não só ao concluir.

## 2026-08-09

### Adicionado

- **OAuth 2.1 no Connect** — login no navegador, sem token para configurar.
- Distribuição por repo público (`PredictusOps/predictus-ops-plugin`).

## 2026-08-08

### Alterado

- **MarvinContacts** entra (contatos com e-mail já validado); Snov.io e Apify saem.
