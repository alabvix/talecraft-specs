## 1. Requisitos e documentação

- [x] 1.1 Adicionar o RF021 em `documents/talecraft.md`.
- [x] 1.2 Criar a capability `in-book-creation`.

## 2. Overlay e criação

- [x] 2.1 Adicionar o estado de criação e os callbacks de associação em `TelaLivro`.
- [x] 2.2 Renderizar `TelaPersonagem` e `TelaMundo` em `.overlay-criacao`.
- [x] 2.3 Adicionar `.overlay-criacao` no `livros.css`.
- [x] 2.4 Adicionar `aoCriarNoLivro` em `TelaPersonagem` e `TelaMundo`.

## 3. Seções do livro

- [x] 3.1 Adicionar **Novo personagem** em `TelaPersonagensLivro`, com botão desabilitado em livro não salvo.
- [x] 3.2 Abrir o vínculo do personagem recém-criado via `personagemInicialId`.
- [x] 3.3 Adicionar **Novo mundo** em `TelaWorldbuildingLivro`, inclusive no estado vazio.
- [x] 3.4 Ativar a aba do mundo recém-criado via `mundoInicialId`.
- [x] 3.5 Manter **Adicionar Personagens** e **Associar mundos**.

## 4. Verificação

- [x] 4.1 Criar `scripts/verificar-rf021.mjs` com os dois overlays, associação, foco, cancelamento e livro não salvo.
- [x] 4.2 Rodar `npm run verificar:rust` e `npm run build`.
- [x] 4.3 Rodar regressão RF011, RF014, RF017 e RF020.
- [x] 4.4 Rodar `openspec validate --all`.
- [x] 4.5 Atualizar os `AGENTS.md` dos dois repositórios.
