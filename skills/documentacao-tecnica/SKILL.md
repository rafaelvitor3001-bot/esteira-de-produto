---
name: documentacao-tecnica
description: Escreve o lado técnico do pacote (dados, de onde vêm, integrações, permissões, LGPD) e responde de antemão as perguntas que o dev faria. Não fala disso com o funcionário.
---
# Documentação técnica

Referência adaptada: modelo de especificação do Spec Kit. **Esta etapa é para o dev.** Com o funcionário, só confirme fatos em linguagem simples ("essa informação vem do Contract ou de planilha?").

## O que escrever em `tecnico.md` (modelo em `modelos/tecnico.md`)
1. **Dados:** cada informação que o sistema usa, de onde vem (sistema, planilha, digitação), quem é o dono, com que frequência muda.
2. **Integrações:** sistemas de origem e destino. Sistema que não está em `cerebro-bernhoeft/sistemas.md` entra como [SISTEMA NÃO MAPEADO] e vira pergunta para a TI.
3. **Permissões:** quem vê, quem altera, quem aprova, por lado (funcionário, empresa contratante, terceirizada, trabalhador).
4. **LGPD:** dados pessoais e sensíveis, mínimo necessário, base legal provável, retenção. Dado de saúde: usar só o estritamente necessário (ex.: data de validade do ASO, nunca o conteúdo).
5. **Volume:** quantos registros, quantos usuários, picos.
6. **Perguntas que o dev faria, já respondidas.** Liste 10. O que não tiver resposta: [PRECISA ESCLARECER] + a quem perguntar.

## Também grave
`fora-do-escopo.md`: o que esta versão **não** faz (para ninguém achar que faz).

Depois: `revisao-do-dev`.
