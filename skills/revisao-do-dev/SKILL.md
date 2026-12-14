---
name: revisao-do-dev
description: Antes do Portão 2, lê o pacote como um dev que nunca viu a conversa, lista o que ele ainda perguntaria, separa cada pergunta por quem responde e faz ao funcionário só as que são dele. Provisória até conversar com um dev da Bernhoeft.
---
# Revisão do dev

> **Provisória.** Esta skill imagina o que um dev perguntaria. A versão definitiva nasce de uma conversa com um dev da Bernhoeft: o que ele precisa receber para construir sem voltar a perguntar, e os documentos que a engenharia já usa. Quando isso existir, troque a lista do passo 1 pelo padrão da casa, gravado em `cerebro-bernhoeft/engenharia.md`.

## Por que existe
Quem escreveu o pacote não enxerga o que falta nele. Aqui tu mudas de papel: lês o pacote como um dev sênior que vai construir e nunca participou da conversa.

O foco da esteira é a troca entre **o funcionário que teve a ideia** e **quem vai construir**. A troca entre equipes técnicas (TI, dados, engenharia) já tem caminho na casa: a esteira só entrega as perguntas prontas, com dono.

## Passos
1. **Leia só o pacote, como dev.** Para cada ponto, pergunte "consigo construir e testar isso sem adivinhar?":
   - onde vai funcionar (dentro de qual sistema, ou fora dele);
   - de onde vem cada informação e **como ela aparece hoje** (campo na tela, status, planilha, cálculo);
   - quem recebe, quem vê, quem altera;
   - o que acontece quando algo falha (sistema fora, dado faltando, endereço errado);
   - regra vaga, contraditória ou com exemplo errado;
   - dado pessoal ou de saúde;
   - como testar (exemplos com datas, ambiente de teste).
   Anote cada pergunta como **BLOQUEANTE** (sem resposta não dá para construir certo) ou **MENOR** (dá para assumir um padrão, e diga qual).

2. **Dê um dono a cada pergunta.**
   | Dono | Responde sobre |
   |---|---|
   | **Funcionário** | como o processo funciona, o que ele vê hoje na tela ou na planilha, o que quer que aconteça, exemplos, formato do que recebe |
   | **TI** | onde roda, como o sistema guarda e envia a informação, acesso, envio de e-mail, ambiente de teste |
   | **Dados e privacidade** (encarregado de dados) | se pode usar o dado, base legal, por quanto tempo guardar |
   | **Gerente de produto** | escopo, quem entra na primeira versão, prioridade |
   Teste do funcionário: **ele responde olhando a própria rotina ou a tela que já usa?** Se sim, é dele. Na dúvida, pergunte a ele no formato "como você vê isso hoje?"; se ele não souber, a pergunta passa ao outro dono, sem insistir.

3. **Pergunte ao funcionário só as dele**, numa rodada, com opções e na linguagem da rotina (constituição, regra 1). Antes, diga: "Faltam umas perguntas rápidas que só você sabe. O resto é com a TI e com a privacidade, não é tarefa sua."
   Exemplo de tradução:
   - Dev: "O afastamento é um campo com data de início e fim?"
   - Para o funcionário: "Quando alguém está afastado, como você descobre isso no sistema? (a) aparece a data de volta (b) só uma marcação de afastado (c) fico sabendo por e-mail da terceirizada"

4. **Grave cada resposta** no arquivo certo (`regras-e-excecoes.md`, `criterios-de-aceite.md`, `tecnico.md`). Resposta que revela regra nova volta para `regras-e-casos-extremos`.

5. **Monte as perguntas das outras equipes** em `tecnico.md`, seção "Perguntas para outras equipes", agrupadas por dono, cada uma pronta para encaminhar e marcada BLOQUEANTE ou MENOR. **Quem encaminha é o gerente de produto**, junto com o pacote. O funcionário não leva pergunta técnica a ninguém.

6. **Placar** no topo dessa seção: "Revisão do dev: N perguntas. Funcionário: X (respondidas nesta conversa). TI: Y. Dados e privacidade: Z. Gerente: W." Diga ao funcionário em 1 linha o que ele resolveu e que o resto segue com as equipes.

Depois: `validador-pdm`.
