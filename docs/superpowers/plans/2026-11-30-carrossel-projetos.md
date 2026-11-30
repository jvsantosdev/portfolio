# Carrossel de projetos com prints reais: plano de implementação

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Transformar a seção /projetos num carrossel horizontal, com prints reais e links atualizados.

**Architecture:** O `.projects` vira um trilho com `scroll-snap`. Um bloco novo no `script.js` cuida das setas e das bolinhas a partir da posição de rolagem; não há estado próprio. Os prints são arquivos `.webp` estáticos em `assets/projetos/`.

**Tech Stack:** HTML, CSS e JS puro (sem build e sem dependências).

**Spec:** `docs/superpowers/specs/2026-11-30-carrossel-projetos-design.md`

## Global Constraints

- Nenhuma dependência nova: o site continua sem build.
- Todo texto visível em PT e EN, com `data-pt`/`data-en`. Os `alt` usam `data-alt-pt`/`data-alt-en` e os `aria-label` usam `data-aria-pt`/`data-aria-en`, padrões que o `script.js` já troca.
- Sem autoplay.
- Ordem: Triagem → English for Dev → AI Support Hub → Controle Financeiro.

## Review Focus

- **Cards fora da tela na horizontal:** o `.reveal` usa IntersectionObserver na vertical. Um card fora da área visível do trilho não pode ficar invisível (opacity 0) ao rolar para ele. Teste: ir até o último card pelas setas; ele aparece por inteiro.
- **Troca de idioma:** os `aria-label` das setas e bolinhas e os `alt` dos prints mudam ao alternar PT/EN.
- **Teclado:** Tab chega nas setas e nas bolinhas; Enter muda o card; com foco no trilho, as setas ← → do teclado rolam.
- **Celular (375px):** um card ocupa ~85% da largura e mostra um pedaço do próximo (indica que dá para arrastar); setas e bolinhas continuam usáveis.
- **prefers-reduced-motion:** a rolagem pelas setas é instantânea, sem `smooth`.

---

### Task 1: Trilho do carrossel com setas e bolinhas

**Files:**
- Modify: `index.html` (seção `#projetos`: envolver `.projects` e acrescentar os controles depois dele)
- Modify: `styles.css` (bloco `/* ---------- Projetos ---------- */` e o media query da linha ~868)
- Modify: `script.js` (bloco novo `// ---- Carrossel de projetos ----` depois do bloco de reveal)

**Interfaces:**
- Produces: marcação `<div class="carousel" data-carousel>` › `<div class="projects" tabindex="0" aria-label…>` › `.project` (cards). Logo depois do trilho, `<div class="carousel__nav">` com `button.carousel__arrow[data-dir="-1"|"1"]` e `div.carousel__dots`, que o JS preenche com um `button` por card.

- [ ] **Step 1:** CSS. `.projects` vira trilho: `grid-auto-flow: column`, `grid-auto-columns: min(85%, 420px)` (no desktop ≥ 900px, `calc((100% - 2*gap)/2.4)` para mostrar 2 cards e um pedaço do terceiro), `overflow-x: auto`, `scroll-snap-type: x mandatory` e barra de rolagem escondida. `.project` recebe `scroll-snap-align: start`. Remover o `grid-template-columns: repeat(2…)` do media query. Setas: círculo de 44px com borda `var(--line)` e hover `var(--client)`. Bolinha ativa: barra de 22px em `var(--client)`.
- [ ] **Step 2:** JS. A função `initCarousel(root)` liga o clique das setas a `scrollTo` no próximo/anterior card e o das bolinhas a um card específico. Ao rolar, marca a bolinha do card mais próximo da borda esquerda (via `requestAnimationFrame`) e desativa a seta ‹ no início e a › no fim. Usa `behavior: reduceMotion ? "auto" : "smooth"`, reaproveitando o `reduceMotion` que o `script.js` já calcula.
- [ ] **Step 3:** Corrigir o reveal (Review Focus 1). Os cards dentro de `[data-carousel]` recebem `is-in` direto, sem esperar o IntersectionObserver.
- [ ] **Step 4:** Verificar no navegador, em 1280px e 375px, os 5 itens do Review Focus. Console sem erros.
- [ ] **Step 5:** Commit: `feat: carrossel na seção de projetos`.

### Task 2: Prints reais, ordem, textos e links dos cards

**Files:**
- Create: `assets/projetos/triagem.webp`, `assets/projetos/english4devs.webp`, `assets/projetos/controle-financeiro.webp` (copiados de `D:\Projetos\portfolio-spike\prints\`; 1200×750)
- Modify: `index.html` (os 4 `<article class="project">` e o link do LinkedIn no contato, linha ~662)
- Modify: `styles.css` (`.project__thumb img`)

**Interfaces:**
- Consumes: a estrutura de cards da Task 1 (sem mudança).

- [ ] **Step 1:** Reordenar os artigos: Triagem, English for Dev, AI Support Hub (mantém o SVG), Controle Financeiro.
- [ ] **Step 2:** Nos três cards com print, trocar o `<svg>` do `.project__thumb` por `<img src="assets/projetos/<nome>.webp" width="1200" height="750" loading="lazy" decoding="async">`, com `data-alt-pt`/`data-alt-en` descrevendo a tela. CSS: `aspect-ratio: 16/10; object-fit: cover; object-position: top; border-radius: 6px`.
- [ ] **Step 3:** Textos:
  - Triagem: "36 exames, cálculos clínicos (TFG, LDL) e fila de prioridade por valor crítico", stack `TypeScript · Vite · Vitest`. Links: "Ver no ar" (https://triagem-laboratorial.vercel.app) + GitHub.
  - English for Dev: "Ver no ar" (https://english4devs.davidbrigido.com.br), sem GitHub.
  - AI Support Hub: GitHub em https://github.com/DavidGBbr/AI-Support-Hub.
  - Lede da seção: citar os 4 projetos na nova ordem (PT e EN).
- [ ] **Step 4:** Contato: o LinkedIn passa para https://www.linkedin.com/in/joao-vitor-santos-de-oliveira.
- [ ] **Step 5:** Verificar no navegador: imagens carregam, `alt` muda com o idioma, todos os links abrem e o peso total dos prints é < 200 KB.
- [ ] **Step 6:** Commit: `feat: prints reais e links atualizados nos projetos`.

### Task 3: README do portfólio e do perfil no GitHub

**Files:**
- Modify: `README.md` (seção "Personalizar → Projetos": mencionar o carrossel e `assets/projetos/`)
- Modify: `jvsantosdev/jvsantosdev:README.md` (tabela "Projetos em destaque")

- [ ] **Step 1:** Perfil:
  - Triagem com "app no ar" (Vercel) e stack TS · Vite · Vitest.
  - English for Dev com o link do site.
  - Corrigir o link do LinkedIn.
  - Link do portfólio no topo.
- [ ] **Step 2:** Mostrar o diff dos dois READMEs ao João antes do push (regra do vault: ele vê antes de qualquer envio).
- [ ] **Step 3:** Commit + push nos dois repositórios, depois de aprovado.
