# my-profile-bio

Página de "link na bio" de Pedro Monteiro: um único `index.html`, sem bibliotecas.

- Dados editáveis no `<script>`: `PROFILE` (WhatsApp, e-mail), `LINKS` e `PROJECTS`.
- Imagens dos projetos em `img/` (WebP, até 960 px, versão `-sm` de 480 px para a faixa e o `srcset`).
- Visual igual ao portfólio: fundo `#080808`, destaque dourado `#f5c451`, fonte Geist em `fonts/` (só os caracteres usados em português, licença OFL).
- Projeto sem `img` usa a prévia desenhada em CSS (campo `hue` define a cor).
- SEO: meta description, Open Graph/Twitter, JSON-LD, favicon e ícone da logo MonteiroDev, `og.png` (1200×630).
- Lighthouse mobile (local): Performance 100 · Acessibilidade 100 · Boas práticas 100 · SEO 100 (`lighthouse-mobile.html`).

## Deploy no GitHub Pages

Settings → Pages → Source: *Deploy from a branch* → `main` / `(root)`.
URL: https://opedro-monteiro.github.io/my-profile-bio/

Se publicar em outro domínio, troque a URL em `canonical`, `og:url`, `og:image` e `twitter:image`.
