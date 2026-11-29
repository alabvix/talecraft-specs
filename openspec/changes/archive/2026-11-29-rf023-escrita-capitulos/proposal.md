## Why

O capítulo hoje guarda apenas o **planejamento** (número, título, status,
tipo, textos de apoio e o arco dos personagens). Não existe um lugar para o
escritor escrever o corpo do capítulo dentro do TaleCraft: ele precisa sair do
aplicativo e usar outro editor, perdendo o vínculo entre o texto e o restante do
planejamento.

## What Changes

- Nova aba **Escrita** no painel do capítulo, depois de **Personagens do
  Capítulo**, com um editor de texto rico.
- Formatação básica: negrito, itálico, sublinhado, parágrafo, títulos 1 e 2,
  listas com marcadores e numerada, citação, alinhamento esquerdo/central/
  direito/justificado, desfazer/refazer e limpar formatação.
- Contador de palavras e caracteres e indicador **Salvando… / Salvo / Falha ao
  salvar**.
- Autosave do texto com debounce, sem tocar nos demais campos do capítulo.
- Botão **Maximizar** que expande a aba em uma camada de foco cobrindo a janela,
  com **Sair da tela cheia** e `Esc`.
- Novo campo `texto` no capítulo, em HTML produzido pelo editor, com migração
  **v26** aditiva.
- Comando Tauri dedicado `salvar_texto_capitulo`, usado pelo autosave e pelo
  **Salvar** do painel.
- O texto participa da guarda de alterações pendentes do RF020.

## Capabilities

### New Capabilities

- `chapter-writing`: editor de escrita do capítulo, formatação, autosave, modo
  foco e persistência do texto.

### Modified Capabilities

- `book-workspace`: o painel do capítulo passa a ter quatro abas, incluindo
  **Escrita**.
- `database-foundation`: nova migração **v26** com a coluna `capitulo.texto`.

## Impact

- **Banco:** migração v26 (`ALTER TABLE capitulo ADD COLUMN texto`).
- **Back-end:** `capitulo::salvar_texto`, comando `salvar_texto_capitulo`,
  `obter_capitulo` devolve o texto; `salvar_capitulo` não altera o texto.
- **Front-end:** `EditorCapitulo.jsx` (Tiptap), aba em `PainelCapitulo.jsx`,
  `salvarTextoCapitulo` em `capitulosApi.js` e estilos em `livros.css`.
- **Dependências:** `@tiptap/react`, `@tiptap/pm`, `@tiptap/starter-kit`,
  `@tiptap/extension-text-align`, `@tiptap/extension-character-count` e
  `@tiptap/extension-placeholder`.
- **Testes:** novo `scripts/verificar-rf023.mjs`; ajuste do
  `verificar-rf015.mjs` para a quarta aba; regressão RF015 e RF020.
- **Fora do escopo:** imagens no texto, tabelas, links, cores, realce,
  comentários, exportação do texto do capítulo e versionamento/histórico.
