# Show da Alegria

Aplicação web estática e responsiva para quiz, votações e histórias da equipe. Não precisa de compilação: HTML, CSS e JavaScript estão em `public/index.html`.

## Publicação gratuita no GitHub Pages

O workflow `.github/workflows/pages.yml` publica automaticamente o conteúdo de `public/` no GitHub Pages sempre que há atualização na branch `main`. O endereço do site é:

https://silvacarmila0-gif.github.io/App-de-quiz/

Para ativar a primeira publicação, habilite GitHub Pages em **Settings → Pages → Build and deployment → Source: GitHub Actions**. Acompanhe a publicação na aba **Actions**.

## Executar localmente

Abra `public/index.html` no navegador ou rode:

```sh
python3 -m http.server 8000 --directory public
```

## Dados

Perguntas, participantes e votos ficam no navegador/dispositivo atual; não há sincronização entre celulares. O quiz começa com perguntas de exemplo. É possível editar perguntas e exportar/importar um backup JSON.
