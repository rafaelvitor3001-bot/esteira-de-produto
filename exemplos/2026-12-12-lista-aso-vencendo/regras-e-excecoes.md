# Regras e exceções: e-mail semanal de ASO a vencer para o gestor da contratante

## Definições
- **Data de validade:** a data do ASO que está no Contract.
- **Prazo:** igual à data de validade. Quando a validade cai em sábado, domingo ou feriado (nacional, estadual ou municipal do local da portaria), o prazo é o dia útil anterior.
- **Vencido:** prazo igual ou anterior ao dia do envio.
- **Ativo:** trabalhador terceirizado ativo na contratante, segundo o Contract, e sem a marcação de afastado na ficha no dia do envio.

## Regras
- **R1:** Toda segunda-feira, até as 7h, o sistema envia automaticamente um e-mail ao(s) gestor(es) responsável(is) de cada empresa contratante. (analista de gestão de terceiros e gerente de produto, 2026-12-12)
- **R2:** O e-mail lista os trabalhadores ativos da contratante com prazo nos próximos 37 dias, contados a partir da segunda do envio. Todo ASO aparece pela primeira vez com pelo menos 31 dias de antecedência. (analista e gerente, 2026-12-12)
- **R3:** ASOs vencidos de trabalhadores ativos aparecem num bloco separado, no topo, sem limite de tempo. (gerente e analista, 2026-12-12)
- **R4:** Cada e-mail traz só os trabalhadores daquela contratante. Cada trabalhador aparece uma única vez por e-mail. (analista, 2026-12-12)
  - "Uma única vez", mesmo com mais de um contrato da terceirizada na mesma contratante, é suposição.
  - A analista não sabe se o caso acontece (2026-12-14); passou para a TI (T14).
- **R5:** Para cada trabalhador vão só 4 colunas: nome completo, função, terceirizada e validade (com prazo, quando diferente). Sem anexo, sem apto/inapto, sem CID, sem menção a afastamento. (analista e gerente, 2026-12-12; aval do DPO pendente)
- **R6:** O mesmo trabalhador pode aparecer em semanas seguidas. (analista, 2026-12-12)
- **R7:** A contratante com prazo contratual de 45 dias fica fora do e-mail automático; o aviso continua manual. (analista e gerente, 2026-12-12)
- **R8:** O e-mail não apresenta o prazo de antecedência como regra contratual. (gerente, 2026-12-12)
- **R9:** Contratante sem nenhum ASO a vencer nem vencido não recebe e-mail na semana. (analista, 2026-12-12)
- **R10:** O e-mail sai na segunda mesmo quando ela é feriado. (analista, 2026-12-12)
- **R11:** O e-mail vai só para o(s) gestor(es) da contratante. Sem cópia para a analista nem para a terceirizada. (analista, 2026-12-12)
- **R12:** O cálculo de prazo considera feriados nacionais, estaduais e municipais do local da portaria. (analista, 2026-12-12)
  - O cadastro da contratante no Contract traz o endereço da empresa, que pode não ser o da portaria (analista, 2026-12-14).
  - Fonte da cidade da portaria: T6 e G2.
- **R13:** Quando prazo e validade são diferentes, o e-mail mostra as duas datas; quando iguais, só a validade. (analista, 2026-12-12)
- **R14:** Gestor responsável por mais de uma contratante recebe um e-mail separado por contratante. (analista, 2026-12-12)
- **R15:** Trabalhador que atua em mais de uma contratante aparece no e-mail de cada uma. (analista, 2026-12-12)
- **R16:** ASO cuja validade é o próprio dia do envio aparece no bloco de vencidos. (analista, 2026-12-12)
- **R17:** Ordem: vencidos no topo; depois os demais por prazo (ajustado, quando houver), do mais próximo ao mais distante. (analista, 2026-12-12)
- **R18:** O e-mail vai direto ao ponto, sem frase de "lista automática", e traz a orientação: "Priorize os vencidos e cobre a renovação dos demais com a terceirizada." (analista, 2026-12-12)
- **R19:** O rodapé traz o e-mail geral da equipe de gestão de terceiros. Endereço: [PRECISA ESCLARECER]; a analista confirma com a coordenação. (analista, 2026-12-12)
- **R20:** Os avisos de problema (E5, E7, E8) vão para a analista **e** para o e-mail geral da equipe, sem nome de trabalhador. Assim alguém vê o aviso nas férias dela, já que a cobertura muda conforme a escala. Única exceção possível: E11, opção (b). (analista, 2026-12-14)

## Exceções e casos extremos
- **E1:** E se o ASO novo aguarda conferência? Então vale a data vigente no Contract. Se ela já passou, o trabalhador fica em vencidos. (analista, 2026-12-12)
- **E2:** E se o trabalhador estiver afastado? (analista, 2026-12-12; detalhado em 2026-12-14)
  - Fica fora enquanto tiver a marcação de afastado na ficha no dia do envio.
  - A data de volta não é usada, porque nem sempre a terceirizada informa.
  - Volta na primeira segunda depois que a marcação é retirada, se ainda tiver pendência. Hoje, normalmente a analista retira quando a terceirizada avisa. Se a marcação sai sozinha: T13.
  - Nada sobre afastamento aparece no e-mail ao gestor.
- **E3:** E se estiver de férias? Então continua na lista. (analista, 2026-12-12)
- **E4:** E se foi desligado? Então sai. Na ficha, aparece como desligado, com data (analista de cabeça, 2026-12-14; TI confirma em T7). Se ainda aparecer como ativo, a analista corrige o cadastro. (analista, 2026-12-12)
- **E5:** E se a contratante tem pendência e não tem gestor cadastrado? Então o e-mail dela não sai, e a analista e o e-mail geral da equipe recebem aviso só com o nome da contratante. (analista, 2026-12-12; destinatários em 2026-12-14)
- **E6:** E se o trabalhador não tem ASO cadastrado? Então fica fora (homologação). (analista, 2026-12-12)
- **E7:** E se o Contract estiver fora do ar na hora do envio? Então o sistema tenta de novo até 12h de segunda. As contratantes que não receberam até lá vão, por nome, num aviso à analista e ao e-mail geral da equipe. (analista, 2026-12-12)
- **E8:** E se o endereço do gestor voltar inválido? Então a analista e o e-mail geral da equipe recebem aviso com o nome da contratante. (analista, 2026-12-12; depende de T5)
- **E9:** E se a contratante tiver portarias em cidades diferentes? [PRECISA ESCLARECER]
  - A analista lembra de uma ou duas, das 14, com mais de uma unidade; vai conferir (MENOR, sem pressa).
  - O cadastro traz só o endereço da empresa (T6, G2).
- **E10:** E se a analista corrigir o cadastro na segunda e quiser reenviar? Então ela envia manualmente, como hoje, só para aquela contratante. Não há botão de reenvio nesta versão. (analista, 2026-12-14)
- **E11:** E se a pessoa já voltou do afastamento, mas a marcação ainda não foi retirada? (analista, 2026-12-14)
  - Hoje isso acontece: a terceirizada esquece de avisar a volta, e a analista só descobre quando alguém pergunta.
  - Nesse caso, ela continua fora do e-mail ao gestor. Se o ASO vencer nesse meio-tempo, o gestor não é avisado.
  - **Preferência da analista, opção (b):** toda segunda, o aviso interno (só para a analista e o e-mail geral da equipe) lista quem está com a marcação de afastado e com ASO vencido ou a vencer na janela.
    - Vai nome, terceirizada, contratante e validade. Nunca o motivo do afastamento.
    - Com isso, a analista confere com a terceirizada se a pessoa voltou e retira a marcação.
    - Essa lista nunca vai ao gestor.
  - **Alternativa aceita por ela, opção (a):** se o gerente achar que (b) aumenta demais ou atrasa, o e-mail só confia na marcação, como hoje.
  - **Decisão:** gerente (G5), com aval do DPO para (b) (D5).

## [PRECISA ESCLARECER]
Lista completa, com dono e marca BLOQUEANTE/MENOR, em `tecnico.md` ("Perguntas para outras equipes").
- **BLOQUEANTE · TI** (responsável técnico pelo Contract; contato via coordenação): onde roda; cadastro do gestor com e-mail; reaproveitamento do envio; esforço; endereço da portaria e feriados locais.
- **BLOQUEANTE · DPO** (contato via coordenação): aval dos campos, inclusive nome completo.
- **BLOQUEANTE · Gerente:** abrangência (só as contratantes desta analista ou todas).
- **Gerente + DPO:** E11, opção (b) ou (a) (G5, D5).
- **Analista (MENOR, sem pressa):**
  - quantas contratantes têm mais de uma unidade (E9);
  - endereço do e-mail geral da equipe (R19; vai confirmar com a coordenação, necessário antes de o envio começar).
- **Analista / coordenação:** os 30 dias estão no contrato de outras contratantes? (não bloqueia; R8)