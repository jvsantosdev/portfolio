# Carrossel de projetos com prints reais

## Intenção

Quem visita o portfólio (principalmente recrutadores) vê um projeto por vez, com a tela real e um link para abrir cada um no ar. Depois disso, o README do perfil no GitHub recebe os mesmos links.

## Objetivos

- A seção /projetos vira um carrossel horizontal: setas ‹ ›, bolinhas e arrastar no celular.
- Cada card mostra um **print real** do projeto no topo.
- Descrições e links atualizados ("Ver no ar" e GitHub).

## Não-objetivos

- Autoplay, porque atrapalha a leitura.
- Mudar o resto do site.

## Anti-objetivos

- Adicionar dependência: o site é HTML/CSS/JS puro.
- Prints pesados que deixem o site lento.

## Abordagens consideradas

1. **Rolagem nativa com encaixe (CSS scroll-snap) e um JS pequeno para setas e bolinhas.** ✅ Escolhida pelo João: não adiciona dependência, o arrastar é o do navegador e é acessível.
2. Slider em JS com transições: mais código, e o arrastar no celular fica pior.
3. Biblioteca (Swiper): adiciona uma dependência de ~40 KB num site que se vende como "sem dependências".

## Decisões

- Ordem: Triagem → English for Dev → AI Support Hub → Controle Financeiro. Validador UFC e Conversor de Moedas ficam de fora.
- Prints (decisão do João):
  - Triagem: do site da Vercel, com um laudo fictício.
  - English for Dev: do site no ar.
  - Controle Financeiro: do app, logado na conta de teste. O João faz o login no navegador.
  - AI Support Hub: mantém o desenho SVG atual (não tem site no ar).
- Imagens em `assets/projetos/*.webp`, com `loading="lazy"`, `width`/`height` definidos e texto alternativo em PT/EN (`data-alt-pt`/`data-alt-en`, como o site já faz).
- Links:
  - Triagem: Vercel + repositório.
  - English for Dev: site no ar; sem GitHub, porque o código é privado.
  - AI Support Hub: DavidGBbr/AI-Support-Hub.
  - Controle Financeiro: sem mudança.
  - Rodapé: link do LinkedIn corrigido para /in/joao-vitor-santos-de-oliveira.

## Fica para quem implementar

- Largura dos slides e espaçamento, seguindo os tokens do site.
- Teclado: setas focáveis; o trilho rolável recebe foco.
- `prefers-reduced-motion`: rolagem sem animação.
