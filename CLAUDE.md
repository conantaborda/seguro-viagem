# CLAUDE.md

**Seguro Viagem**: app Streamlit com página inicial e duas ações: a planilha de passageiros vira o CSV do modelo de
emissão (`emissao_planilha_modelo`) e o separador/renomeador de vouchers GTA. Detalhe no `README.md`.

## Tecnologia e regras desta casa
- Python + Streamlit (`paginas/`), pandas, openpyxl, pypdf; regras em `mapper.py`, `validators.py`, `cep.py`, `vouchers.py`
  (cada um com o seu `test_*.py`: regra nova = teste novo).
- O CSV leva só as linhas válidas (nome, CPF e nascimento conferidos); o resto vai para as pendências do cliente.
- Texto sem acentos; separador `;`, CRLF. Dados dos passageiros não são gravados nem vão a log.

## Testes e publicação
- Este repositório ainda não tem CI: a mudança vai por PR e só é mesclada depois de conferida; teste novo, quando houver,
  roda no CI quando ele existir (nunca a suíte no contêiner da sessão).

## Regras de todos os repositórios (Conan, 20/12/2026: "o dono só conta o que está acontecendo, e o Claude faz o resto")
- **Idioma**: tudo em português (código, comentários, logs, telas, commits e PRs).
- **Este arquivo primeiro**: toda tarefa lê este CLAUDE.md antes de começar. Guias técnicos (ex. `docs/GUIA.md`) detalham,
  mas este vale por cima. Regra mudou na conversa = atualizar este arquivo no mesmo passo, por PR. Curto: até ~80 linhas.
- **Testes**: só no CI (GitHub Actions; runner próprio onde houver). Nunca rodar a suíte no contêiner da sessão.
  Regra nova = teste novo.
- **Publicação**: branch, PR, CI verde, mesclar sem pedir OK, atualizar o servidor e só avisar o resultado.
  Teste falhou ou risco a dados = parar e avisar.
- **Proibido**: force push ou reescrever a história da main; apagar dados de usuários ou de integração (nada se apaga:
  desativar, marcar, tabelas só inclusão); ler o banco de outro módulo (só a porta interna dele); segredo fora do `.env`
  (senha, chave, token ou código nunca no git, no log nem no chat).
- **Wintour**: só leitura, e só das 01h às 05h. **Zoho**: só leitura e vai ser desligado; regra nova só no portal.
- **RH (rh-web) e Portal do Prestador** ficam só no Micro; nada do pve lê o RH.
- **E-mail para fora** só por clique (prévia/rascunho), no layout padrão, fecho "Sempre à sua disposição, atenciosamente,".
- **Nomes de pessoas** na tela: só primeiro + último nome, primeira letra maiúscula (Conan, 17/12/2026: "sem exceção").
- **Telas** calmas e enxutas; botão com carregamento e sem clique duplo; nada de OCR ao abrir tela.
- **Modelos**: Opus 5.6 padrão; Sonnet 5.6 só em tarefa simples e isolada com teste; Fable 5.2 depois de duas falhas
  do Opus no mesmo problema.
