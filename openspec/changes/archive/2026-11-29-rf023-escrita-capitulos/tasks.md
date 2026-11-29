## 1. Requisitos e documentação

- [x] 1.1 Adicionar o RF023 em `documents/talecraft.md`.
- [x] 1.2 Criar a capability `chapter-writing` e atualizar `book-workspace` e
  `database-foundation`.
- [x] 1.3 Escrever proposta, design e tarefas em português (BR).

## 2. Banco e domínio

- [x] 2.1 Criar a migração **v26** aditiva com `capitulo.texto`.
- [x] 2.2 Acrescentar `texto` ao `Capitulo`, ler em `obter` e manter `listar`
  enxuto.
- [x] 2.3 Criar `capitulo::salvar_texto` sem tocar nos demais campos.
- [x] 2.4 Garantir que `capitulo::salvar` não altere `texto`.
- [x] 2.5 Registrar o comando `salvar_texto_capitulo` no `invoke_handler`.
- [x] 2.6 Testar migração v25 → v26 e preservação do texto no salvamento de
  planejamento (testes Rust).

## 3. Editor e aba Escrita

- [x] 3.1 Adicionar as dependências do Tiptap (`@tiptap/react`, `@tiptap/pm`,
  `@tiptap/starter-kit`, `extension-text-align`, `extension-character-count`,
  `extension-placeholder`).
- [x] 3.2 Criar `EditorCapitulo.jsx` com toolbar, atalhos, contador e rodapé.
- [x] 3.3 Adicionar a aba **Escrita** ao `PainelCapitulo`, com `texto` no
  formulário e carga sob demanda.
- [x] 3.4 Implementar **Maximizar** como camada de foco, com saída por botão e
  `Esc`.
- [x] 3.5 Adicionar `salvarTextoCapitulo` em `capitulosApi.js`.
- [x] 3.6 Estilizar o editor, a toolbar, a página e o modo foco em `livros.css`.

## 4. Autosave e guarda

- [x] 4.1 Agendar o autosave com debounce e estado **Salvando… / Salvo / Falha**.
- [x] 4.2 Descartar respostas de gravações antigas.
- [x] 4.3 Gravar o texto pendente no **Salvar** do painel, sem corrida.
- [x] 4.4 Incluir o texto na comparação de alterações pendentes do RF020.

## 5. Verificação

- [x] 5.1 Criar `scripts/verificar-rf023.mjs` com aba, toolbar, formatação,
  autosave, contador, maximizar/Esc, RF020, reabertura e **Salvar**.
- [x] 5.2 Ajustar `verificar-rf015.mjs` para a quarta aba.
- [x] 5.3 Rodar `npm run verificar:rust`, `npm run build` e `verificar-rf023`,
  `verificar-rf015` e `verificar-rf020`.
- [x] 5.4 Rodar `openspec validate --all`.
- [x] 5.5 Atualizar os `AGENTS.md` dos dois repositórios.
