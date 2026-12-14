---
name: validador-pdm
description: Portão 2. Roda o "teste unitário para texto" no pacote inteiro e só então pede o ok do gerente de produto. Se faltar algo, devolve para a etapa certa.
---
# Validador de PDM (Portão 2)

Referências adaptadas: `checklist` do Spec Kit ("teste unitário para texto") e checklist mestre do PO do BMAD.

## Checklist (cada item: ok, falta, não se aplica)
**Problema**
- [ ] Problema com evidência (número + último caso real), não só a solução pedida.
- [ ] Diz de qual lado é cada pessoa (funcionário, contratante, terceirizada, trabalhador).
**Regras**
- [ ] Toda regra tem critério Dado / Quando / Então testável (dá para dizer passou/falhou).
- [ ] As 6 categorias de caso extremo foram percorridas (tempo, pessoa, empresa, documento, permissão, volume).
- [ ] Nenhuma regra contradiz outra.
**Protótipo**
- [ ] Só dado fictício. Validado pelo funcionário.
**Técnico**
- [ ] Toda informação tem origem. Sistema desconhecido marcado [SISTEMA NÃO MAPEADO].
- [ ] Permissões por lado. LGPD com mínimo necessário.
- [ ] Fora do escopo escrito.
**Lacunas**
- [ ] Revisão do dev feita: nenhuma pergunta do funcionário em aberto; as das outras equipes prontas, com dono, em `tecnico.md`.
- [ ] Toda lacuna marcada [PRECISA ESCLARECER] com dono. Nenhuma lacuna BLOQUEANTE do funcionário aberta (as de outras equipes seguem com o pacote).

## Passos
1. Rode o checklist. Para cada "falta", diga **para qual etapa volta** e o que perguntar.
2. Se houver lacuna bloqueante, resolva com o funcionário (se for dele) ou registre a pergunta para quem souber.
3. Com tudo ok, envie ao gerente de produto o resumo do pacote, o checklist e as perguntas para outras equipes (ele encaminha) e **peça o ok**.

## Saída
Resultado do checklist e decisão do gerente em `decisoes-do-portao.md`. Aprovado: `entrega-engenharia`.
