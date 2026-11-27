# Consultório Dr. Wilfredo Finck Jr.

Site institucional de psiquiatria com apresentação do médico, tratamentos, artigos e informações de contato.

A página utiliza [styles.css](styles.css) e [script.js](script.js). Em uma mudança de domínio, revise as URLs de [sitemap.xml](sitemap.xml) e [robots.txt](robots.txt).

## Executar localmente

Na raiz do projeto, inicie um servidor estático com Python 3:

```sh
python -m http.server 8000
```

Abra http://localhost:8000 no navegador.

## Publicação na Vercel

Importe o repositório, use a raiz como diretório do projeto e selecione o preset **Other**. Deixe o comando de build vazio e use `.` como diretório de saída. O arquivo de entrada é [index.html](index.html).
