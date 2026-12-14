---
name: prototipo
description: Monta o protótipo das telas com dado fictício no padrão visual da Bernhoeft. Busca 3 referências de layout, escolhe a melhor por critérios escritos e usa a reação do funcionário para achar regra que faltou.
---
# Protótipo

## Antes de começar
Leia `cerebro-bernhoeft/design/padrao-visual.md` (cor, fonte e componentes fixos) e `cerebro-bernhoeft/design/referencias-de-layout.md`. **Só o layout muda de ideia para ideia.**

## Passos
1. **Tipo de tela, pela solução decidida** (não pelo pedido inicial): **lista** (com filtro), **painel** (números e alertas), **alerta ou e-mail**, **formulário**. Se a solução é um e-mail, o protótipo é o e-mail, não uma tela nova.

2. **Busque 3 referências de layout.**
   - **Com o 21st conectado** (veja "Como conectar o 21st"): uma busca por tipo de tela, em palavras simples e em inglês ("data table with status", "email digest", "dashboard cards"). Olhe as miniaturas. Descarte o que for página de venda, enfeite ou outro assunto.
   - **Sem conexão:** use a biblioteca. Nunca invente uma referência.
   - **As 3 precisam ter estruturas diferentes** (ex.: blocos separados, tabela única, cartão por item), não 3 variações da mesma.

3. **Escolha uma pelos critérios abaixo, nesta ordem.** Escreva 1 linha por referência.
   1. **O que a pessoa procura primeiro aparece primeiro** (ex.: o gestor quer saber o que está vencido).
   2. **Segue as regras do pacote** (ordem, agrupamento, colunas que o funcionário validou).
   3. **Aguenta o volume real** (30 linhas, 14 clientes) sem virar rolagem infinita.
   4. **Situação legível sem cor**, pela forma (cheia, contorno, texto).
   5. **Funciona onde vai abrir** (Outlook, celular, sistema interno).
   6. **Cara de produto de verdade:** nada de degradê, ilustração, cartão grande com ícone.
   Na dúvida entre duas, fique com a mais simples.

4. **Monte** com o padrão visual e **dado fictício** (nomes como "Ricardo Alves", empresas "Cliente A", "Terceirizada B"). Nunca dado real. Marque "Protótipo · dados fictícios".

5. **Mostre ao funcionário e pergunte em rodada:** "O que falta para você usar isso amanhã? O que está sobrando? Tem algum caso aqui que não apareceu?" O funcionário opina sobre o conteúdo e a ordem, não sobre cor.

6. **Faltou regra?** Volte para `regras-e-casos-extremos`, grave a regra e atualize o protótipo.

## Saída
`ideias/<pasta>/prototipo.md`: o que cada tela mostra, link do protótipo, **as 3 referências com link e a linha de cada uma, a escolhida e o motivo**, o que o funcionário validou e o que pediu para mudar. Referência nova escolhida vai também para `referencias-de-layout.md`. Depois: `documentacao-tecnica`.

## Como conectar o 21st
O 21st (21st.dev) é uma biblioteca de telas e componentes. Conta grátis. **Buscar e ver as miniaturas não gasta crédito.** Só baixar o código gasta, e aqui não precisa: leva-se a estrutura, não o código.
1. Crie a conta em 21st.dev e gere a chave em https://21st.dev/mcp. A chave é pessoal ou da empresa, nunca de outra pessoa, e fica só no campo de conexão. Nunca em arquivo, conversa ou repositório.
2. Conecte o servidor `https://21st.dev/api/mcp`:
   - **Lovable:** Conectores > Adicionar personalizado > Servidor MCP. URL acima, autenticação por chave de API. Fica só para quem conectou; dá para compartilhar o modelo com o workspace, e cada pessoa conecta com a própria chave.
   - **Claude Code:** `claude mcp add --transport http 21st https://21st.dev/api/mcp --header "x-api-key: <tua chave>"`.
   - **Outra IA:** procure "conectores" ou "servidores MCP" nas configurações. Se ela não tiver, use a biblioteca.
3. Para testar, peça "busque no 21st uma tabela com situação". Se vierem miniaturas, está conectado.
