# Tailwind Admin / HTML

[Read in English](./README.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE) ![Free](https://img.shields.io/badge/price-free-brightgreen)

Template de admin estático feito com HTML5 puro, JavaScript vanilla (ES2020) e Tailwind CSS v4. Não há framework JavaScript nem build em runtime: as 25 páginas na raiz do projeto linkam uma folha de estilos pré-compilada (`assets/css/tailwind.css`) e alguns scripts pequenos que injetam o layout, guardam o estado da UI no localStorage e traduzem a interface. Cada página é um arquivo `.html` independente, então o markup pode ser colado em qualquer backend (PHP, Rails, Django, .NET, Node).

Preview ao vivo: https://template.dev.br/preview/tailwind-admin-html/

## Páginas incluídas

As 25 páginas ficam na raiz do projeto.

Páginas públicas:

- `index.html`: landing page de marketing ("Boltify") com seções de hero, recursos, preços, FAQ e contato
- `login.html`: formulário de login apoiado no auth mock de `assets/js/auth.js`
- `register.html`: formulário de criação de conta
- `forgot-password.html`: solicitação de redefinição de senha
- `reset-password.html`: formulário para definir nova senha
- `maintenance.html`: página de aviso de manutenção
- `coming-soon.html`: página de pré-lançamento
- `not-found.html`: página de erro 404

Páginas do admin (o script de layout redireciona para o login quando não há sessão):

- `dashboard.html`: cards de KPI, visão de receita e atividade recente
- `charts.html`: analytics com gráficos SVG inline, incluindo receita mensal e funil de conversão
- `tables.html`: tabelas de dados com filtros e seleção de linhas
- `forms.html`: inputs, selects, upload de arquivo, sliders e estados de validação
- `components.html`: botões, badges, modais, dropdowns e indicadores de progresso
- `ui-advanced.html`: breadcrumbs, abas, acordeões, tooltips, etapas, avaliação, entrada de tags, avatares e skeletons
- `typography.html`: escala tipográfica, pesos, cores e alinhamento
- `integrations.html`: exemplos de ApexCharts, Quill 2 e flatpickr carregados do CDN jsDelivr
- `pricing.html`: planos com alternância mensal/anual e tabela comparativa
- `inbox.html`: layout de e-mail com lista de pastas, lista de mensagens e painel de leitura
- `file-manager.html`: árvore de pastas e listagem de arquivos
- `gallery.html`: grade de galeria de imagens
- `invoice.html`: fatura pronta para impressão
- `billing.html`: plano atual, forma de pagamento e histórico de cobrança
- `documentation.html`: documentação do template com sumário ancorado
- `profile.html`: página de perfil do usuário
- `settings.html`: paletas de tema, color picker, largura do menu e tamanho de fonte

## Stack

- HTML5 e JavaScript vanilla, sem framework em runtime
- Tailwind CSS 4, compilado antecipadamente com o `@tailwindcss/cli`
- Vite 6.0 como dev server opcional (plugin `@tailwindcss/vite`)
- ApexCharts, Quill 2 e flatpickr via CDN, usados apenas em `integrations.html`
- Fonte Outfit do Google Fonts
- Service worker e web manifest (PWA instalável)

Dependências de desenvolvimento no `package.json`: `tailwindcss` ^4.0.0, `@tailwindcss/cli` ^4.0.0, `@tailwindcss/vite` ^4.0.0, `vite` ^6.0.7, `jsdom` ^29.1.1.

## Requisitos

Um navegador moderno basta para usar as páginas. Node.js 18 ou mais recente só é necessário para o ferramental opcional (dev server e recompilação do CSS).

## Como rodar

Sirva a pasta com qualquer servidor HTTP estático:

```bash
npx serve .
# ou: python -m http.server
```

Abrir os arquivos `.html` direto do disco funciona na maior parte, mas o seletor de idioma carrega os dicionários JSON com `fetch()` e o service worker exige HTTP, então um servidor local é a opção confiável.

Para desenvolvimento com hot reload:

```bash
npm install
npm run dev   # http://localhost:5180/login.html
```

Credenciais demo (mock, apenas no cliente):

```
admin@template.com / admin123
user@template.com  / user123
```

## Build do CSS

A folha de estilos compilada já vem no repositório, então este passo só é necessário depois de alterar estilos ou markup:

```bash
npm run build   # assets/css/app.css -> assets/css/tailwind.css (minificado)
npm run watch   # o mesmo, recompilando ao salvar
```

`assets/css/app.css` é o ponto de entrada CSS-first do Tailwind v4: importa o Tailwind, declara os globs de `@source` para os `.html` da raiz e para `assets/js`, define a variante `dark` e concentra os design tokens sob `@theme`.

## Estrutura do projeto

```
.
├── *.html                    25 páginas
├── assets/
│   ├── css/app.css           entrada do Tailwind: tokens @theme, globs @source
│   ├── css/tailwind.css      CSS compilado (versionado)
│   ├── i18n/                 pt-BR.json, en.json, es.json
│   └── js/
│       ├── state.js          estado global da UI persistido no localStorage
│       ├── auth.js           autenticação mock
│       ├── menu.js           definição do menu lateral
│       ├── layout.js         injeta sidebar, header e footer
│       ├── icons.js          conjunto de ícones SVG inline
│       ├── i18n.js           traduz elementos [data-i18n]
│       └── pwa.js            registro do service worker
├── manifest.webmanifest, sw.js, favicon.svg, pwa-192.png, pwa-512.png
├── vite.config.js            dev server do Vite (porta 5180) + build multipágina
└── package.json
```

## Tema e customização

Os design tokens ficam em `assets/css/app.css` sob `@theme`: a pilha de fontes Outfit, os tamanhos de título e as escalas de cor brand, gray, success e error. Altere ali e recompile com `npm run watch`.

O tema em runtime é ajustado em `settings.html`, sem rebuild:

- 6 paletas pré-definidas (Indigo, Esmeralda, Violeta, Tangerina, Rosa, Ciano)
- color pickers que escrevem CSS custom properties (`--color-brand-*` e os tokens de layout `--tx-*`) direto no `<html>`
- modo escuro, alternado pela classe `.dark`
- largura do menu lateral, arrastável de 200 a 360 pixels (padrão 290)
- 4 tamanhos base de fonte, de 13 a 16 pixels

Tudo é persistido por `assets/js/state.js` no localStorage sob a chave `ui-state`.

## Internacionalização

O texto da interface vem em português e pode alternar para inglês ou espanhol. `assets/js/i18n.js` carrega um dicionário de `assets/i18n/` e traduz todo elemento com atributo `data-i18n`. O idioma escolhido persiste no localStorage e o seletor fica no header.

## Templates relacionados

Esta é a edição HTML estática da família Tailwind Admin, que também existe para Vue 3, React 19 e Angular 19 com as mesmas telas e o mesmo design. A edição React também é gratuita: https://github.com/danilo62x/tailwind-admin-react. O catálogo completo, com templates grátis e pagos, está em https://template.dev.br.

## Apoie o projeto

Este template é gratuito sob a licença MIT. Se ele economizou seu tempo, você pode apoiar o desenvolvimento com uma doação de qualquer valor em https://template.dev.br/doar?template=tailwind-admin-html.

## Licença

MIT, veja [LICENSE](./LICENSE). Copyright (c) 2026 Danilo Quinelato.
