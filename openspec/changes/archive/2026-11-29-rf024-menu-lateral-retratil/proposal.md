## Why

O menu lateral ocupa 236 px fixos na tela inicial e no modo livro. Em telas
menores ou com a escala de leitura aumentada, o espaço do conteúdo fica
comprimido, e o escritor não tem como priorizar a área de trabalho.

## What Changes

- Botão **Recolher menu** / **Expandir menu** no topo do menu lateral, presente
  na casca raiz e na casca do livro.
- Recolhido, o menu vira uma faixa de 72 px só com ícones, com tooltips e
  rótulos acessíveis.
- A marca TaleCraft e a faixa do livro se adaptam ao modo recolhido, mantendo
  apenas o símbolo.
- O estado é compartilhado entre a raiz e o livro e persiste em `localStorage`.

## Capabilities

### New Capabilities

- `collapsible-sidebar`: menu lateral recolhível nas duas cascas do aplicativo.

### Modified Capabilities

Nenhuma.

## Impact

- **Front-end:** `App.jsx`, `TelaLivro.jsx`, `Sidebar.jsx`, `SidebarLivro.jsx`,
  `Icone.jsx`, `talecraft.css` e o novo `menuLateral.js`.
- **Testes:** novo `scripts/verificar-rf024.mjs`; regressão RF002, RF011 e
  RF020.
- **Sem banco, sem comando e sem migração.**
- **Fora do escopo:** menu retrátil por página, modo somente ícones permanente
  sem expansão, atalho de teclado e reorganização dos itens.

## Fora do escopo

- Mudar a ordem ou os grupos do menu.
- Recolher automaticamente por largura de janela além do comportamento atual.
