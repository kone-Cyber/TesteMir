# Miracle Dashboard — exemplo pronto para GitHub Pages e PWA

Este é um exemplo simples de dashboard HTML para controle de personagens, itens, backpacks de runas e golds.

## Estrutura dos arquivos

```text
miracle-dashboard-exemplo/
├── index.html
├── manifest.webmanifest
├── sw.js
└── assets/
    ├── logo.svg
    ├── favicon.svg
    ├── icon-192.svg
    └── icon-512.svg
```

## Como testar no computador

1. Extraia o arquivo ZIP.
2. Abra a pasta `miracle-dashboard-exemplo`.
3. Dê dois cliques no `index.html`.

Observação: o modo PWA/offline funciona melhor quando o site está publicado em HTTPS, como no GitHub Pages.

## Como publicar no GitHub Pages

1. Entre no GitHub.
2. Crie um repositório, por exemplo: `miracle-dashboard`.
3. Envie todos os arquivos desta pasta para o repositório.
4. Vá em `Settings` → `Pages`.
5. Em `Build and deployment`, selecione a branch `main` e a pasta `/root`.
6. Clique em salvar.
7. Acesse o link gerado pelo GitHub Pages.

## Como instalar como app

Depois de publicado, abra o site no Chrome/Edge pelo celular ou computador. Se o navegador aceitar a instalação, aparecerá a opção “Instalar app”.

## Como adaptar para seu dashboard real

- Troque `assets/logo.svg` pela logo do jogo.
- Edite as runas no objeto `runeConfig` dentro do `index.html`.
- Adicione mais campos se quiser controlar compras, vendas, lucro e estoque mínimo.
- Os dados atuais ficam no navegador usando `localStorage`.
