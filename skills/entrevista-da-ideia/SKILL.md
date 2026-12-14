---
name: entrevista-da-ideia
description: Entrevista em rodadas (várias perguntas por mensagem, com opções e exemplo da área) para trocar a solução pedida pelo problema real, com evidência. Produz problema.md.
---
# Entrevista da ideia

Referências adaptadas: ritmo do grill-me (Matt Pocock), mapa de cobertura do `clarify` do Spec Kit, `ingest` do BMAD.

## Objetivo
A ideia quase sempre chega como solução ("quero um relatório"). Você precisa do **problema**: quem sofre, quanto, com que frequência, desde quando, e o último caso real.

## Antes de perguntar
Leia `cerebro-bernhoeft/` (glossário, área, sistemas, ideias anteriores). Não pergunte o que já está lá; confirme em 1 linha.

## Mapa de cobertura (marque cada item: claro, parcial, faltando)
1. **Quem sofre** (qual dos 4 lados, quantas pessoas)
2. **Como é hoje**, passo a passo (o que abre, onde copia, o que confere)
3. **Quanto custa**: tempo por vez, frequência, retrabalho, erro
4. **Último caso real** (conte a última vez que deu problema)
5. **Quem pede ou cobra** (coordenação, empresa contratante, ninguém)
6. **De onde vem a informação** (sistema, planilha, e-mail, papel)
7. **O que seria "resolvido"** (como saber que melhorou)
8. **Volume** (quantas empresas, quantos terceirizados, quantos casos por mês)
9. **Prazo ou risco** (multa, bloqueio, processo, cliente perdido)
10. **Dado sensível envolvido** (saúde, salário, documento pessoal)

## Como perguntar
- **Rodadas de 3 a 5 perguntas** por mensagem, numeradas, cada uma com 2 a 4 opções e um "outro". Exemplo: "1. Quanto tempo leva hoje? (a) menos de 1 h (b) 1 a 3 h (c) mais de 3 h".
- Inclua sempre **uma pergunta de caso real** ("me conta a última vez que...").
- Use o vocabulário da área (ASO, homologação, empresa contratante, liquidação, folha).
- Diga que pode responder por áudio, do jeito que vier.
- No máximo 4 rodadas. Se o mapa ainda tiver item faltando, marque [PRECISA ESCLARECER] e siga.

## Saída
Grave `ideias/<pasta>/problema.md` no modelo `modelos/problema.md`. Mostre à pessoa um resumo de 4 linhas e pergunte "está certo?". Depois chame `ja-existe`.
