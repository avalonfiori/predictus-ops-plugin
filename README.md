<!--
  Conteúdo gerado automaticamente. Alterações feitas aqui são sobrescritas
  na próxima publicação. Edite na origem, em claude-plugin/predictus-ops.
-->
<div align="center">

<img src="assets/logo.svg" alt="Predictus" height="64">

# Predictus Ops

**O Claude operando a Predictus.** Pesquisa web avançada, listas de leads B2B com e-mail
validado, dedupe contra o HubSpot e agendamento recorrente — dentro do Cowork, do Claude
Desktop ou do Claude Code.

<sub>Ferramenta interna · mantida pela Predictus · publicado em 2026-08-30 (`9406e7e`)</sub>

</div>

> [!IMPORTANT]
> **Uso interno da Predictus.** Este plugin existe para a operação da equipe Predictus e
> não é um produto comercial: não é destinado a uso externo, revenda, redistribuição ou
> integração por terceiros. O repositório é público apenas porque a instalação de plugins
> no Claude exige um repositório Git acessível — isso **não** o torna aberto para uso geral.
> Sem uma conta Predictus, o plugin não faz nada: todas as ferramentas exigem autorização
> no servidor da Predictus.

---

## Instalação

### Cowork · Claude Desktop

1. **Customize → Plugins → Add marketplace**
2. Informe `PredictusOps/predictus-ops-plugin`
3. **Install** em **predictus-ops**
4. No connector `predictus-ops`, clique **Connect**

### Claude Code

```
/plugin marketplace add PredictusOps/predictus-ops-plugin
/plugin install predictus-ops@predictus
```

Nos dois casos, o **Connect** abre o login da Predictus no navegador. Autorize e pronto —
não há URL, chave ou token para configurar.

> **Pré-requisito:** uma conta Predictus. As contas são criadas pelo administrador da
> plataforma; não existe cadastro self-service.

---

## O que vem no plugin

### Skills

| Skill | Para quê |
|---|---|
| `ops` | Como o agente opera: Jira como plano de controle, quando agir direto e quando delegar para background |
| `ping` | Verificação ponta-a-ponta da plataforma (cria issue, lê HubSpot, conclui) |
| `setup` | Guia de conexão e diagnóstico de problemas de login |
| `agendamentos` | Listas agora, uma vez ou recorrentes — com dedupe, entrega por e-mail e acompanhamento no Jira |
| `estudos-mercado` | Estudo de mercado sobre a base judicial Predictus (770M+ processos): escopo, recorte e produção |
| `estudo-relatorio` · `estudo-apresentacao` · `estudo-dossie` | Renderizam o estudo (relatório, slides, dossiê de casos) com a identidade visual da Predictus |
| `estudo-revisao` | Revisão do estudo antes de publicar — barra número inconsistente e afirmação sem dado |

Mudanças de cada publicação: [CHANGELOG](predictus-ops/CHANGELOG.md).

### Aplicações conectadas

| Aplicação | Acesso |
|---|---|
| HubSpot | Somente leitura |
| Jira | Leitura e escrita (plano de controle) |
| Gmail · Drive · Sheets · Docs | Leitura e escrita, sem exclusão |
| Leads WhatsApp | Somente leitura |
| Predictus Wide Search · CompaniesHub · Marvin-Data · MarvinContacts | Somente leitura |
| Busca web | Somente leitura |

### Agendamento de listas

Peça em linguagem natural ("toda segunda, diretores de RH em varejo SP, sem repetir"). O agente
traduz em config, confirma com você e salva. Cada rodada corta quem já está no HubSpot e quem já
foi entregue ao time, entrega planilha + e-mail e registra tudo numa issue do Jira.

---

## Segurança

- **OAuth 2.1** com PKCE — a autorização acontece no servidor da Predictus, no seu navegador.
- **Nenhum segredo neste repositório.** O plugin contém apenas as skills e o endereço do
  servidor; sem credenciais, sem tokens.
- **Guardrails no servidor.** Toda chamada de ferramenta passa por uma política central e
  falha fechada — restrições como “HubSpot é somente leitura” não dependem do cliente.
- **Auditoria.** Cada execução vira uma issue no Jira.

---

## Suporte

Problemas de acesso ou de conexão: fale com o administrador da plataforma na Predictus.
Não há suporte para uso fora da equipe.

<sub>© Predictus. Todos os direitos reservados. Ferramenta interna — sem licença de uso,
cópia, modificação ou distribuição para terceiros.</sub>
