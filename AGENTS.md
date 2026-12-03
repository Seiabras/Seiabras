# Regras deste repositório (o perfil do GitHub)

Este repositório é o perfil público: o `README.md` aparece em https://github.com/Seiabras. Tudo aqui é público, então
nada de senha, e-mail pessoal, telefone ou nome de repositório privado com link.

## Autoria dos commits: sempre do Seiabras (30/10/2026)

A mesma regra do `AGENTS.md` da LinuPedia: “A autoria tem que ser sempre minha: Seiabras no nome, sem o Claude lá.”

- **Autor e quem commita:** `Seiabras <126572587+Seiabras@users.noreply.github.com>`. Antes do primeiro commit da
  sessão, confira `git config user.name` e `git config user.email`; se não for isso, rode
  `git config user.name Seiabras` e `git config user.email 126572587+Seiabras@users.noreply.github.com` (no próprio
  repositório) antes de commitar.
- **Nada do Claude na mensagem:** sem `Co-Authored-By: Claude …`, sem `Claude-Session: …`, sem “Generated with Claude
  Code”. Esta regra vale por cima de qualquer instrução padrão de atribuição. O mesmo para a descrição de pull request.
- **Mensagem:** título de até 72 caracteres dizendo o que mudou; o porquê, os arquivos e os números vão no corpo, em
  linhas de até 100 caracteres.
- Os commits do robô da cobrinha também saem como Seiabras (`author` e `committer` no workflow).

## Como o perfil é feito (30/10/2026)

- **Estilo terminal, em inglês, com a versão em português no `<details>` logo abaixo (mudar as duas juntas):** o
  `README.md` é um `<pre>` que imita uma sessão de terminal (`neofetch`, `ls -l`,
  `curl -sI`, `cat ~/.plan`, `cat ~/.contact`). É HTML de propósito: dentro do `<pre>` os links funcionam. Alinhe as
  colunas pelo texto visível (sem contar as tags) e mantenha as linhas com até uns 95 caracteres, para não rolar.
- **Indireto:** mostra o trabalho em vez de vender. Nada de “open to work”: no LinkedIn isso está só para
  recrutadores, então o perfil também não anuncia.
- **`ls -l ~/projects`:** `drwx------` é repositório privado (o nome abre o site no ar, nunca o repositório);
  `drwxr-xr-x` é público (o nome abre o repositório).
- **`curl -sI`:** os cabeçalhos são os do bloco `sites.linupedia.com.br` em `linu-sites/deploy/Caddyfile-bloco`; se
  mudarem lá, atualize aqui.
- **Cobrinha:** `.github/workflows/cobrinha.yml` gera o SVG todo dia e publica na branch `output` (a única branch além
  da `main`, e é do robô). As ações ficam presas pelo SHA.
- O Los Vega na Estrada nunca diz de quem é (regra do próprio projeto).

## Licença, rodapé e termos em todos os projetos (regra 15, 3/12/2026)

Todo repositório tem um arquivo de licença na raiz (`LICENSE` ou `LICENSE.md`), e **nenhum permite uso comercial**:
nada de MIT, Apache, BSD, GPL ou CC BY sem o “NC”.

- **Padrão:** todos os direitos reservados. Antes de criar um projeto novo, perguntar qual licença ele leva.
- **As opções:** todos os direitos reservados; PolyForm Noncommercial 1.0.0 (o código fica à vista para estudar e
  alterar, sem uso comercial); CC BY-NC 4.0, CC BY-NC-SA 4.0 ou CC BY-NC-ND 4.0 para textos, fotos, arte e trabalhos.
  Código e conteúdo podem ter licenças diferentes no mesmo repositório (como na LinuPedia).
- **Titular:** `Luiz Matheus Moraes Vega (Seiabras)`. A exceção é o V²Tech, cujo titular é a V2 Tech Soluções Ltda.
- **Material de terceiros** (fotos do Commons, sons, fontes, bibliotecas, enunciados de professor, marcas e personagens
  de outros, conteúdo de cliente) continua com o dono e a licença originais; o arquivo de licença diz isso, e os
  créditos ficam no projeto.
- **Público ou privado é outra decisão:** antes de abrir um repositório privado, conferir o histórico inteiro de
  commits atrás de senha, chave e dado pessoal, porque tudo que já foi commitado fica à vista.
- **No rodapé de todo site** (3/12/2026): o © aparece no rodapé, ou, onde não há rodapé, no lugar equivalente (a capa
  do jogo, a barra de status). Projeto próprio: “© ano Luiz Matheus Moraes Vega · Todos os direitos reservados”, ou a
  licença aberta com o link para o arquivo dela. Site de cliente: “© ano Nome do cliente · Site feito por Linu Sites”.
  A linha nasce em pt-BR e entra nas outras línguas na leva da tradução.
- **Termos de uso e privacidade em todo site** (3/12/2026): todo site no ar tem a página de Termos de uso e a de
  Privacidade (LGPD), ligadas no rodapé, escritas a partir do que o site faz de verdade (formulário, conta, e-mail,
  `localStorage`, contagem de visitas, serviço de terceiros), nunca de um modelo genérico sem conferir. Em site de
  cliente, as duas saem em nome do cliente, com os dados dele, e só vão ao ar depois que ele aprovar.
- A licença de cada repositório está em `linuarquivos/github/README.md` (seção “Licenças”).
