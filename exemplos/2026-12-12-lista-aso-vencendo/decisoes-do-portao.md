# Decisões dos portões: e-mail semanal de ASO a vencer para o gestor da contratante

## Já existe?
- **A casa já tem:**
  - Contract (segundo a analista; a TI confirma): ficha mostra ASO vencido; e-mail à **terceirizada** no vencimento.
  - Para o gestor da contratante, nenhum aviso automático conhecido.
  - Dados já estão no Contract. Cadastro do gestor: [PRECISA ESCLARECER] → TI.
  - `ideias-anteriores.md`: nada.
- **O mercado vende:** [PESQUISA PENDENTE] (sem internet; não bloqueia). Buscas sugeridas:
  1. "controle de vencimento de documentos de terceirizados alerta"
  2. "alerta de vencimento de ASO para gestor da contratante"
  3. "portal de gestão de terceiros painel documentos a vencer por empresa"
- **Outros fazem assim:** *Suposição sem link, não é evidência.*

## Portão 1 (vale a pena?)
- **Decisão 1:** voltar para refinamento · 2026-12-12 · Evidência de um caso só, volume pequeno, tela desnecessária.
- **Decisão 2 do gerente de produto: VIA RÁPIDA, condicionada a TI e DPO** · 2026-12-12
  - **Motivo:** 4 barrados num mês e ~12 h/mês manuais bastam para fatia pequena. Ganho aprovado: horas e aviso regular. Redução de barrados é hipótese.
  - **Escopo:**
    - e-mail toda segunda ao gestor, só da própria contratante;
    - janela de 37 dias;
    - vencidos ativos em bloco no topo;
    - contratante de 45 dias manual;
    - sem tela, anexo, apto/inapto ou CID;
    - 30 dias não apresentados como regra contratual.
  - **Condições:**
    | Se | Então |
    |---|---|
    | TI confirma cadastro do gestor, reaproveitamento do e-mail e esforço pequeno | segue |
    | Não há cadastro do gestor, ou exige mecanismo ou permissão nova | volta para refinamento |
    | DPO pede ajuste | ajusta o conteúdo antes de construir |
    | DPO veta nomes no e-mail | volta para refinamento |
  - **Nada entra na engenharia antes de TI e DPO.**
  - **Em paralelo:** conferir os 4 casos; gestores em cópia; outras analistas.
  - **Medir por 3 meses:** barrados por ASO vencido (base 4, frágil) e horas na lista.
  - **Nota de escopo (2026-12-12):** a analista pediu reenvio por contratante. Para não criar mecanismo novo, ficou **fora**: o reenvio é manual (E10).

## Revisão do dev (2026-12-14)
- **29 perguntas:** funcionário 5 (todas respondidas; 1 contagem MENOR pendente), TI 14, DPO 5, gerente 5. Detalhe em `tecnico.md`.
- **Novidades:**
  - R20: avisos internos vão para a analista e para o e-mail geral da equipe.
  - E11: afastado que voltou sem a marcação retirada. A analista prefere a opção (b); a decisão é do gerente (G5) e o aval do DPO (D5).
- **Correções de exemplo:** CA-E1 e CA-R4.

## Portão 2 (validador de PDM)
- **Checklist preliminar, refeito em 2026-12-14: NÃO enviado ao gerente. Há lacunas bloqueantes de outras equipes.**
  - **Problema**
    - Evidência (3 h/semana, 4 barrados/mês, caso real): **ok**.
    - Lados identificados: **ok**.
  - **Regras**
    - Dado/Quando/Então testáveis: **ok**. CA-E9 depende de T6/G2. CA-E11 tem as duas versões, conforme G5.
    - 6 categorias percorridas: **ok**.
      - Pessoa: reforçada com E11.
      - Volume: crescimento para outras analistas ligado a G1.
    - Contradições: **ok**. R20 (sem nomes) prevê a exceção de E11 (b).
  - **Protótipo:** só dado fictício, validado pela analista: **ok**. A parte E11 (b) está descrita, mas não foi mostrada à analista. Se G5 = (b), mostrar a ela; isso não bloqueia.
  - **Técnico**
    - Origens: **parcial**. Gestor, portaria e feriados: [PRECISA ESCLARECER] / [SISTEMA NÃO MAPEADO].
    - Permissões por lado: **ok**.
    - LGPD mínimo: **ok**, aval do DPO pendente.
    - Fora do escopo: **ok**.
  - **Lacunas**
    - Revisão do dev feita: **ok**. Nenhuma pergunta bloqueante da analista em aberto.
    - Perguntas das outras equipes prontas, com dono: **ok**.
    - **Abertas e BLOQUEANTES:**
      - TI: T1, T2, T3, T4, T6.
      - DPO: D1.
      - Gerente: G1.
- **Próximo passo:**
  - Levar ao gerente as perguntas G1 a G5 e pedir que encaminhe as de TI e DPO assim que a coordenação passar os contatos.
  - Com as respostas, rodar o checklist de novo e pedir o ok.
- **Decisão do gerente:** não solicitada ainda.