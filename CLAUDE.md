# CLAUDE.md — lastro-downloads

## Tokens, senhas, chaves e IDs (diretriz global)

Ao criar, trocar ou cadastrar token, senha, chave ou ID, siga a diretriz da seção 10 de
[`docs/CREDENCIAIS.md` do lastro-app](https://github.com/VictorPessoal/lastro-app/blob/main/docs/CREDENCIAIS.md):
- Nunca peça, receba nem mostre o valor do segredo.
- Entregue ao responsável o roteiro pronto em 4 partes (vale para token, senha, chave e ID): criar (link, dono `VictorPessoal`, permissão mínima, validade), Bitwarden (item Login, pasta `Lastro`, campos preenchidos), destino (link e nome do segredo) e inventário (`docs/tokens.json`).
- Um token tem um único nome de segredo, igual em todos os repositórios (ex.: `RELEASES_TOKEN`). Consulte `docs/tokens.json` do lastro-app antes de inventar um nome.
- No lastro-app, gere o roteiro com `node scripts/novo-token.mjs <id>`.
