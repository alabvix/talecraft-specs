## Context

O ProseMirror não trata `Tab` por padrão e o reset global `ul { list-style:
none; }` do design system removia os marcadores. O editor usa o Tiptap com as
classes do design system.

## Goals / Non-Goals

**Goals**

- `Tab`/`Shift+Tab` úteis para prosa e listas.
- Tabulação persistente no HTML.
- Marcadores visíveis sem afetar as listas fora do editor.

**Non-Goals**

- Configurar o tamanho da tabulação.
- Mudar o reset global de `ul` (outras telas dependem dele).

## Decisions

### D1 — Extensão de teclado

Uma extensão `TabulacaoCapitulo` adiciona atalhos `Tab` e `Shift-Tab`. Em
listas, usa `sinkListItem`/`liftListItem`; fora, insere ou remove a tabulação
com uma transação do ProseMirror.

### D2 — Quatro espaços não separáveis

O `\t` literal é normalizado ao recarregar o HTML. A tabulação visual usa
`\u00A0` repetido quatro vezes, que o HTML preserva (`&nbsp;`), e o
`white-space` do editor já preserva a sequência. `Shift+Tab` remove até quatro
desses espaços imediatamente antes do cursor.

### D3 — Marcadores por escopo

As regras de `list-style` ficam em `.editorcapitulo__conteudo`, restaurando
disco/círculo/quadrado e decimal/alfa apenas dentro do editor. O reset global de
`ul` continua valendo para menus, cards e demais listas da interface.

## Risks / Trade-offs

- **Espaços não separáveis no texto copiado** → visíveis como recuo; a
  alternativa (`\t`) não sobrevive ao ciclo HTML.
- **Tab capturado** → o foco não sai do editor por `Tab`; é o comportamento
  pedido para escrita.

## Migration Plan

Sem migração. Rollback é remover a extensão e as regras de `list-style`.

## Open Questions

Nenhuma.
