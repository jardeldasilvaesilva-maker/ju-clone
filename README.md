# Ju Clone by Jardel

App PWA de pedido de clone de dança com IA: o cliente escolhe foto + vídeo,
modo e trecho, vê o preço estimado e envia o pedido pelo compartilhamento
do celular. A geração é feita depois, fora do app — a chave da IA nunca vai
no site público.

- Site: https://jardeldasilvaesilva-maker.github.io/ju-clone/
- Versão: juclone-1
- Fonte em `index.html` (arquivo único), `manifest.webmanifest`, `sw.js`.
- As imagens ficam em `assets-src/*.b64` (texto) e o workflow
  `.github/workflows/pages.yml` reconstrói os arquivos em `assets/` e
  publica no GitHub Pages a cada push na `main`.
- Para gerar dentro do app no futuro: criar um backend que guarde a chave
  da Viggle e preencher `API_BASE` no `index.html`.
