## 1. Requisitos e documentação

- [x] 1.1 Adicionar o RF020 em `documents/talecraft.md` (telas, fluxos, regras e critérios).
- [x] 1.2 Criar a capability `unsaved-changes` nas specs consolidadas.

## 2. Núcleo da guarda

- [x] 2.1 Criar `src/alteracoesPendentes.jsx` com provedor, registro por fonte, selo, modal e grupos.
- [x] 2.2 Criar `src/comparacao.js` com igualdade profunda e listas sem ordem.
- [x] 2.3 Criar `src/alteracoes.css` para o selo e a modal.
- [x] 2.4 Envolver o `App` no provedor em `src/main.jsx`.

## 3. Navegação

- [x] 3.1 Proteger no `App` a troca de página, livro, personagem, mundo e temas.
- [x] 3.2 Proteger a troca de seção em `TelaLivro`.
- [x] 3.3 Proteger troca de capítulo, troca de personagem no elenco, saída do mapa e troca de aba saindo de Mapas.

## 4. Editores

- [x] 4.1 Detectar pendência em Dados do Livro, Personagem e Mundo, incluindo registros novos.
- [x] 4.2 Detectar pendência no painel do capítulo com numero/personagens normalizados.
- [x] 4.3 Detectar pendência no vínculo Personagem–Livro e no editor de mapa.

## 5. Modais

- [x] 5.1 Proteger o fechamento de `ModalEntradaMundo`, `ModalFaccao`, `ModalMapa` e `ModalFaccaoPersonagem`.
- [x] 5.2 Proteger `ModalSelecaoPersonagens` e `ModalSelecaoMundos` quando houver marcação.
- [x] 5.3 Manter `ModalRelacoes` fora da guarda, porque grava a relação imediatamente.

## 6. Janela e verificação

- [x] 6.1 Interceptar `beforeunload` e `onCloseRequested`, com permissões Tauri de close/destroy.
- [x] 6.2 Criar `scripts/verificar-rf020.mjs` cobrindo selo, modal, continuar, descartar, registros novos, capítulo, vínculo, modal, mapa, recarga e fechamento.
- [x] 6.3 Ajustar os verificadores afetados pela guarda e pelo esquema v25.
- [x] 6.4 Rodar `npm run verificar:rust`, `npm run build`, regressão RF004–RF019, `verificar-rf020` e `openspec validate --all`.
- [x] 6.5 Atualizar os `AGENTS.md` dos dois repositórios.
