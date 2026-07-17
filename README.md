# 📊 Layman Architecture Dashboard

> Painel interativo que traduz documentos técnicos de SDLC (arquitetura, design, discovery) em linguagem acessível para não-técnicos.

---

## 📌 Objetivo

Dashboard single-page, 100% front-end (sem build/dependências), que organiza os
documentos de um playbook de engenharia (Discovery, UX Strategy, Software Design,
Implementation Flow) em um workspace navegável de 3 colunas, com dois modos de
leitura:

- **Executive**: esconde blocos técnicos/código, mostra só a "tradução para leigos".
- **Engineering**: expande todos os documentos com o conteúdo técnico completo.

## ✨ Funcionalidades

- Navegação por 3 colunas (arquivos → canvas de diagrama SDLC em SVG → contexto/tradução), com *drawers* deslizantes em telas móveis (`< 1024px`).
- Filtro por autor/responsável (Requirements, UX Strategy, Software Design, Developer), que destaca e esmaece (`dimmed`) documentos e nós do diagrama não relacionados ao autor selecionado.
- Fluxograma SDLC interativo em SVG (Discovery → UX Strategy → Tech Specs → Development), navegável por teclado.
- Lista de arquivos construída dinamicamente a partir dos blocos `<details>` da página (metadados de autor, status — `APPROVED`/`UNDER_REVIEW`/`DRAFT` — e data de atualização).
- Badge de commit Git com cópia para clipboard.
- Persistência de preferências do usuário (`localStorage`: modo de visualização e autor selecionado).

## 🛠️ Stack

HTML5 semântico, CSS3 (custom properties, grid/flex, media queries) e JavaScript
ES6+ vanilla — sem frameworks, sem etapa de build. Um único arquivo (`index.html`)
contém marcação, estilo e comportamento.

## ▶️ Como rodar

Abrir `index.html` diretamente no navegador (não requer servidor nem instalação).

## 🧠 Competências demonstradas

- HTML Semântico e organização de layout complexo (grid de 3 colunas responsivo)
- CSS Moderno (custom properties, Grid, Flexbox, media queries, drawers com transform)
- JavaScript Moderno (ES6+): manipulação de DOM, delegação de eventos, `localStorage`
- Componentização via geração dinâmica de UI a partir de dados embutidos no próprio DOM
- Responsividade Mobile (drawers deslizantes com backdrop)
- Acessibilidade Básica (`aria-expanded`, `aria-pressed`, `aria-selected`, `focus-visible`)

## 📝 Observações

Projeto nascido como ferramenta de apoio ao [Koyos Studios Playbook](file:///d:/Software%20Projects/Koyos%20Studios%20Playbook) — visualiza e traduz os documentos de SDLC desse repositório para stakeholders não-técnicos. Ainda em desenvolvimento: o conteúdo dos documentos (accordions) está fixo no HTML; a evolução natural seria carregar os arquivos `.md` reais do playbook dinamicamente.
