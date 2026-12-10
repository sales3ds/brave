# Brave Mods — Portal institucional

Site estático em HTML, CSS e JavaScript, pronto para publicação no GitHub Pages.

## Publicar no GitHub Pages

1. Crie um repositório no GitHub, por exemplo `brave-mods-portal`.
2. Na página do repositório, escolha **Add file → Upload files**.
3. Extraia este ZIP no computador e envie **o conteúdo da pasta** (index.html, assets, paginas e README.md), não apenas o ZIP.
4. Clique em **Commit changes**.
5. Abra **Settings → Pages**.
6. Em **Build and deployment**, selecione **Deploy from a branch**.
7. Escolha a branch `main` e a pasta `/ (root)`, depois clique em **Save**.
8. Aguarde a publicação. O endereço ficará parecido com `https://SEU-USUARIO.github.io/brave-mods-portal/`.

## Personalização rápida

Abra `assets/js/config.js` e altere:
- `nome`: nome exibido no portal.
- `versao`: versão da documentação.
- `corPrincipal`, `corEscura`, `corClara`: cores HEX da marca.
- `discord`: convite oficial do Discord.
- `email`: e-mail de contato.
- `ultimaAtualizacao`: data exibida nos documentos.

Cores iniciais:
- Laranja principal: `#FF4B0B`
- Laranja escuro: `#E63D0A`
- Laranja claro: `#FF8A52`
- Preto: `#111111`
- Cinza: `#929292`
- Branco: `#FFFFFF`

## Como adicionar ou remover páginas

1. Duplique um arquivo dentro de `paginas/` e altere o conteúdo, ou crie um novo arquivo `.html`.
2. Use os caminhos relativos para CSS e JavaScript: `../assets/css/style.css`, `../assets/js/config.js` e `../assets/js/main.js`.
3. Inclua o link da nova página no menu dos arquivos HTML e nos cards de `index.html`, se desejar.
4. Para remover uma página, remova seu arquivo e também os links que apontam para ele.

## Importante antes de publicar

- Substitua o convite do Discord e o e-mail de exemplo em `assets/js/config.js`.
- Revise os textos e complete as condições comerciais reais da empresa.
- Os documentos são modelos informativos e não substituem revisão jurídica.
- A página de aceite é demonstrativa e não salva nem transmite dados. Para registrar aceites, será necessário integrar um serviço de formulário/backend e informar adequadamente o tratamento de dados.
- Não publique dados pessoais, senhas, tokens ou informações privadas no repositório.
