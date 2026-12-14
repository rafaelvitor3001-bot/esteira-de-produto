# Problema: o gestor da contratante não vê com antecedência quem está com ASO perto de vencer

- **Quem trouxe:** analista de gestão de terceiros (homologação) · **Data:** 2026-12-12 · **Caminho:** via rápida, condicionada a TI e DPO (Portão 1, 2026-12-12)
- **A ideia como chegou:** "toda segunda eu perco a manhã inteira montando a lista de quem tá com ASO vencendo... eu entro no Contract, puxo empresa por empresa, jogo no Excel e mando por e-mail pros gestores das contratantes. eu queria que essa lista saísse sozinha. tipo um relatório automático toda segunda."
- **O problema real (em 2 linhas):** O gestor da empresa contratante não recebe, sem trabalho manual, aviso com antecedência de quem da contratante dele está com ASO perto de vencer. Quando um vencimento escapa, o trabalhador é barrado na catraca sem aviso, e a analista perde cerca de 3 h toda segunda montando a lista.
- **Quem sofre (lado):**
  - **Funcionário da Bernhoeft:** analista de gestão de terceiros. Gasta cerca de 3 h por semana e recebe a cobrança.
  - **Empresa contratante:** gestores responsáveis (quantidade por contratante: [PRECISA ESCLARECER]). São surpreendidos na portaria.
  - **Trabalhador terceirizado:** fica barrado na catraca.
  - **Empresa terceirizada:** é cobrada em cima da hora.
- **Como é hoje (passo a passo):**
  1. Toda segunda de manhã, a analista abre o Contract.
  2. Puxa, empresa por empresa (14 contratantes), quem tem ASO vencendo dentro do prazo de antecedência.
  3. Organiza no Excel, por contratante.
  4. Manda e-mail aos gestores responsáveis de cada contratante: nome, função, terceirizada, data de validade do ASO.
  5. O gestor cobra a terceirizada.
  6. Se o ASO vence, a catraca bloqueia.
  - O Contract avisa a **terceirizada** quando o ASO vence. Para o gestor da contratante, a analista não conhece nenhum aviso automático.
- **Quanto custa:** cerca de 3 h por vez · toda segunda (cerca de 12 h por mês) · retrabalho manual · erro: trabalhador barrado sem aviso.
- **Último caso real:** Terça passada (antes de 2026-12-12), um eletricista da Terceirizada B foi barrado na portaria da Cliente A com ASO vencido. O gestor ligou bravo. Se estava na lista da segunda anterior: [PRECISA ESCLARECER].
- **Frequência do incidente:**
  - **Mês passado: 4 trabalhadores barrados por ASO vencido**, todos de contratantes desta analista (segundo ela). Um deles (o eletricista) virou ligação de cobrança do gestor; os outros 3 não têm cobrança confirmada.
  - Meses anteriores: não levantados.
- **Quem pede ou cobra:** gestores das contratantes.
- **De onde vem a informação:** Contract (campos não mapeados).
- **Volume:** 14 contratantes · cerca de 2.300 terceirizados ativos · cerca de 60 ASOs vencendo por mês · 4 barrados no último mês.
- **Risco ou prazo:**
  - Trabalhador barrado.
  - Desgaste com o cliente.
  - Prazo contratual de 45 dias em uma contratante (fictícia: Cliente C), que fica manual no começo. O padrão de 30 dias é prática operacional (decisão do gerente: não apresentar como regra contratual). Se está no contrato de outras contratantes: não se sabe; não bloqueia.
- **Dado sensível:** ASO (saúde). Vai só a data de validade, com nome completo, função e terceirizada. Cada gestor vê só a própria contratante. Aval do DPO pendente.
- **Como saber que resolveu:**
  - A analista deixa de gastar cerca de 3 h por semana (ganho aprovado).
  - Todo gestor recebe o aviso com pelo menos 31 dias de antecedência (ganho aprovado).
  - Menos barrados por ASO vencido: hipótese, medida por 3 meses a partir da base frágil de 4 em um mês.
- **Mapa de cobertura:**
  - Quem sofre: claro
  - Como é hoje: claro
  - Quanto custa: claro
  - Último caso real: parcial
  - Quem cobra: claro
  - De onde vem: claro
  - Resolvido: claro
  - Volume: parcial (gestores por contratante; histórico de barrados)
  - Risco: claro
  - Dado sensível: parcial (aval do DPO)
- **[PRECISA ESCLARECER]:**
  - Os 4 barrados (inclusive o eletricista) estavam na lista da segunda anterior? Já estavam vencidos? → analista (Excel; não bloqueia)
  - Barrados nos meses anteriores → analista / coordenação
  - Quantos gestores por contratante → analista (último e-mail de segunda) / TI
  - Outras analistas fazem a mesma rotina? → coordenação de gestão de terceiros (a analista pergunta)
  - Perguntas da TI, do DPO e do gerente → ver `tecnico.md`, "Perguntas para outras equipes"