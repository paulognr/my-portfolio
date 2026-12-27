# Portfólio de Paulo Roberto Francisco Júnior

Portal estático de entrada do portfólio, atualizado para 2026.

O site pode ser publicado em hospedagem estática, como o bucket S3 por trás do CloudFront em [portfolio.paulognr.com](https://portfolio.paulognr.com/).

## Páginas

- `/` — portal de entrada
- `/ficha-de-detetive/` — página do app Ficha de Detetive
- `/ficha-de-detetive/privacidade.html` — política de privacidade
- `/ficha-de-detetive/suporte.html` — suporte
- `/hodl-rush/privacy.html` — privacy policy (English)
- `/hodl-rush/support.html` — support (English)
- `/hodl-rush/privacidade.html` — política de privacidade (pt-BR)
- `/hodl-rush/suporte.html` — suporte (pt-BR)

Essas URLs de privacidade e suporte existem para a publicação dos apps nas lojas.

## Como abrir localmente

Não há etapa de build. Sirva a pasta do repositório:

```bash
python3 -m http.server 8000
```

Depois abra `http://127.0.0.1:8000/`.

## Publicação

Envie os arquivos estáticos (`index.html`, `css/`, `favicon.svg`, `ficha-de-detetive/` e `hodl-rush/`) para a hospedagem. Não é necessário Node, Webpack nem Lambda.
