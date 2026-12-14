# Critérios de aceite: e-mail semanal de ASO a vencer para o gestor da contratante

Datas de exemplo fictícias. Envio de referência: segunda 01/03/2027. Janela até 07/04/2027.

## Regras
- **CA-R1:** Dado que uma contratante tem pelo menos um trabalhador ativo com ASO vencido ou na janela, quando chega a segunda-feira, então o e-mail é enviado ao(s) gestor(es) cadastrado(s) até as 7h.
- **CA-R2:** Dado o envio em 01/03/2027, quando o trabalhador ativo tem prazo entre 02/03/2027 e 07/04/2027, então ele aparece em "a vencer". Com prazo 08/04/2027, ele não aparece.
- **CA-R3:** Dado um trabalhador ativo com ASO vencido em 15/12/2026, quando o e-mail de 01/03/2027 é montado, então ele aparece no bloco de vencidos, acima de "a vencer".
- **CA-R4:** Dado que a Terceirizada B atende a Cliente A e a Cliente D, quando o e-mail da Cliente A é montado, então nenhum trabalhador que atua só na Cliente D aparece nele, e nenhum trabalhador aparece duas vezes.
- **CA-R5:** Dado qualquer trabalhador listado, quando o e-mail é gerado, então aparecem só nome completo, função, terceirizada e validade (com prazo, se diferente). Sem anexo, apto/inapto, CID ou menção a afastamento.
- **CA-R6:** Dado um trabalhador listado em 01/03/2027 que não renovou o ASO, quando o e-mail de 08/03/2027 é montado, então ele aparece de novo.
- **CA-R7:** Dado a contratante marcada como "aviso manual", quando chega a segunda, então nenhum e-mail automático é enviado a ela.
- **CA-R8:** Dado o texto do e-mail, quando um revisor o lê, então não há frase dizendo que o prazo de antecedência é obrigação contratual.
- **CA-R9:** Dado uma contratante sem trabalhadores vencidos nem na janela, quando chega a segunda, então nenhum e-mail é enviado a ela.
- **CA-R10:** Dado que a segunda é feriado nacional, quando chega esse dia, então o e-mail é enviado normalmente até as 7h.
- **CA-R11:** Dado o e-mail enviado ao gestor, quando se olham os destinatários, então não há cópia para a analista nem para a terceirizada.
- **CA-R12:** Dado um ASO com validade numa terça que é feriado municipal na cidade da portaria, quando o prazo é calculado, então o prazo é a segunda-feira anterior.
- **CA-R13:** Dado validade sáb 03/04/2027, quando o e-mail é gerado, então mostra "validade sáb 03/04/2027 · prazo sex 02/04/2027". Dado validade qua 10/03/2027, então mostra só "qua 10/03/2027".
- **CA-R14:** Dado um gestor responsável pela Cliente A e pela Cliente D, ambas com pendência, quando chega a segunda, então ele recebe dois e-mails.
- **CA-R15:** Dado um trabalhador na Cliente A e na Cliente D com ASO na janela, quando os e-mails são montados, então ele aparece nos dois.
- **CA-R16:** Dado validade seg 01/03/2027 (dia útil), quando o e-mail de 01/03/2027 é montado, então o ASO aparece em vencidos.
- **CA-R17:** Dado um ASO com validade sáb 03/04/2027 (prazo sex 02/04/2027) e outro com validade ter 06/04/2027, quando a lista é ordenada, então o de prazo 02/04/2027 vem antes.
- **CA-R18:** Dado o e-mail gerado, quando um revisor o lê, então não há a frase "lista automática" e aparece "Priorize os vencidos e cobre a renovação dos demais com a terceirizada."
- **CA-R19:** Dado o e-mail gerado, quando se olha o rodapé, então aparece o e-mail geral da equipe de gestão de terceiros, e não o e-mail pessoal de uma analista.
- **CA-R20:** Dado qualquer aviso de problema (E5, E7 ou E8), quando ele é enviado, então vai para a analista e para o e-mail geral da equipe, e não traz nome de trabalhador.

## Exceções
- **CA-E1:** Dado ASO antigo com validade qui 18/02/2027 e ASO novo aguardando conferência, quando o e-mail de 01/03/2027 é montado, então o trabalhador aparece em vencidos com 18/02/2027.
- **CA-E2:** Afastamento:
  - Dado um trabalhador com a marcação de afastado na ficha em 01/03/2027, quando o e-mail de 01/03/2027 é montado, então ele não aparece, mesmo que haja data de volta anterior a 01/03/2027.
  - Dado que a marcação foi retirada na qua 03/03/2027 e o ASO está vencido, quando o e-mail de 08/03/2027 é montado, então ele aparece em vencidos.
- **CA-E3:** Dado um trabalhador de férias com ASO na janela, quando o e-mail é montado, então ele aparece.
- **CA-E4:** Dado um trabalhador marcado como desligado na contratante, quando o e-mail é montado, então ele não aparece.
- **CA-E5:** Dado uma contratante com pendência e sem gestor cadastrado, quando chega a segunda, então o e-mail não é enviado. A analista e o e-mail geral da equipe recebem aviso só com o nome da contratante.
- **CA-E6:** Dado um trabalhador ativo sem ASO cadastrado, quando o e-mail é montado, então ele não aparece.
- **CA-E7:** Dado o Contract fora do ar às 7h, quando o sistema tenta enviar, então tenta de novo até 12h. Se às 12h alguma contratante não recebeu, a analista e o e-mail geral da equipe recebem aviso com os nomes dessas contratantes.
- **CA-E8:** Dado que o e-mail do gestor volta como inválido, quando o retorno chega, então a analista e o e-mail geral da equipe recebem aviso com o nome da contratante. (Depende de T5.)
- **CA-E9:** [PRECISA ESCLARECER] Contratante com portarias em cidades diferentes (E9).
- **CA-E11:** Afastado com a marcação ainda ativa e ASO vencido ou a vencer. Vale **um** dos dois, conforme a decisão do gerente (G5):
  - **Se (b):**
    - Dado R. Alves (fictício), com a marcação de afastado e ASO vencido em qui 18/02/2027, quando chega a segunda 01/03/2027, então o aviso interno à analista e ao e-mail geral da equipe lista R. Alves com terceirizada, contratante e validade, sem motivo do afastamento.
    - E o e-mail ao gestor não traz R. Alves.
    - Dado que não há afastado com ASO vencido ou a vencer, então essa parte do aviso interno não aparece.
  - **Se (a):** Dado o mesmo caso, quando chega a segunda, então R. Alves não aparece em nenhum e-mail nem aviso.