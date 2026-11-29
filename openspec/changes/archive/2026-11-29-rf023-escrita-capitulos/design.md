## Context

O painel do capítulo (`PainelCapitulo.jsx`) mantém um único formulário e troca
apenas o conteúdo das abas. O capítulo já guarda textos de planejamento, mas não
tem corpo escrito. O aplicativo não tinha nenhuma biblioteca de editor rico:
apenas React, Vite e Tauri.

## Goals / Non-Goals

**Goals**

- Escrever o corpo do capítulo dentro do painel, sem sair do TaleCraft.
- Formatação suficiente para prosa: marcas, títulos, listas, citação e
  alinhamento.
- Autosave confiável e indicador de estado.
- Modo de foco para escrita concentrada.
- Texto preservado por qualquer gravação de planejamento.

**Non-Goals**

- Imagens, tabelas, links, cores, realce, comentários ou controle de alterações.
- Exportação do texto do capítulo.
- Histórico de versões ou comparação de rascunhos.
- Substituir os campos de planejamento existentes.

## Decisions

### D1 — Tiptap como motor do editor

`@tiptap/react` + `@tiptap/starter-kit` + extensões de alinhamento, contagem e
placeholder. O Tiptap gera HTML a partir de um schema fechado, tem histórico e
seleção confiáveis, e evita depender do `document.execCommand`, obsoleto.

### D2 — Texto em HTML no próprio capítulo

Nova coluna `capitulo.texto TEXT NOT NULL DEFAULT ''` na migração **v26**
aditiva. Não há `CHECK` novo, então a tabela não é recriada. `obter` devolve o
texto; `listar` continua enxuto.

### D3 — Gravação separada do planejamento

`capitulo::salvar` **não** atualiza `texto`. Um comando dedicado
`salvar_texto_capitulo` atualiza somente o texto e `atualizado_em`. Assim, um
payload antigo ou parcial de planejamento nunca apaga o que foi escrito.

### D4 — Autosave com debounce

O `PainelCapitulo` agenda a gravação ~800 ms após a última edição e mantém um
contador de geração para descartar respostas antigas. O **Salvar** do painel
cancela o timer, grava o texto pendente e só então grava os metadados.

### D5 — Editor sob demanda

O `EditorCapitulo` é carregado por `React.lazy` apenas quando a aba **Escrita**
é aberta, mantendo o peso do Tiptap fora da abertura do aplicativo.

### D6 — Modo foco na própria aba

**Maximizar** adiciona a classe `is-maximizado`, que fixa o editor sobre a
janela (`position: fixed; inset: 0`). A mesma instância do editor é mantida, com
seleção e histórico. `Esc` sai; não há janela nova nem API de tela cheia do
WebView.

### D7 — Guarda do RF020 sem tratamento especial

O texto entra em `form.texto` e na comparação normalizada de `PainelCapitulo`.
O autosave atualiza apenas o baseline de `texto`; quando conclui, a pendência
some naturalmente.

### D8 — Sem sanitização manual

O schema do Tiptap filtra a colagem externa e só produz os nós e marcas
permitidos. Não é necessário um sanitizador à parte para o fluxo interno.

## Risks / Trade-offs

- **Bundle maior** → o chunk do editor é separado e carregado sob demanda.
- **Autosave e Salvar simultâneos** → controle de geração e cancelamento do
  timer antes do salvamento explícito.
- **Duas fontes de verdade do texto** → o baseline é atualizado com o retorno do
  comando dedicado, que devolve o capítulo relido.
- **HTML legado ou colado** → o schema do editor normaliza ao carregar e ao
  gravar; o conteúdo perigoso não é renderizado no painel.

## Migration Plan

A v26 é aditiva: bancos anteriores ganham `texto` vazio e os capítulos existentes
continuam válidos. Rollback é remover a coluna em uma migração futura; o texto
não interfere nos demais campos.

## Open Questions

Nenhuma no fechamento.
