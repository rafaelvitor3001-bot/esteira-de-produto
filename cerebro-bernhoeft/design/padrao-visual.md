# Padrão visual da esteira (todo protótipo usa)

> Definido em 14/12/2026 a partir da marca da Bernhoeft (monograma "b" em traço fino branco sobre azul-marinho). Um exemplo aplicado é o e-mail de ASO do documento 2. **Em cada protótipo, só o layout muda.** Cor, fonte e componentes ficam fixos.

## Cores
| Uso | Cor |
|---|---|
| Marca, cabeçalho, títulos, linha sob o cabeçalho da tabela | `#111d35` (azul-marinho da marca) |
| Texto | `#1b2230` |
| Texto secundário, rótulos | `#5b6478` |
| Bordas e divisórias | `#d5dae3` (campos), `#e6e9ee` (linhas da tabela) |
| Urgente (vencido, erro) | `#b42318`, sempre em pílula cheia com texto branco |
| Fundo | branco; fora do conteúdo (e-mail, painel), `#e9ecf1` |
Nenhuma outra cor. Sem degradê, sem sombra forte, sem cartão colorido, sem emoji.

## Fonte
Barlow (Google Fonts), 400 texto, 500 a 700 títulos e nomes. Reserva: a fonte do sistema.

## Componentes
- **Cabeçalho:** faixa marinho de 48 px, monograma e "Bernhoeft · <área>" em branco; navegação à direita, a página atual sublinhada.
- **Título da tela:** rótulo pequeno em maiúsculas ("PROTÓTIPO · DADOS FICTÍCIOS"), título 30 px em negrito marinho, uma linha de contexto (cliente, período, regra que vale).
- **Resumo em números:** uma linha entre fio marinho de 2 px e fio cinza, números em negrito ("2 vencidos · 1 vence hoje · 3 no prazo").
- **Tabela:** cabeçalho em maiúsculas pequenas, fio marinho embaixo, linhas com divisória cinza, nome em negrito, datas com números alinhados, observação em linha menor abaixo (ex.: "prazo sex 02/04/2027").
- **Situação (pílula de cantos de 3 px), legível sem cor:** urgente = cheia vermelha; ação hoje = cheia marinho; no prazo = contorno marinho; agendado = contorno tracejado; em dia = só texto cinza.
- **Campos de filtro:** só uma linha embaixo, sem caixa.
- **E-mail:** o mesmo cabeçalho marinho, título, frase de orientação com fio à esquerda, blocos com contador e tabela, rodapé com contato. Feito com tabela, para abrir no Outlook.
