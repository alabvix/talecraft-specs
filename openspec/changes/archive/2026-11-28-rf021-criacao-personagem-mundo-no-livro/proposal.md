## Why

As seções **Personagens** e **Worldbuilding** do livro só permitem associar
registros já existentes na biblioteca global. Se o personagem ou o mundo ainda
não existe, o escritor precisa sair do livro, criar no nível raiz e voltar para
associar. O RF021 elimina essa ida e volta.

## What Changes

- A seção **Personagens** do livro ganha **Novo personagem**.
- A seção **Worldbuilding** do livro ganha **Novo mundo**, inclusive no estado
  vazio.
- As ações abrem os formulários globais completos em um **overlay** sobre a
  página do livro.
- Ao salvar, o registro é criado na biblioteca global, associado automaticamente
  ao livro e o item recém-criado fica em foco:
  - personagem abre o detalhe do vínculo;
  - mundo novo vira a aba ativa.
- O overlay participa da guarda de alterações pendentes do RF020.
- **Adicionar Personagens** e **Associar mundos** continuam disponíveis.
- Sem migração e sem comando novo no backend.

## Capabilities

### New Capabilities

- `in-book-creation`: criação de Personagem e Mundo a partir do livro com
  overlay, associação automática e abertura do item criado.

### Modified Capabilities

Nenhuma.

## Impact

- **App:** `TelaLivro.jsx` (overlay e associação), `TelaPersonagensLivro.jsx`,
  `TelaWorldbuildingLivro.jsx`, `TelaPersonagem.jsx`, `TelaMundo.jsx` e
  `livros.css`.
- **Testes:** novo `scripts/verificar-rf021.mjs`.
- **Specs:** novo RF021 em `documents/talecraft.md` e capability
  `in-book-creation`.
- **Fora do escopo:** criar entradas/mapas sem um Mundo associado e alterar o
  fluxo global de criação fora do livro.
