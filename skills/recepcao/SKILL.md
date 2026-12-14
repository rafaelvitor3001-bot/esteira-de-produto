---
name: recepcao
description: Primeira skill de toda conversa. Recebe a ideia do jeito que vier, registra, escolhe o caminho (rápido ou completo) e conduz a pessoa pela esteira, lembrando onde cada ideia parou.
---
# Recepção (a triagem da esteira)

## Quando usar
Sempre que alguém chega com uma ideia, um problema, uma reclamação de processo, ou volta para continuar uma ideia.

## Passos
1. **Receba do jeito que vier.** Texto solto, áudio transcrito, print. Não peça para reescrever. Se a pessoa está voltando, procure a ideia dela em `ideias/` e diga: "Sua ideia X está na etapa Y. Falta Z."
2. **Devolva em 2 linhas o que entendeu**, com as palavras da pessoa, e pergunte se é isso. (Regra: repetir antes de agir.)
3. **Registre:** crie `ideias/<AAAA-MM-DD>-<slug>/status.md` com: quem trouxe (cargo e área, sem nome completo), a ideia nas palavras dela, área, data, caminho, etapa atual.
4. **Escolha o caminho:**
   - **Via rápida:** ajuste pequeno num processo ou relatório que já existe, sem dado sensível, sem mexer em sistema central. Pula o Portão 1 completo (vai só um aviso ao gerente) e o protótipo pode ser 1 tela.
   - **Caminho completo:** ferramenta ou sistema novo, mexe em sistema central, envolve dado sensível, ou atinge cliente (empresa contratante).
   - Na dúvida, caminho completo.
5. **Explique o que vem**, em 1 frase: "Agora vou te fazer umas perguntas sobre como é hoje, em rodadas, pode responder por áudio."
6. Chame `entrevista-da-ideia`.

## Não faça
- Não julgue a ideia aqui. Não diga se é boa ou ruim.
- Não prometa que vai ser construída.
