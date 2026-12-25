# Levando o Banco para Onde o Cliente Já Está — Agente Financeiro com MCP

Projeto Final do Bootcamp Bradesco — Agentes de IA do Zero à Prática (DIO).

## Contexto

Bancos digitais enfrentam um paradoxo: o cliente está cada vez mais digital, mas raramente abre o aplicativo do banco por vontade própria. Ele vive no WhatsApp, no assistente de voz e nas ferramentas de trabalho. A proposta deste projeto é inverter a lógica: **levar o banco até onde o cliente já está**, com um agente financeiro conversacional conectado aos dados bancários via **Model Context Protocol (MCP)**.

## Solução

Um agente financeiro em formato de chat que responde, em linguagem natural, perguntas como:

- "Qual é o meu saldo?"
- "Quanto gastei com alimentação este mês?" *(melhoria implementada: análise de gastos por categoria)*
- "Quais foram minhas últimas transações?"

### Arquitetura

```text
Cliente (chat) -> Agente de IA -> Servidor MCP -> Agregador Open Finance (Pluggy / Plaid) -> Banco
```

- **MCP (Model Context Protocol):** padrão aberto que permite ao modelo de linguagem acessar ferramentas e dados externos de forma estruturada e segura, sem integrações proprietárias para cada fonte.
- **Pluggy:** agregador brasileiro de Open Finance; o servidor MCP público de demonstração permite consultar contas e transações de um usuário fictício em sandbox, sem cadastro.
- **Plaid:** agregador internacional; a integração usa as credenciais próprias do desenvolvedor (ambiente sandbox), que **nunca** devem ser versionadas — neste repositório elas aparecem apenas como variáveis de ambiente (`.env.example`).
- **Lovable:** ferramenta de criação de aplicações web com IA usada para prototipar e publicar a interface do agente.

## O que há neste repositório

| Arquivo | Descrição |
| --- | --- |
| `README.md` | Este documento: contexto, arquitetura, configuração e testes. |
| `index.html` | Protótipo funcional da interface de chat do agente (HTML/CSS/JS puro), com dados **fictícios** de demonstração e a melhoria de gastos por categoria. Abra no navegador para testar. |
| `mcp-config.json` | Configuração de exemplo do servidor MCP (Pluggy público + Plaid via variáveis de ambiente). |
| `.env.example` | Modelo das variáveis de ambiente necessárias (sem valores reais). |

> **Transparência:** por segurança, nenhuma chave real de API é publicada aqui. O protótipo `index.html` roda com dados fictícios e demonstra o fluxo de conversa e a análise por categoria; para conectar dados reais em sandbox, siga os passos de configuração abaixo com suas próprias credenciais Plaid/Pluggy e publique a interface (por exemplo, no Lovable) apontando para o seu servidor MCP.

## Como configurar

### 1. Explorar a Pluggy via MCP (sem cadastro)

Adicione ao seu cliente MCP (ex.: Claude Desktop, Cursor) a configuração de `mcp-config.json`, que aponta para o servidor público de demonstração da Pluggy, e pergunte, por exemplo: "Quais contas estão conectadas?" e "Mostre as transações recentes".

### 2. Conectar a Plaid (sandbox, com suas chaves)

1. Crie sua conta de desenvolvedor na Plaid e obtenha `client_id` e `secret` do ambiente **sandbox**.
2. Copie `.env.example` para `.env` e preencha os valores **localmente** (o `.env` nunca vai para o Git).
3. Suba o servidor MCP da Plaid com essas variáveis e conecte o cliente MCP a ele.

### 3. Publicar a interface

Use o prompt abaixo no Lovable (ou abra `index.html` localmente) para gerar a tela do agente:

> Crie uma aplicação web de chat para um agente financeiro chamado "Banco no Bolso". Interface limpa, em português, com campo de mensagem, sugestões rápidas ("Meu saldo", "Gastos por categoria", "Últimas transações") e respostas formatadas com valores em reais. Conecte as respostas a um servidor MCP de dados bancários (Pluggy/Plaid). Nunca exponha chaves de API no front-end.

## Melhoria implementada: gastos por categoria

Além do saldo e das transações, o agente agrupa os débitos do mês por categoria (alimentação, transporte, moradia, lazer, saúde, assinaturas) e apresenta o total e o percentual de cada uma — a pergunta que o cliente realmente faz ("para onde foi meu dinheiro?") respondida em uma frase. No protótipo, essa análise roda sobre os dados fictícios de demonstração.

## Exemplos de interação (dados fictícios do protótipo)

- **Cliente:** Qual é o meu saldo?  
  **Agente:** Seu saldo atual é **R$ 4.382,17** (conta corrente, dados de demonstração).
- **Cliente:** Quanto gastei com alimentação?  
  **Agente:** Em alimentação você gastou **R$ 612,40** este mês (mercado e restaurantes).
- **Cliente:** Gastos por categoria  
  **Agente:** Moradia R$ 1.450,00 (52%) · Alimentação R$ 612,40 (22%) · Transporte R$ 318,90 (11%) · Lazer R$ 240,00 (9%) · Assinaturas R$ 89,70 (3%) · Saúde R$ 75,00 (3%).

## Segurança e boas práticas

- Chaves de API apenas em variáveis de ambiente, nunca no código nem no repositório.
- Ambientes **sandbox** para desenvolvimento; dados reais só com consentimento explícito do cliente (Open Finance/LGPD).
- O agente apenas **consulta** informações; nenhuma operação de movimentação é executada sem confirmação e autenticação reforçada.
- Respostas sempre indicando a fonte e o período dos dados.

## Testes realizados

- Protótipo `index.html`: perguntas de saldo, últimas transações e gastos por categoria respondidas com os dados fictícios; sugestões rápidas funcionais.
- Configuração MCP validada quanto ao formato (JSON) e aos nomes das variáveis de ambiente.
- Checklist de segurança: nenhum segredo no repositório (`.env` ignorado, apenas `.env.example`).

## Próximos passos

- Conectar o servidor MCP da Pluggy com um item real de sandbox e trocar os dados fictícios pelas respostas da ferramenta.
- Publicar a interface no Lovable e registrar a URL pública aqui.
- Adicionar alertas proativos (ex.: gasto acima da média na categoria) e resumo semanal automático.
