## Why

No editor da aba **Escrita**, a tecla `Tab` não inseria tabulação e a lista com
marcadores não exibia o marcador: o reset global de `ul` removia o `list-style`
e o ProseMirror deixava o `Tab` seguir a navegação normal do teclado.

## What Changes

- `Tab` passa a inserir uma tabulação visual no início do parágrafo, fora de
  listas, e a entrar um nível dentro de listas; `Shift+Tab` sai do nível ou
  remove a tabulação anterior.
- A tabulação é gravada como quatro espaços não separáveis, que sobrevivem ao
  HTML salvo e recarregado.
- As listas com marcadores e numeradas voltam a exibir **disco**, **círculo** e
  **quadrado** (e **decimal**/**alfa**) nas listas aninhadas.

## Capabilities

### New Capabilities

Nenhuma.

### Modified Capabilities

- `chapter-writing`: tabulação pelo teclado e marcadores visíveis nas listas.

## Impact

- **Front-end:** `EditorCapitulo.jsx` e `livros.css`; `@tiptap/core` passa a ser
  dependência direta.
- **Testes:** `verificar-rf023.mjs` cobre o marcador da lista, a tabulação e a
  persistência da tabulação após recarregar.
- **Sem banco, sem comando e sem migração.**

## Fora do escopo

- Tabulação configurável, réguas, recuo por parágrafo ou exportação do texto.
