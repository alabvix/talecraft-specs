## Context

A topbar é o único elemento presente tanto na casca raiz quanto na casca do
livro. A tipografia usa 194 declarações de `font-size` em pixels, sem `rem`, então
mudar o `font-size` do root não escala o aplicativo. O requisito pede um ajuste
global de conforto visual.

## Goals / Non-Goals

**Goals**

- Ajuste global em cinco níveis, acessível de qualquer página.
- Aplicação imediata e persistente.
- Reutilizar a topbar e o design system.
- Não afetar PDFs.
- Não criar estado de rascunho.

**Non-Goals**

- Escala apenas da tipografia via refatoração para rem.
- Preferências de densidade, idioma ou atalhos.
- Alterar banco, domínio ou comandos Rust.

## Decisions

### D1 — Zoom nativo do WebView

`getCurrentWebview().setZoom(fator)` escala a interface inteira de forma
uniforme, sem converter as 194 declarações de `font-size` para `rem`. A
permissão `core:webview:allow-set-webview-zoom` é adicionada à capability.

### D2 — Provider global

`ProvedorConfiguracoes` em `src/configuracoes.jsx` mantém a escala, abre/fecha a
modal e aplica o zoom. Fica no `main.jsx` envolvendo o `App`, então a topbar de
qualquer casca acessa o mesmo estado.

### D3 — Persistência local

A escala fica em `localStorage` com a chave `talecraft.escalaLeitura`. Valores
inválidos caem em `100`. O sufixo `data-escala-leitura` no `<html>` expõe o
estado para estilos e testes.

### D4 — Documentos fora da escala

`emJanelaDeDocumento()` detecta `#ficha=` e `#mundo=` e não chama `setZoom`
nesses WebViews. A ficha e o documento do mundo continuam com o tamanho de
impressão normal.

### D5 — Sem guarda de rascunho

A escolha é aplicada e gravada na hora; fechar a modal não perde nada e não
aciona o RF020. A modal fecha por botão, `Esc` e clique no fundo.

### D6 — Topbar responsiva

O botão usa engrenagem + rótulo. Abaixo de 1450 px de viewport CSS, os rótulos
de **Configurações** e **Tema** são ocultados, mantendo os ícones acessíveis.
Isso cobre o viewport efetivo em 140% (1920/1.4 ≈ 1371 px).

## Risks / Trade-offs

- **Zoom inteiro em vez de só texto** → decisão aprovada; evita refatoração de
  194 fontes e preserva alturas fixas.
- **Permissão nova** → exige recompilar o binário Tauri.
- **Topbar em 140%** → labels compactados; E2E mede os limites.
- **WebView sem suporte a zoom** → a preferência fica salva e o app segue em
  100%; o erro é silencioso para não travar preferências.

## Migration Plan

Sem migração. Rollback é remover o provider e o botão; nenhum dado de domínio é
alterado.

## Open Questions

Nenhuma no fechamento.
