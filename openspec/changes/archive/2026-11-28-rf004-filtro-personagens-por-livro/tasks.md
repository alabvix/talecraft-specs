## 1. Requisitos e documentação

- [x] 1.1 Atualizar o RF004 em `documents/talecraft.md` (TL001, RN010 e CA010).
- [x] 1.2 Atualizar a capability `character-library` com o filtro por livro e **Sem livro**.

## 2. Domínio Rust

- [x] 2.1 Ampliar `personagem::listar` com `filtro_livro: Option<i64>` e `sem_livro: bool`.
- [x] 2.2 Filtrar com `EXISTS`/`NOT EXISTS` em `livro_personagem`, mantendo a busca por nome.
- [x] 2.3 Atualizar o comando `listar_personagens` no `lib.rs`.
- [x] 2.4 Adicionar teste de filtro por livro, **Sem livro** e busca combinada.

## 3. Front-end

- [x] 3.1 Atualizar `personagensApi.listarPersonagens` para enviar `livroId` e `semLivro`.
- [x] 3.2 Carregar os livros cadastrados em `TelaPersonagens`.
- [x] 3.3 Montar o select com **Todos os livros**, **Sem livro** e os títulos.
- [x] 3.4 Recarregar a lista ao trocar busca ou filtro, com estado vazio contextual.

## 4. Verificação

- [x] 4.1 Atualizar `scripts/verificar-rf004.mjs` com os cenários do filtro.
- [x] 4.2 Rodar `npm run verificar:rust` e `npm run build`.
- [x] 4.3 Rodar regressão RF004, RF005, RF006 e RF009.
- [x] 4.4 Rodar `openspec validate --all`.
- [x] 4.5 Atualizar os `AGENTS.md` dos dois repositórios.
