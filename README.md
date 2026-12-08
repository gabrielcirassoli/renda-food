# Renda+Food — Visão Geral (Fintech FIAP · Fase 4)

O **Renda+Food** ajuda entregadores de comida a organizar seus ganhos e criar reservas
para combustível, manutenção e dias de menor movimento, de forma simples e automática.

Esta é a tela **Visão Geral** (Frame 2 do protótipo da Fase 2), que atende à
User Story 4 — *Acompanhar ganhos e reservas*. Ela foi feita com **HTML, CSS e Tailwind CSS**.

## Como abrir
Abra o arquivo `index.html` no navegador com dois cliques. Não precisa de internet nem de instalação.

## Estrutura
```
index.html          → estrutura da tela
css/tailwind.css    → Tailwind CSS já compilado (funciona offline)
css/style.css       → identidade visual da Renda+Food (cores, fonte, cards, gráfico e tabela)
src/input.css       → arquivo de entrada do Tailwind
tailwind.config.js  → configuração do Tailwind
```

## Responsividade
- **Celular:** logo no topo, cards empilhados, menu inferior fixo e tabela com rolagem lateral.
- **Tablet/Desktop:** menu lateral, cards em 3 colunas, gráfico e reservas lado a lado.

## Recompilar o Tailwind (opcional)
```
npx tailwindcss@3 -i src/input.css -o css/tailwind.css --minify
```

Gabriel Cirassoli Fernandes de Souza — RM574869
