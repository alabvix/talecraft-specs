## Context

O livro já tem as seções **Personagens** e **Worldbuilding**, mas as duas só
associam registros globais existentes. `TelaPersonagem` e `TelaMundo` são
formulários completos de página inteira; duplicá-los num modal criaria dois
cadastros divergentes.

## Goals / Non-Goals

**Goals**

- Criar Personagem e Mundo sem sair do livro.
- Reutilizar os formulários globais completos.
- Associar automaticamente ao livro e abrir o item criado.
- Manter as ações de associação existentes.
- Participar da guarda de alterações pendentes.

**Non-Goals**

- Criar entradas/mapas sem um Mundo associado.
- Alterar os fluxos globais fora do livro.
- Criar um novo comando de backend ou migração.

## Decisions

### D1 — Overlay em vez de modal curto

`TelaLivro` renderiza `TelaPersonagem` ou `TelaMundo` dentro de
`.overlay-criacao`, uma camada fixa com rolagem. O formulário global é o mesmo,
sem campos duplicados. O overlay fica abaixo da modal de alterações pendentes do
RF020.

### D2 — Associação no callback de criação

`TelaPersonagem` e `TelaMundo` ganham a prop opcional `aoCriarNoLivro`. Ela é
chamada somente quando `!form.id` e depois do salvamento. O pai usa
`associarPersonagensAoLivro` ou `associarMundosAoLivro` e fecha o overlay.

Se a associação falhar, o registro global permanece e a seção mostra o erro; o
escritor pode usar **Adicionar Personagens** ou **Associar mundos**.

### D3 — Foco no item criado

`TelaPersonagensLivro` recebe `personagemInicialId` e inicializa o detalhe com
ele. `TelaWorldbuildingLivro` recebe `mundoInicialId` e prioriza essa aba na
seleção. `TelaLivro` incrementa versões e usa `key` para remontar as seções com
os dados atualizados.

### D4 — Botões e livro não salvo

As seções ganham os botões **Novo personagem** e **Novo mundo**. Em livro não
salvo os botões ficam desabilitados, assim como as associações existentes.

### D5 — Guarda de saída

O `Voltar` do overlay chama `fecharCriacao`, que usa `guardarSaida`. Assim, um
rascunho de personagem/mundo cai na modal do RF020.

## Risks / Trade-offs

- **Overlay com página inteira** → o formulário mantém a própria casca `main`;
  o overlay é um irmão do `main` do livro, evitando aninhamento.
- **Associação pós-salvamento** → se falhar, o registro global não é perdido.
- **Remontagem por `key`** → perde seleção anterior da seção, mas garante o item
  novo em foco.

## Migration Plan

Sem migração. Rollback é remover o overlay e as props de criação; os fluxos
globais continuam intactos.

## Open Questions

Nenhuma.
