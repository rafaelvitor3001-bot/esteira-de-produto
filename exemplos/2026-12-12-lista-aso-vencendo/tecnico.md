# Técnico: e-mail semanal de ASO a vencer para o gestor da contratante

## Dados
| Informação | Origem | Dono | Atualização | Sensível? |
|---|---|---|---|---|
| Nome completo do trabalhador | Contract | Gestão de terceiros (cadastro) | No cadastro e na alteração | Pessoal |
| Função | Contract | Gestão de terceiros | Eventual | Pessoal |
| Terceirizada do trabalhador | Contract | Gestão de terceiros | Eventual | Não |
| Contratante(s) onde o trabalhador atua | Contract | Gestão de terceiros | Eventual | Não |
| Data de validade do ASO (vigente) | Contract | Gestão de terceiros (após conferência) | A cada ASO conferido | Ligado a saúde: só a data |
| Situação do ASO novo ("aguardando conferência") | Contract | Gestão de terceiros | Contínua | Ligado a saúde: só a situação |
| Situação do trabalhador (ativo / desligado) | Contract: aparece "desligado" na ficha, com data (analista, de cabeça; T7) | Gestão de terceiros | Contínua | Pessoal |
| Afastado (sim/não) | Contract: marcação na ficha. A data de volta nem sempre é preenchida e não é usada. Retirada manual, normalmente pela analista quando a terceirizada avisa (às vezes a terceirizada esquece); se sai sozinha: T13 | Gestão de terceiros (analista) | Contínua | **Sensível**: filtro; nunca exibir ao cliente nem guardar motivo. Só pode aparecer no aviso interno se E11 (b) for aprovada |
| Gestor(es) da contratante e e-mail | [PRECISA ESCLARECER]: existe no Contract? (T2) | [PRECISA ESCLARECER] | Eventual | Pessoal (do gestor) |
| Local da portaria (cidade/UF) por contratante | O cadastro da contratante no Contract tem o endereço da **empresa**, que pode não ser o da portaria (analista, 2026-12-14). Endereço de portaria/unidade: [PRECISA ESCLARECER] (T6, G2) | [PRECISA ESCLARECER] | Raro | Não |
| Calendário de feriados (nacional, estadual, municipal) | [SISTEMA NÃO MAPEADO]: fonte a definir (T6) | TI | Anual | Não |
| Marcação "aviso manual" (contratante de 45 dias) | Lista simples de exclusão mantida pela TI (sem campo novo por contrato) | Gestão de terceiros pede, TI mantém | Raro | Não |
| E-mail geral da equipe de gestão de terceiros | [PRECISA ESCLARECER]: a analista confirma com a coordenação | Gestão de terceiros | Raro | Não |
| Destinatários dos avisos internos | Analista + e-mail geral da equipe (R20) | Gestão de terceiros | Raro | Não |

## Integrações
- **Contract:** leitura de trabalhadores, ASO, situação, marcação de afastado, contratantes e, se existir, gestores e endereço de portaria. **Sem escrita.**
- **Envio de e-mail:**
  - reaproveitar o envio que o Contract já faz à terceirizada no vencimento do ASO;
  - disparo às segundas, até 7h;
  - novas tentativas até 12h.
  - Se não for reaproveitável, a ideia volta para refinamento (condição do Portão 1).
- **Calendário de feriados:** [SISTEMA NÃO MAPEADO].
- **Retorno de e-mail inválido:** a TI confirma se o envio atual recebe esse retorno (T5).

## Permissões (por lado)
- **Funcionário da Bernhoeft:**
  - **Analista de gestão de terceiros e e-mail geral da equipe:**
    - recebem os avisos internos: nomes de contratantes, sem trabalhadores (R20);
    - se E11 (b) for aprovada, também a lista de afastados com ASO vencido ou a vencer (sem motivo).
  - **Analista:**
    - mantém cadastros no Contract, inclusive a marcação de afastado, como hoje;
    - o reenvio é manual, fora do sistema.
- **Empresa contratante (gestor):** recebe por e-mail só os trabalhadores da própria contratante, um e-mail por contratante. Nenhuma tela nem acesso novo. Nunca recebe informação de afastamento.
- **Empresa terceirizada:** nada muda; não recebe cópia.
- **Trabalhador terceirizado:** não recebe nada. Seus dados aparecem só para o gestor de cada contratante onde atua e, se E11 (b) for aprovada, para a equipe interna.

## LGPD
- **Dados pessoais ao cliente:** nome completo (pedido para evitar confusão entre homônimos), função, terceirizada, data de validade do ASO e prazo.
- **Dado de saúde:**
  - Do ASO, só a data.
  - Nunca anexo, apto/inapto ou CID.
  - "Afastado" é filtro e nunca vai ao cliente.
  - Se E11 (b) for aprovada, a condição de afastado aparece só no aviso interno (analista e e-mail geral da equipe), sem motivo. Aval: D5.
- **Mínimo necessário:**
  - Os avisos de problema não levam nomes de trabalhadores; a única exceção possível é E11 (b).
  - Sem cópias ao cliente além do gestor.
- **Base legal provável:** *suposição a confirmar com o DPO.* Execução do contrato de gestão de terceiros e obrigações de saúde e segurança do trabalho.
- **Retenção dos registros de envio:** [PRECISA ESCLARECER] → DPO.
- **Aval do DPO: BLOQUEANTE.**
  - Se pedir ajuste: ajustar antes de construir.
  - Se vetar nomes: volta para refinamento.

## Volume
- **Carteira desta analista:** 14 contratantes (13 no automático), cerca de 2.300 ativos, cerca de 60 ASOs vencendo por mês.
- **Por segunda:** até 13 e-mails × gestores por contratante ([PRECISA ESCLARECER]), mais os avisos internos (2 destinatários).
- **Na janela:** cerca de 75 ASOs na janela de 37 dias na carteira, mais os vencidos ativos.
- **Pico:** segunda, até 7h.
- **Outras analistas:** se fizerem a mesma rotina e a abrangência for "todas as contratantes" (G1), o volume cresce (não levantado).

## Perguntas que o dev faria (já respondidas)
1. **P:** Quem entra? **R:** Ativos, sem marcação de afastado, com ASO cadastrado, com prazo até envio + 37 dias, ou vencidos (R2, R3, E2, E6).
2. **P:** Como se calcula o prazo? **R:** Pela validade. Se cair em sábado, domingo ou feriado do local da portaria, vale o dia útil anterior. Vencido = prazo ≤ dia do envio (Definições, R12, R16).
3. **P:** ASO novo não conferido muda a data? **R:** Não (E1).
4. **P:** Um e-mail por gestor ou por contratante? **R:** Por contratante (R14).
5. **P:** E-mail vazio? **R:** Não envia (R9).
6. **P:** Horário e feriado na segunda? **R:** Até 7h, mesmo em feriado (R1, R10).
7. **P:** Falha? **R:** Novas tentativas até 12h. Depois, aviso à analista e ao e-mail geral da equipe com os nomes das contratantes. Falta de gestor ou endereço inválido também geram aviso (E5, E7, E8, R20).
8. **P:** Ordenação? **R:** Vencidos no topo; depois por prazo ajustado, crescente (R17).
9. **P:** Reenvio? **R:** Não há nesta versão; é manual (E10).
10. **P:** Cópias? **R:** Nenhuma além do(s) gestor(es) (R11).
11. **P:** Afastamento usa a data de volta? **R:** Não; vale só a marcação no dia do envio (E2).
12. **P:** E o afastado que já voltou, mas continua com a marcação? **R:** Depende de G5. Se (b), ele aparece no aviso interno; se (a), em nenhum lugar (E11, CA-E11).

## Perguntas para outras equipes (revisão do dev, 2026-12-14)
**Placar:** Revisão do dev: 29 perguntas. Funcionário: 5 (respondidas nesta conversa; F3 com uma contagem MENOR que a analista vai conferir sem pressa). TI: 14. Dados e privacidade: 5. Gerente: 5.
- F5 passou para a TI (T14), porque a analista não sabe.
- D5 e G5 nasceram da resposta F6.

**Encaminhamento:**
- Quem encaminha: o gerente de produto, junto com o pacote. A analista só repassa os contatos.
- Contatos de TI e DPO: a analista pediu de novo à coordenação em 2026-12-14, junto com a pergunta sobre outras analistas e o e-mail geral da equipe.

**Correções feitas na revisão (sem pergunta):**
- CA-E1: a data de exemplo caía num sábado (20/02/2027), o que contradizia R13. Trocada por qui 18/02/2027.
- CA-R4: "Cliente C" era o mesmo nome fictício da contratante de 45 dias (manual). Trocado por Cliente D.

### Funcionário (todas respondidas em 2026-12-14)
1. **F1:** afastamento é uma marcação na ficha; a data de volta só às vezes existe. A analista normalmente retira a marcação quando a terceirizada avisa. Se sai sozinha, ela não sabe (vai para T13). Gravado em E2 e CA-E2.
2. **F2** (de cabeça): desligado aparece na ficha, com data. Gravado em E4; T7 confirma.
3. **F3** (parcial):
   - O cadastro da contratante tem o endereço da empresa, que pode não ser o da portaria (vai para T6 e G2).
   - [MENOR] Quantas das 14 têm mais de uma unidade: a analista lembra de 1 ou 2 e vai conferir.
4. **F4:** avisos de problema vão para a analista e para o e-mail geral da equipe, porque a cobertura de férias muda conforme a escala. Virou R20 e CA-R20.
5. **F5:** a analista não sabe; passou para a TI (T14).
6. **F6:** prefere a opção (b), lista interna de afastados com ASO vencido ou a vencer. Aceita a (a) no começo se o gerente achar grande. Confirma que hoje a terceirizada às vezes esquece de avisar a volta. Gravado em E11 e CA-E11.

### TI
1. **T1** [BLOQUEANTE] Onde roda: rotina agendada dentro do Contract ou serviço à parte que lê o Contract?
2. **T2** [BLOQUEANTE] O Contract tem cadastro do gestor de cada contratante, com e-mail? Aceita mais de um gestor por contratante?
3. **T3** [BLOQUEANTE] O envio que já existe (aviso de vencimento à terceirizada) pode ser reaproveitado com disparo às segundas até 7h e novas tentativas até 12h?
4. **T4** [BLOQUEANTE] Esforço: ajuste pequeno ou grande? É a condição da via rápida. Informe também o esforço extra da opção E11 (b).
5. **T5** [MENOR] O envio atual recebe o retorno de endereço inválido? *Padrão se não receber:* E8 fica fora da primeira versão (decisão em G3).
6. **T6** [BLOQUEANTE] Local da portaria e feriados:
   - O cadastro da contratante tem só o endereço da empresa (segundo a analista). Existe no Contract endereço de unidade ou portaria, com cidade e UF?
   - Existe fonte de feriados estaduais e municipais, ou é preciso uma nova (R12, E9)?
7. **T7** [MENOR] Como o Contract guarda os dados abaixo? *Padrão:* os mesmos campos que a ficha mostra hoje.
   - a situação ativo/desligado por contratante, com data (segundo a analista);
   - a marcação de afastado;
   - o ASO vigente separado do ASO "aguardando conferência";
   - a função.
8. **T8** [MENOR] Exclusão da contratante de 45 dias (R7). *Padrão:* lista fixa mantida pela TI, alterada a pedido da gestão de terceiros.
9. **T9** [MENOR] De que endereço o e-mail sai, e o "responder" vai para onde? *Padrão:* mesmo remetente do aviso atual; resposta para o e-mail geral da equipe (R19).
10. **T10** [MENOR] Fuso das 7h e das 12h. *Padrão:* horário de Brasília.
11. **T11** [MENOR] Existe ambiente de teste com dado fictício? Como simular segunda e feriado? *Padrão:* testar com os exemplos de `criterios-de-aceite.md`.
12. **T12** [MENOR] O que fica registrado de cada envio (para medição e auditoria)? *Padrão:* data, contratante, destinatário e quantidade de linhas, sem nome de trabalhador. A retenção é decidida pelo DPO (D3).
13. **T13** [MENOR] A marcação de afastado sai sozinha quando há data de volta, ou só manualmente? *Padrão:* vale só a marcação no dia do envio, como estiver (E2).
14. **T14** [MENOR] O Contract permite o mesmo trabalhador em dois contratos da mesma terceirizada na mesma contratante? Se sim, como aparece? *Padrão:* uma linha só por trabalhador no e-mail (R4).

### Dados e privacidade
1. **D1** [BLOQUEANTE] Aval para enviar ao gestor da contratante: nome completo, função, terceirizada, data de validade do ASO e prazo. Sem anexo, apto/inapto, CID ou afastamento.
2. **D2** [MENOR] Base legal. *Suposição:* execução do contrato de gestão de terceiros e obrigações de saúde e segurança do trabalho.
3. **D3** [MENOR] Retenção e conteúdo permitido do registro de envios (T12). *Padrão:* registro sem nome de trabalhador.
4. **D4** [MENOR] Usar "afastado" como filtro, sem exibir ao cliente nem guardar o motivo, está ok? *Padrão:* sim, nesses termos.
5. **D5** [MENOR] Opção E11 (b): pode ir ao e-mail geral da equipe interna, toda segunda, uma lista com nome, terceirizada, contratante e validade do ASO de quem está com a marcação de afastado (sem motivo)? A equipe já vê essa marcação no Contract. *Padrão se não houver aval:* opção (a).

### Gerente de produto
1. **G1** [BLOQUEANTE] Abrangência: o envio vale só para as 13 contratantes desta analista ou para todas as contratantes do Contract? Depende também de outras analistas fazerem a mesma lista (a analista vai perguntar à coordenação).
2. **G2** [MENOR] E se a TI não tiver endereço de portaria nem feriados estaduais e municipais (T6)? *Padrão:* aguardar T6.
   - Opção: a primeira versão usa só os feriados nacionais, ou o endereço da empresa. Nesses casos o prazo pode sair 1 dia útil depois do real.
   - Ou isso tira a ideia da via rápida?
3. **G3** [MENOR] Se o envio não receber o retorno de endereço inválido (T5), E8 sai da primeira versão? *Padrão:* sai, e a analista descobre como hoje.
4. **G4** [MENOR] Medição de 3 meses: quem registra barrados e horas, e onde? *Padrão:* a analista anota por mês e o gerente consolida.
5. **G5** [MENOR] E11, afastado que voltou sem a marcação retirada. *Padrão se G5 ficar sem resposta:* opção (a).
   - **Opção (b), preferência da analista:** lista interna toda segunda com os afastados com ASO vencido ou a vencer. Fecha um furo real: a terceirizada esquece de avisar a volta.
   - **Opção (a), aceita pela analista no começo:** confiar na marcação, como hoje.
   - A (b) cabe na via rápida? Depende de T4 e D5.

## [PRECISA ESCLARECER]
Ver "Perguntas para outras equipes" acima. Resumo do que bloqueia:
- **TI:** T1, T2, T3, T4, T6.
- **DPO:** D1.
- **Gerente:** G1.
- **Nenhuma pergunta bloqueante da analista em aberto.** Pendentes MENORES dela:
  - contagem de contratantes com mais de uma unidade;
  - endereço do e-mail geral da equipe (necessário antes de o envio começar).