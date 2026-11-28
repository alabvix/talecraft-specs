## Why

O campo **Filtrar por livro** da tela principal de Personagens existe desde o
RF004, mas ficou desabilitado com **Nenhum livro cadastrado** porque a associação
personagem–livro ainda não existia. O RF014 criou os vínculos em
`livro_personagem`, porém o filtro nunca foi conectado. Hoje o escritor não
consegue restringir a biblioteca global aos personagens de um livro.

## What Changes

- O filtro **Filtrar por livro** passa a listar **Todos os livros**, **Sem
  livro** e os livros cadastrados.
- **Todos os livros** inclui personagens sem vínculo.
- **Sem livro** mostra somente os personagens sem nenhum vínculo.
- Um livro específico mostra somente os personagens associados a ele.
- O filtro combina com a busca por nome.
- Sem livros cadastrados, o controle continua desabilitado com **Nenhum livro
  cadastrado**.
- O back-end `listar_personagens` ganha filtro por `livro_id` e por
  `sem_livro`.

## Capabilities

### New Capabilities

Nenhuma.

### Modified Capabilities

- `character-library`: a lista principal de Personagens ganha o filtro por livro
  e a opção **Sem livro**; o cenário antigo de filtro vazio é substituído.

## Impact

- **App:** `src-tauri/src/personagem.rs`, `src-tauri/src/lib.rs`,
  `src/personagensApi.js` e `src/componentes/TelaPersonagens.jsx`.
- **Testes:** novo caso Rust em `src-tauri/src/personagem/testes.rs` e cenários
  no `scripts/verificar-rf004.mjs`.
- **Banco:** nenhuma migração; usa `livro_personagem` existente.
- **Fora do escopo:** o filtro por livro de Worldbuilding continua sem opções.
