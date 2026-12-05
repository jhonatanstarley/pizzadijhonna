# Impasto di Jhonatan

Site de receitas de pizza napoletana com calculadora de massa, guia de pré-fermentos, planejador de horários e seção de forno e erros.

É um site **estático de página única**: todo o HTML, CSS, JavaScript e as imagens estão em `index.html`. A única dependência externa é o Google Fonts.

## Estrutura

```
index.html      página completa (conteúdo, estilos, scripts e imagens embutidas)
vercel.json     configuração de rotas, headers e cache na Vercel
favicon.svg     ícone do site
og-image.jpg    imagem usada no compartilhamento (Open Graph / Twitter)
robots.txt      libera a indexação
```

## Rodar localmente

```bash
npx serve .
```

Abra o endereço exibido no terminal. Também funciona abrindo `index.html` direto no navegador.

## Deploy na Vercel

### Pelo painel (recomendado)

1. Acesse <https://vercel.com/new> e importe o repositório `jhonatanstarley/pizzadijhonna`.
2. Em **Framework Preset**, escolha **Other**.
3. Deixe **Build Command** e **Output Directory** vazios (a Vercel detecta um site estático).
4. Clique em **Deploy**.

### Pela CLI

```bash
npm i -g vercel
vercel        # primeiro deploy (preview)
vercel --prod # deploy de produção
```

O `vercel.json` já cuida de:

- servir `index.html` em qualquer rota (o site usa navegação por `#hash`);
- remover `.html` das URLs e a barra final;
- headers de segurança (`nosniff`, `SAMEORIGIN`, `Referrer-Policy`, `Permissions-Policy`);
- cache longo para imagens e fontes.

## Depois do primeiro deploy

O `index.html` aponta `canonical`, `og:url` e `og:image` para `https://pizzadijhonna.vercel.app/`. Se o projeto ficar em outro domínio (ou você usar um domínio próprio), atualize essas quatro URLs no `<head>`.
