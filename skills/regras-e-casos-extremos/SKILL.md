---
name: regras-e-casos-extremos
description: Tira as regras de negócio que estão na cabeça do funcionário, por exemplo e por caso extremo, e escreve critérios de aceite testáveis (Dado / Quando / Então).
---
# Regras e casos extremos

Referências adaptadas: lente "caçador de casos extremos" do BMAD e seção de casos-limite do Spec Kit.

## Por que importa
A regra que ninguém escreveu é a que quebra o sistema depois de pronto. Ela só aparece quando você pergunta **pelo caso**, não pela regra. "Tem mais alguma regra?" não funciona. "E se o terceirizado estiver afastado?" funciona.

## Passos
1. **Regra principal por exemplo:** peça um caso normal e descreva de volta como regra. "Então: quando X, o sistema faz Y. Certo?"
2. **Percorra os casos extremos**, um por um, em rodadas de 3 a 5 perguntas no formato "E se...?". Use primeiro os de `cerebro-bernhoeft/casos-limite.md` da área. Categorias mínimas:
   - **Tempo:** vence hoje, venceu ontem, vence no fim de semana ou feriado, prazo diferente por cliente.
   - **Pessoa:** afastado, de férias, desligado, recém-contratado, transferido de contrato.
   - **Empresa:** contratante com regra própria, terceirizada com mais de um contrato, empresa nova sem histórico.
   - **Documento:** faltando, ilegível, errado, enviado duas vezes, substituído.
   - **Quem pode ver e fazer:** quem vê, quem altera, quem aprova, o que o cliente vê.
   - **Volume e exceção:** e se forem 10 vezes mais casos? E se o sistema de origem estiver fora?
3. **Liste o que ficou sem resposta** como [PRECISA ESCLARECER] com a pessoa certa para responder.
4. **Peça confirmação** de cada regra (lista curta, a pessoa responde "ok" ou corrige).

## Saída
- `ideias/<pasta>/regras-e-excecoes.md` (regras numeradas R1, R2... e exceções E1, E2...).
- `ideias/<pasta>/criterios-de-aceite.md` no formato **Dado / Quando / Então**, um por regra e exceção.
- Mande os casos extremos novos para a `memoria-bernhoeft`. Depois: `prototipo`.
