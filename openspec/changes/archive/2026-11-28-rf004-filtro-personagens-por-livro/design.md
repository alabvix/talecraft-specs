## Context

A lista principal de Personagens consulta `listar_personagens`, que hoje só
aceita busca por nome. O vínculo personagem–livro existe desde o RF014 em
`livro_personagem`, mas o filtro da tela nasceu fixo no RF004, quando a entidade
Livro ainda não existia.

## Goals / Non-Goals

**Goals**

- Permitir filtrar por um livro cadastrado.
- Permitir localizar personagens sem nenhum vínculo com **Sem livro**.
- Combinar filtro de livro com a busca por nome.
- Manter **Todos os livros** como visão completa, incluindo não vinculados.

**Non-Goals**

- Criar/alterar vínculos pela tela principal.
- Exibir o papel do personagem no livro filtrado.
- Implementar o filtro por livro de Worldbuilding.
- Migração de banco.

## Decisions

### D1 — Filtro no domínio, não na tela

`personagem::listar` recebe `filtro_livro: Option<i64>` e `sem_livro: bool`.
O filtro usa `EXISTS`/`NOT EXISTS` em `livro_personagem`, mantendo a busca por
nome e a ordenação no mesmo comando. Filtrar no front-end exigiria carregar
todos os vínculos e cruzaria duas listas; o domínio já é a fonte da verdade.

`sem_livro` tem precedência sobre `filtro_livro`. A combinação não é usada pela
interface, mas evita que um estado inconsistente retorne resultados misturados.

### D2 — Opções do listbox

- `""` → **Todos os livros**;
- `"sem-livro"` → **Sem livro**;
- `"<id>"` → livro específico.

Sem livros cadastrados, o select fica desabilitado com **Nenhum livro
cadastrado**, preservando o estado vazio já existente.

### D3 — Recarregar antes de filtrar

A lista de livros é carregada ao montar `TelaPersonagens`. Como a tela é
remontada ao voltar de outra página, livros criados em outro fluxo aparecem na
próxima visita, sem polling.

### D4 — Estado vazio contextual

O texto do estado vazio diferencia busca, **Sem livro**, livro específico e
biblioteca vazia. Assim o escritor entende por que a lista está vazia.

## Risks / Trade-offs

- **Consulta com dois `EXISTS`** → o volume local é pequeno e há índice por
  `personagem_id` em `livro_personagem`.
- **Select sem livros** → permanece desabilitado, sem opções falsas.
- **Filtro de Worldbuilding** → continua com o comportamento antigo; não é
  afetado por este change.

## Migration Plan

Nenhuma migração. Rollback é remover os parâmetros e voltar o select ao estado
desabilitado; nenhum dado é alterado.

## Open Questions

Nenhuma.
