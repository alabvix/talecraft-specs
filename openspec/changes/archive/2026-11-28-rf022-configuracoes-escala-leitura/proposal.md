## Why

O aplicativo não oferece ajuste de conforto visual: o tamanho da interface é
fixo em pixels. Escritores com monitores grandes, baixa visão ou preferência por
texto maior precisam alterar o zoom do sistema ou do WebView manualmente, sem
uma preferência persistida pelo TaleCraft.

## What Changes

- Novo botão **Configurações** com engrenagem e rótulo na topbar, presente na
  casca raiz e na casca do livro.
- Nova modal **Configurações** com o campo **Tamanho do texto** em cinco níveis:
  90%, 100%, 110%, 125% e 140%.
- Aplicação imediata por zoom do WebView, afetando a interface inteira.
- Persistência em `localStorage` e aplicação na abertura.
- **Restaurar padrão** volta para 100%.
- Fechamento por botão, `Esc` e clique no fundo, sem participar da guarda do
  RF020.
- Janelas de exportação não recebem o zoom, preservando o PDF.

## Capabilities

### New Capabilities

- `settings`: preferências globais, começando pelo tamanho da interface/texto.

### Modified Capabilities

Nenhuma.

## Impact

- **App:** `src/configuracoes.jsx`, `src/main.jsx`, `Topbar.jsx`, `Icone.jsx` e
  `talecraft.css`.
- **Tauri:** permissão `core:webview:allow-set-webview-zoom`.
- **Testes:** novo `scripts/verificar-rf022.mjs`; ajuste do RF002 para a versão
  dinâmica no splash/topbar.
- **Specs:** novo RF022 em `documents/talecraft.md` e capability `settings`.
- **Fora do escopo:** escala apenas do texto via rem, preferências de densidade,
  idioma ou atalhos de teclado.
