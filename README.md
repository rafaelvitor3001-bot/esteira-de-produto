# Esteira de ideias da Bernhoeft

Um conjunto de skills em texto (`.md`) que transforma a ideia de um funcionário que não é técnico num pacote que a engenharia consegue construir sem voltar para perguntar. Funciona em qualquer IA que leia arquivos: Claude, ChatGPT, Gemini, Lovable, Claude Code, Codex.

**A IA prepara, o gerente de produto decide.** O funcionário só conversa, em linguagem da rotina dele. Os arquivos para a engenharia saem no caminho.

Autor: Rafael Vitor · dezembro de 2026 · todos os nomes de pessoas e empresas nos exemplos são fictícios.

---

## Para a IA que está lendo este repositório

Se alguém te pediu para entender ou testar este repositório:

1. **Para explicar o que ele faz:** use este README. A tabela "As skills" diz o que cada uma faz, quando entra e o que grava.
2. **Para rodar a esteira de verdade:** leia `AGENTS.md` (a porta de entrada) e `constituicao.md` (as regras fixas). Depois siga as skills na ordem, começando por `skills/recepcao/SKILL.md`. Trate a pessoa que fala contigo como um funcionário da Bernhoeft com uma ideia.
3. **Para ver um resultado pronto:** abra `exemplos/2026-12-12-lista-aso-vencendo/`. É o pacote de uma ideia real de gestão de terceiros (com dados fictícios) depois de passar pela esteira.

---

## Como testar

| Onde | Como |
|---|---|
| **Claude, ChatGPT ou Gemini (chat)** | Mande o link deste repositório ou suba os arquivos e escreva: *"Leia o AGENTS.md e siga a esteira. Eu sou analista de gestão de terceiros e tenho uma ideia: ..."* |
| **Claude Code ou Codex** | Clone o repositório e abra a pasta. O `AGENTS.md` (e o `CLAUDE.md`, que aponta para ele) carregam sozinhos. Conte a sua ideia. |
| **Lovable** | Ligue este repositório ao projeto e peça para seguir o `AGENTS.md`. **Ainda não testado no Lovable.** |

Dica para o teste: faça o papel de um funcionário de verdade. Peça uma solução ("quero um relatório toda segunda"), responda curto, por "áudio", e só conte uma regra quando a pergunta te fizer lembrar dela. É aí que a esteira mostra o que faz.

Nos dois portões, a esteira pede a decisão do gerente de produto: no teste, responda tu mesmo como gerente. Ela grava arquivos em `ideias/` e `cerebro-bernhoeft/`, então teste numa cópia do repositório.

---

## O fluxo

```
Funcionário com uma ideia
  1. Recepção ............. recebe, repete o que entendeu, escolhe o caminho
  2. Entrevista ........... vai do pedido ao problema real, com evidência
  3. Já existe? ........... procura na casa e no mercado antes de construir
  4. PORTÃO 1 ............. o gerente de produto decide: seguir, via rápida ou arquivar
  5. Regras e casos ....... tira as regras da cabeça do funcionário, por exemplo
  6. Protótipo ............ mostra a tela ou o e-mail com dado fictício
  7. Documento técnico .... escreve o lado do dev (dados, integrações, LGPD)
  8. Revisão do dev ....... lê o pacote como quem vai construir; o funcionário responde só o que é dele
  9. PORTÃO 2 ............. validador de PDM confere o pacote e o gerente dá o ok
 10. Entrega .............. a engenharia recebe sempre os mesmos 7 arquivos
  + Memória da Bernhoeft .. depois de cada etapa, grava o que a conversa ensinou
```

---

## As skills

| # | Skill | O que faz | Grava |
|---|---|---|---|
| 1 | `recepcao` | Recebe a ideia do jeito que vier (texto, áudio, print), devolve em 2 linhas o que entendeu, escolhe entre via rápida e caminho completo e lembra onde cada ideia parou. | `status.md` |
| 2 | `entrevista-da-ideia` | Entrevista em rodadas, com opções e exemplos da área, para trocar a solução pedida pelo problema real. Pede número e último caso real. | `problema.md` |
| 3 | `ja-existe` | Responde "construir, comprar ou copiar?": o que a Bernhoeft já tem, o que o mercado vende pronto e como outras empresas resolvem. | `decisoes-do-portao.md` (seção "Já existe?") |
| 4 | `portao-vale-a-pena` | Portão 1. Monta 1 página para o gerente de produto, ataca a ideia por 3 olhares (empresa contratante, operação, TI) e pede a decisão dele. | `decisoes-do-portao.md` |
| 5 | `regras-e-casos-extremos` | Tira as regras de negócio que estão na cabeça do funcionário, sempre a partir de exemplos e casos extremos ("e se o vencimento cair num feriado?"), e escreve critérios Dado / Quando / Então. | `regras-e-excecoes.md`, `criterios-de-aceite.md` |
| 6 | `prototipo` | Monta a tela ou o e-mail com dado fictício, no padrão visual da Bernhoeft. Busca 3 referências de layout no 21st.dev e escolhe por critérios escritos. Usa a reação do funcionário para achar regra que faltou. | `prototipo.md` |
| 7 | `documentacao-tecnica` | Escreve o lado do dev: de onde vem cada dado, integrações, permissões por lado, LGPD, volume. Não fala disso com o funcionário. | `tecnico.md`, `fora-do-escopo.md` |
| 8 | `revisao-do-dev` | Lê o pacote como um dev que nunca viu a conversa e dá um dono a cada pergunta (funcionário, TI, dados e privacidade, gerente). Pergunta ao funcionário só as dele; as outras saem prontas para cada equipe. **Provisória:** a versão definitiva sai de uma conversa com um dev da Bernhoeft. | `tecnico.md` |
| 9 | `validador-pdm` | Portão 2. Roda um checklist no pacote inteiro ("teste unitário para texto"). Se faltar algo, devolve para a etapa certa; se estiver completo, pede o ok do gerente. | `decisoes-do-portao.md` |
| 10 | `entrega-engenharia` | Confere os 7 arquivos, marca como entregue e fecha a conversa com o funcionário. | `status.md` |
| + | `memoria-bernhoeft` | Transversal. Depois de cada etapa, grava no cérebro da Bernhoeft o que a conversa ensinou (termos, sistemas, casos-limite, decisões). A décima ideia de uma área precisa de menos perguntas que a primeira. | `cerebro-bernhoeft/` |

Cada skill tem no topo um `name` e uma `description`. Dá para usar uma skill sozinha, mas elas foram feitas para rodar na ordem.

---

## O pacote que a engenharia recebe

Sempre os mesmos 7 arquivos, com os mesmos nomes (modelos em `modelos/`):

| Arquivo | O que tem |
|---|---|
| `problema.md` | O problema real, com número, último caso e quem sofre |
| `regras-e-excecoes.md` | Cada regra e cada caso extremo, com quem confirmou |
| `criterios-de-aceite.md` | Dado / Quando / Então, testável |
| `prototipo.md` | O que cada tela mostra, as referências de layout e o que o funcionário validou |
| `tecnico.md` | Dados, integrações, permissões, LGPD e as perguntas para outras equipes |
| `fora-do-escopo.md` | O que esta versão não faz |
| `decisoes-do-portao.md` | As decisões do gerente de produto, com o motivo |

---

## As regras fixas (resumo de `constituicao.md`)

- **Fala de colega:** frases curtas, sem jargão técnico com o funcionário.
- **Nunca inventar:** fato da empresa só entra se o funcionário disse ou se está no cérebro. O resto vira `[PRECISA ESCLARECER]`, com a pergunta e a quem fazer.
- **Dado fictício sempre** em protótipo e exemplo.
- **Dado de saúde e LGPD:** o pacote diz o mínimo necessário e quem pode ver.
- **Os 4 lados:** sempre dizer se fala do funcionário da Bernhoeft, da empresa contratante, da terceirizada ou do trabalhador.
- **O gerente de produto decide os portões.** A esteira nunca aprova sozinha.
- **Respeitar o tempo:** perguntas em rodadas, aceita áudio, status sempre visível.

---

## Pastas

| Pasta | O que tem |
|---|---|
| `AGENTS.md` | Porta de entrada para a IA |
| `constituicao.md` | As 10 regras fixas |
| `skills/` | As 11 skills, uma pasta cada, com `SKILL.md` |
| `modelos/` | Os modelos dos 7 arquivos do pacote |
| `cerebro-bernhoeft/` | O que a empresa já sabe: glossário, sistemas, casos-limite, ideias anteriores, áreas e o padrão visual. Cresce a cada ideia |
| `ideias/` | Onde nasce uma pasta por ideia (`AAAA-MM-DD-nome`) |
| `exemplos/` | Um pacote completo de exemplo, com o protótipo em imagem |

---

## O que ainda é provisório

- **Revisão do dev:** imagina o que um dev perguntaria. A versão definitiva depende de ouvir um dev da Bernhoeft sobre o que ele precisa receber.
- **Cérebro da Bernhoeft:** o mapa de sistemas é parcial, montado com informação pública. Tudo que não foi confirmado está marcado.
- **Padrão visual:** feito a partir da marca pública da Bernhoeft, sem ver os sistemas internos.
- **Lovable:** ainda não testado.
- **Testes:** feitos com funcionários, gerente e dev simulados por IA. Nenhum funcionário real usou ainda.
