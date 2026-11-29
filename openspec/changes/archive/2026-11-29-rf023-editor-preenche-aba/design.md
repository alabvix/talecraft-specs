## Context

O `EditorCapitulo` usa o `EditorContent` do Tiptap. O wrapper do componente é
um `div` próprio e o elemento editável (ProseMirror) fica dentro dele. A versão
anterior dava `min-height: 520px` apenas ao elemento editável e uma largura
máxima centralizada, então a página acompanhava o tamanho do texto.

## Goals / Non-Goals

**Goals**

- Página com largura total da aba e altura estável.
- Rolagem interna quando o texto passa da área.
- Tela cheia preenchendo a janela.
- Ícones de alinhamento claros.

**Non-Goals**

- Mudar a toolbar ou os comandos do editor.
- Alterar o banco, o HTML gravado ou o autosave.

## Decisions

### D1 — Altura da página no contêiner raiz

`.editorcapitulo` recebe `height: clamp(480px, calc(100dvh - 240px), 1200px)`.
A página usa `flex: 1` e o elemento editável `height: 100%` com
`overflow-y: auto`, então a altura não depende do conteúdo.

### D2 — Wrapper do EditorContent

O wrapper do Tiptap recebe a classe `editorcapitulo__area`, com `flex: 1` e
`min-width/min-height: 0`. Sem isso, o wrapper encolhe para a largura intrínseca
do texto e a página não preenche a aba.

### D3 — Tela cheia

O overlay continua `position: fixed; inset: 0`, agora com `height: 100dvh` e
`overflow: hidden`; a rolagem fica no miolo. A toolbar e o rodapé permanecem
visíveis.

### D4 — Ícones SVG

Quatro novos glifos em `Icone.jsx` desenham linhas alinhadas à esquerda, ao
centro, à direita e de largura total. Os botões passam a renderizar
`<Icone />` em vez de símbolos Unicode.

## Risks / Trade-offs

- **Altura fixa em janelas muito baixas** → mínimo de 480 px; a página principal
  continua rolando.
- **Zoom do WebView** → `dvh` acompanha a escala, como o restante da interface.

## Migration Plan

Sem migração. Rollback é voltar o CSS e os ícones.

## Open Questions

Nenhuma.
