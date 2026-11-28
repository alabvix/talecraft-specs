## 1. Requisitos e documentação

- [x] 1.1 Adicionar o RF022 em `documents/talecraft.md`.
- [x] 1.2 Criar a capability `settings`.

## 2. Preferências globais

- [x] 2.1 Criar `src/configuracoes.jsx` com provider, níveis, persistência e modal.
- [x] 2.2 Envolver o `App` no `ProvedorConfiguracoes` em `main.jsx`.
- [x] 2.3 Adicionar o glifo `configuracoes` ao `Icone.jsx`.
- [x] 2.4 Adicionar o botão **Configurações** à `Topbar.jsx`.

## 3. Escala e modal

- [x] 3.1 Aplicar zoom por `getCurrentWebview().setZoom` e marcar `data-escala-leitura`.
- [x] 3.2 Persistir em `talecraft.escalaLeitura` e restaurar 100%.
- [x] 3.3 Criar a modal com cinco níveis, prévia, restaurar e fechar.
- [x] 3.4 Fechar por `Esc`, botão e clique no fundo.
- [x] 3.5 Ignorar as janelas `#ficha=` e `#mundo=`.
- [x] 3.6 Adicionar os estilos da modal, opções e botão responsivo.

## 4. Tauri

- [x] 4.1 Adicionar `core:webview:allow-set-webview-zoom` à capability.

## 5. Verificação

- [x] 5.1 Criar `scripts/verificar-rf022.mjs` com raiz, livro, níveis, persistência, restauração, Esc, RF020 e 140%.
- [x] 5.2 Ajustar `verificar-rf002.mjs` para a versão dinâmica.
- [x] 5.3 Rodar `npm run verificar:rust`, `npm run build` e os verificadores RF002/RF011/RF022.
- [x] 5.4 Rodar `openspec validate --all`.
- [x] 5.5 Atualizar os `AGENTS.md` dos dois repositórios.
