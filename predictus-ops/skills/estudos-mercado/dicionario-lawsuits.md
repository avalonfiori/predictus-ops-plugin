# Dicionário do índice `lawsuits` — campos e valores reais

> Levantado ao vivo (agregações `terms` no índice inteiro) em 2026-08-29 e **2026-08-30**.
> Total do índice: **773.392.159** processos. Contagens abaixo são do índice inteiro, sem recorte —
> servem de ordem de grandeza, não de estatística de estudo.
>
> **Consulte este arquivo ANTES de montar qualquer query.** Ele existe para você não descobrir
> valor de filtro por tentativa e erro — cada tentativa é uma varredura em 773M de documentos.

## Regra de ouro dos valores

**Todo valor de keyword está em MAIÚSCULAS e SEM ACENTO/CEDILHA.** `term` é match exato:

| errado | certo |
|---|---|
| `"Recuperação Judicial"` | `"RECUPERACAO JUDICIAL"` |
| `"Cumprimento de Sentença"` | `"CUMPRIMENTO DE SENTENCA"` |
| `"Direito do Consumidor"` | `"DIREITO DO CONSUMIDOR"` |

Filtro que volta **0 com o recorte claramente existindo = valor errado, não recorte vazio.**
Não retente variações no escuro: rode a descoberta por `include` (última seção).

## Campos que exigem `.keyword` no filtro/agg

`classeProcessual.nome` e `assuntosCNJ.titulo` são `text` com subcampo `keyword` — em `term`/`terms`
use **`classeProcessual.nome.keyword`** e **`assuntosCNJ.titulo.keyword`**.
Já são keyword puro (sem sufixo): `uf`, `tribunal`, `segmento`, `sistema`, `orgaoJulgador`(*),
`statusPredictus.ramoDireito`, `statusPredictus.statusProcesso`,
`statusPredictus.julgamentos.tipoJulgamento`, `partes.polo`, `partes.tipo`, `partes.cnpjRaiz`,
`partes.cpf`. (*) em agregação o código usa `orgaoJulgador.keyword`.

**Nested obrigatório** (query e agg): `partes`, `movimentos`, `assuntosCNJ`,
`statusPredictus.julgamentos`, `advogadosSemParte`, `processosRelacionados`.

## Enums fechados (pode usar direto)

**`statusPredictus.ramoDireito`** (97% preenchido) — CIVIL 299M · PENAL 133M · TRIBUTARIO 81,5M ·
DO TRABALHO 81,3M · DO CONSUMIDOR 49M · PREVIDENCIARIO 46,2M · ADMINISTRATIVO/PUBLICO 40,9M ·
ELEITORAL 9,2M · ASSISTENCIAL 5,5M · DA SAUDE 3,1M · DA CRIANCA E DO ADOLESCENTE 2,1M ·
A EDUCACAO 1,8M · AMBIENTAL 800k · INTERNACIONAL 246k · PENAL MILITAR 45k · MARITIMO 24k.
Todos com o prefixo `DIREITO ` (ex.: `DIREITO ADMINISTRATIVO/PUBLICO`, `DIREITO A EDUCACAO`).

**`statusPredictus.statusProcesso`** (~100%) — `ARQUIVAMENTO DEFINITIVO` 581M · `EM TRAMITACAO`
105M · `ARQUIVAMENTO` 54,6M · `SUSPENSO` 20,6M · `EM GRAU DE RECURSO` 7,7M ·
`ARQUIVAMENTO PROVISORIO` 3,3M · `ARQUIVADO ADMINISTRATIVAMENTE` 1,1M.

**`segmento`** — `JUSTICA ESTADUAL` 569M · `JUSTICA FEDERAL` 106M · `JUSTICA DO TRABALHO` 77M ·
`JUSTICA ELEITORAL` 9,2M · `STJ` 5,7M · `TST` 3,6M · `STF` 1,2M · `CNJ` 339k ·
`JUSTICA TRABALHISTA` 205k (duplicata suja) · `JUSTICA MILITAR` 135k (+ `DA UNIAO`, `ESTADUAL`).

**`statusPredictus.julgamentos.tipoJulgamento`** (nested) — `EXTINTA` 166M · `IMPROCEDENTE` 116M ·
`PROCEDENTE` 71M · `ACORDO` 54M · `PARCIALMENTE PROCEDENTE` 50M · `ABSOLVIDO` 120k ·
`EXINTA` 44k (typo na fonte — some junto se for medir "extinta").

**`partes.polo`** — `ATIVO` / `PASSIVO`.

**`partes.tipo`** (top) — REU 312M · AUTOR 311M · REQUERENTE 189M · REQUERIDO 158M · EXECUTADO
118M · EXEQUENTE 118M · RECLAMADO 51M · APELANTE 46M · APELADO 45M · RECLAMANTE 42M · AGRAVADO 40M ·
VITIMA 39M · RECORRIDO 37M · AGRAVANTE 36M · RECORRENTE 34M · TERCEIRO INTERESSADO 28M ·
INTERESSADO 26M · INDICIADO 18M · EMBARGADO 16M · EMBARGANTE 16M · IMPETRANTE 13M · IMPETRADO 11M.
Há variantes de gênero sujas (`EXECUTADA` 10M, `REQUERIDA` 9M, `AUTORA` 7,9M, `RECLAMADA` 3,5M) —
**use `partes.polo` em vez de `partes.tipo`** sempre que a pergunta for "quem é ré/autora".

## Classes processuais (`classeProcessual.nome.keyword`) — top 40

EXECUCAO FISCAL 84,8M · PROCEDIMENTO DO JUIZADO ESPECIAL CIVEL 78,5M · PROCEDIMENTO COMUM CIVEL
42,3M · CARTA PRECATORIA CIVEL 27,9M · CUMPRIMENTO DE SENTENCA 25,7M · APELACAO CIVEL 25,2M ·
ACAO TRABALHISTA - RITO ORDINARIO 24,6M · CARTA PRECATORIA CRIMINAL 20,0M ·
EXECUCAO DE TITULO EXTRAJUDICIAL 20,0M · TERMO CIRCUNSTANCIADO 18,1M · AGRAVO DE INSTRUMENTO 16,1M ·
ACAO TRABALHISTA - RITO SUMARISSIMO 13,7M · ACAO PENAL - PROCEDIMENTO ORDINARIO 13,2M ·
INQUERITO POLICIAL 12,5M · PROCEDIMENTO DO JUIZADO ESPECIAL CIVEL/FAZENDARIO 10,0M ·
RECURSO INOMINADO CIVEL 9,4M · CARTA PRECATORIA 9,0M · REQUISICAO DE PEQUENO VALOR 8,8M ·
CUMPRIMENTO DE SENTENCA CONTRA A FAZENDA PUBLICA 8,5M · PROCEDIMENTO COMUM 8,3M ·
BUSCA E APREENSAO EM ALIENACAO FIDUCIARIA 8,2M · RECLAMACAO TRABALHISTA 7,1M · EXECUCAO DA PENA
6,4M · APELACAO 6,3M · ALIMENTOS - LEI ESPECIAL Nº 5.478/68 6,2M · PROCEDIMENTO ORDINARIO 6,1M ·
RECURSO ORDINARIO TRABALHISTA 5,6M · MANDADO DE SEGURANCA CIVEL 5,2M · RECURSO INOMINADO 4,8M ·
EMBARGOS DE DECLARACAO CIVEL 4,4M · MONITORIA 3,6M · EMBARGOS A EXECUCAO 3,4M ·
DIVORCIO CONSENSUAL 3,0M · EXECUCAO DE ALIMENTOS 3,0M · INVENTARIO 2,7M · HABEAS CORPUS CRIMINAL
2,6M · DESPEJO POR FALTA DE PAGAMENTO 2,1M · ALVARA JUDICIAL 2,1M · PRECATORIO 2,0M ·
REINTEGRACAO / MANUTENCAO DE POSSE 2,0M.

⚠️ **A classe é fragmentada e suja** — a mesma coisa aparece com vários rótulos por tribunal
(`APELACAO` vs `APELACAO CIVEL` vs `APELACAO / REMESSA NECESSARIA`; `ACAO TRABALHISTA - RITO
ORDINARIO` também com espaço inicial). Para recortar **tema**, prefira `assuntosCNJ`; use classe
com `terms` (lista de variantes), nunca `term` único.

## Assuntos CNJ (`assuntosCNJ.titulo.keyword`, nested) — top 40

DIREITO CIVIL 118M · DIREITO DO TRABALHO 93M · DIREITO PROCESSUAL CIVIL E DO TRABALHO 66M ·
OBRIGACOES 60M · DIREITO TRIBUTARIO 58M · DIREITO PENAL 56M · DIREITO DO CONSUMIDOR 56M ·
DIREITO PREVIDENCIARIO 46M · INDENIZACAO POR DANO MORAL 43M · DIREITO INDIVIDUAL DO TRABALHO 39M ·
DIREITO ADMINISTRATIVO E OUTRAS MATERIAS DE DIREITO PUBLICO 38M · BENEFICIOS EM ESPECIE 37M ·
RESCISAO DO CONTRATO DE TRABALHO 34M · ESPECIES DE CONTRATOS 33M · RESPONSABILIDADE DO FORNECEDOR
30M · VERBAS RESCISORIAS 30M · DIVIDA ATIVA 26M · IMPOSTOS 25M ·
LIQUIDACAO / CUMPRIMENTO / EXECUCAO 23M · CONTRATOS DE CONSUMO 23M · RESPONSABILIDADE CIVIL 22M ·
FAMILIA 19M · IPTU/ IMPOSTO PREDIAL E TERRITORIAL URBANO 19M · INDENIZACAO POR DANO MATERIAL 18M ·
DURACAO DO TRABALHO 16M · DIVIDA ATIVA (EXECUCAO FISCAL) 16M · SERVIDOR PUBLICO CIVIL 14M ·
HORAS EXTRAS 11M · BANCARIOS 10,6M · ALIENACAO FIDUCIARIA 9,3M · CONTRATOS BANCARIOS 8,0M ·
INCLUSAO INDEVIDA EM CADASTRO DE INADIMPLENTES 7,3M · FGTS 6,7M · ADICIONAL DE INSALUBRIDADE 6,4M ·
LOCACAO DE IMOVEL 4,3M · PRATICAS ABUSIVAS 3,6M · EMPRESTIMO CONSIGNADO 3,6M · SEGURO 3,6M ·
DESPESAS CONDOMINIAIS 2,9M. (`-` 16M = assunto vazio.)

O assunto é **hierárquico e multivalorado**: um processo tem vários nós (`DIREITO CIVIL` +
`OBRIGACOES` + `INADIMPLEMENTO`). Por isso agregação de assunto usa `reverse_nested` para contar
processos distintos (ver `aggPorAssunto`) — sem isso o "% do total" passa de 100%.

## Recortes prontos (receitas testadas)

**Recuperação judicial / falência** — o tema **não** cabe na classe (fragmentada: `RECUPERACAO
JUDICIAL` só 22.780; as variantes de falência se espalham por ~30 rótulos). Está no assunto:

```jsonc
// universo: RECUPERACAO JUDICIAL E FALENCIA = 1.490.777 nós de assunto no índice inteiro
{"bool":{"filter":[
  {"nested":{"path":"assuntosCNJ","query":{"terms":{"assuntosCNJ.titulo.keyword":[
    "RECUPERACAO JUDICIAL E FALENCIA","RECUPERACAO JUDICIAL","AUTOFALENCIA",
    "REQUERIMENTO DE FALENCIA","PEDIDO DE FALENCIA","FALENCIA",
    "CONVOLACAO DE RECUPERACAO JUDICIAL EM FALENCIA"]}}}},
  {"range":{"dataDistribuicao":{"gte":"2025-01-01","lte":"2026-12-31"}}}
],"must_not":[{"term":{"eSegredoJustica":true}}]}}
```

Contagens do assunto (índice inteiro): RECUPERACAO JUDICIAL E FALENCIA 1.490.777 ·
RECUPERACAO JUDICIAL 77.912 · AUTOFALENCIA 42.458 · REQUERIMENTO DE FALENCIA 30.221 ·
PEDIDO DE FALENCIA 19.684 · CONVOLACAO DE RECUPERACAO JUDICIAL EM FALENCIA 17.917 · FALENCIA 17.759.
Classes correlatas, se precisar cruzar: `RECUPERACAO JUDICIAL` (22.780), `FALENCIA DE EMPRESARIOS,
SOCIEDADES EMPRESARIAIS, MICROEMPRESAS E EMPRESAS DE PEQUENO PORTE` (397.593), `FALENCIA` (12.892),
`RECUPERACAO EXTRAJUDICIAL` (833), `HABILITACAO DE CREDITO` (1.164.658).
Nesse tema a empresa é a **devedora no polo ATIVO** (ela pede a recuperação) → `poloEmpresas: ATIVO`.

**Litígio de consumo contra empresa X** — `nested` em `partes` por `partes.cnpjRaiz` +
`partes.polo: PASSIVO`, com `statusPredictus.ramoDireito: DIREITO DO CONSUMIDOR` e janela.

**Trabalhista** — `segmento: JUSTICA DO TRABALHO` (mais confiável que classe) + janela; empresa no
polo `PASSIVO`.

## Quando o valor NÃO está aqui — descoberta em 1 chamada

Nunca adivinhe com `count`. Rode **um** `predictuslake_aggregate` com `terms` + `include` (regex
sobre o valor, tudo em maiúscula sem acento) — é `size:0`, uma passada só. **Com a janela do estudo
na `query`** (obrigatória, e barateia muito a descoberta):

```jsonc
{"query":{"bool":{"filter":[{"range":{"dataDistribuicao":{"gte":"2024-01-01"}}}]}},
 "aggs":{"classe":{"terms":{"field":"classeProcessual.nome.keyword","size":50,
                            "include":".*(PLANO DE SAUDE|SAUDE SUPLEMENTAR).*"}},
         "assunto":{"nested":{"path":"assuntosCNJ"},
                    "aggs":{"t":{"terms":{"field":"assuntosCNJ.titulo.keyword","size":50,
                                          "include":".*(PLANO DE SAUDE|SAUDE).*"}}}}}}
```

Você recebe rótulo + contagem de tudo que casa — daí monta o `terms` definitivo. Se o tema novo
render um recorte reutilizável, **acrescente a receita na seção acima** em vez de redescobrir.
(As contagens deste dicionário são do índice inteiro porque saíram de um levantamento único por
script; pela tool, a descoberta sempre vai com janela e as contagens serão as do período.)

## Custo — como não queimar quota

1. **Consulte este dicionário primeiro.** Query com valor errado custa igual à certa.
2. **Sempre com janela de tempo.** `range` em `dataDistribuicao` no mesmo `bool.filter` —
   `count`/`aggregate` **recusam** query sem janela (sem ela o ES varre 773M). Se o usuário não
   definiu o período do estudo, **pergunte antes de consultar**.
3. **Uma chamada, várias dimensões.** `buildStudyAggs`/um único `aggs` com todas as dimensões, não
   uma chamada por gráfico.
4. **`count` antes de `aggregate`**, uma vez, para validar o tamanho — não em loop de tentativas.
5. **Descoberta por `include`**, nunca por tentativa e erro.
6. Recorte grande (> ~200k) com camada de IA → `run_playbook estudo_mercado`, não tools síncronas.
