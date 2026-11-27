## Why

As páginas do TaleCraft têm formulários independentes e a navegação é feita por
estado React, sem rota que dispare um aviso nativo. Hoje, trocar de seção, de
livro, de capítulo ou fechar um modal pode descartar edições em silêncio; algumas
telas só detectam pendência para exportar PDF. O escritor precisa de uma guarda
única, visível e consistente em todo o aplicativo.

## What Changes

- Um provedor global registra as fontes de **alterações pendentes** e mostra o
  selo **Alterações não salvas** enquanto houver qualquer uma.
- Toda ação que descartaria uma fonte pendente abre uma modal com **Continuar
  editando** e **Sair sem salvar**, sem salvamento automático.
- A guarda cobre navegação entre páginas, troca de livro, seleção de outro
  capítulo/personagem do elenco, saída do editor de mapa, fechamento de modais,
  recarga do WebView e fechamento da janela Tauri.
- Registros novos (livro, personagem, mundo, entrada, facção, mapa ou seleção)
  contam como pendentes assim que o formulário fica diferente do estado vazio.
- A comparação é feita por grupo, para que trocar de aba dentro do mesmo
  formulário não gere aviso indevido.
- Nenhuma migração ou mudança de domínio Rust; a capability ganha permissões de
  fechamento/destruição da janela.

## Capabilities

### New Capabilities

- `unsaved-changes`: guarda global de alterações pendentes, selo, modal de
  confirmação e interceptação de recarga/fechamento.

### Modified Capabilities

Nenhuma.

## Impact

- **App:** novo `src/alteracoesPendentes.jsx`, `src/comparacao.js` e
  `src/alteracoes.css`; alterações em `App.jsx`, `TelaLivro.jsx`, editores de
  livro/personagem/mundo/capítulo/vínculo/mapa e modais de cadastro/seleção.
- **Tauri:** `src-tauri/capabilities/default.json` com
  `core:window:allow-close` e `core:window:allow-destroy`.
- **Verificação:** novo `scripts/verificar-rf020.mjs`; ajustes de guarda nos
  verificadores RF007, RF011, RF014, RF017, RF018 e RF019.
- **Specs:** `documents/talecraft.md` (RF020) e nova capability
  `unsaved-changes`.
- **Fora do escopo:** salvar automaticamente, exportar/descartar em lote e
  alterar as regras de negócio dos domínios.
