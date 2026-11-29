## Context

A casca raiz (`App.jsx`) e a casca do livro (`TelaLivro.jsx`) montam o mesmo
layout em grid: a coluna `--sidebar-w` (236 px) com `.sidebar` e a área
principal. O estado do menu precisa valer para as duas e sobreviver a reabrir o
aplicativo.

## Goals / Non-Goals

**Goals**

- Recolher para uma faixa de ícones de 72 px nas duas cascas.
- Estado compartilhado e persistente.
- Itens acessíveis por tooltip e rótulo no modo recolhido.
- Sem mexer no domínio, no banco ou na guarda do RF020.

**Non-Goals**

- Mudar a ordem/grupos do menu.
- Recolhimento automático por largura (além do já existente em 900 px).

## Decisions

### D1 — Preferência no App

`App.jsx` guarda `menuRetraido` e passa para `Sidebar` e para `TelaLivro` (que
repassa a `SidebarLivro`). Assim a raiz e o livro compartilham o mesmo estado e
a troca de casca não diverge.

### D2 — Persistência local

`src/menuLateral.js` lê/grava `talecraft.menuRetraido` no `localStorage`. O
estado inicial é lido na criação do `useState`, sem flash de menu aberto. Falha
de armazenamento mantém o estado só na sessão.

### D3 — Largura por classe no `.app`

A classe `app--menu-retraido` no contêiner define `--sidebar-w: 72px`, que já é
usada pelo grid, pela marca e pela faixa do livro. Isso evita duplicar regras de
largura em cada casca.

### D4 — Faixa de ícones

No modo recolhido, o texto dos itens, o rodapé, os rótulos de grupo e os textos
da marca são ocultados por CSS; os grupos viram divisórias e cada item mantém
`title` e `aria-label`. O botão de alternância fica no topo do menu.

## Risks / Trade-offs

- **Tooltip depende do `title` nativo** → suficiente para o desktop e para os
  verificadores; nenhum componente novo de tooltip.
- **Menu capturado em 72 px** → os ícones são a única affordance; por isso o
  botão de expandir permanece sempre no topo.
- **Estado global** → recolher no livro também recolhe na raiz, por decisão de
  consistência.

## Migration Plan

Sem migração. Rollback é remover `menuLateral.js`, as props e a classe.

## Open Questions

Nenhuma.
