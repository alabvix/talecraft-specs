## Why

O mapa de **Sistema Planetário** tinha um único fundo estelar escuro, sem
alternativa para impressão ou para quem prefere um plano claro. O escritor
precisa escolher entre o espaço escuro atual e um fundo branco de papel, sem
perder os desenhos, as órbitas e a leitura dos nomes.

## What Changes

- O Sistema Planetário passa a aceitar dois fundos próprios: **Negro** (padrão,
  o atual) e **Branco** (papel claro).
- A modal de mapa mostra **Negro**/**Branco** para Sistema Planetário e mantém
  os cinco fundos das demais escalas; Cidade, Bairro e Prédio/Casa continuam sem
  o campo.
- O editor troca o selo **Órbitas** por um seletor de **Fundo** no cabeçalho; a
  escolha entra no desfazer/refazer e no auto-save.
- `MapaCanvas`, `FundoSistemaPlanetario` e o CSS ganham a variante clara:
  `#ffffff`, estrelas/órbitas em contraste escuro, nomes escuros com contorno
  branco e alças brancas com borda verde.
- A migração **v30** amplia o `CHECK` de `mapa.fundo` para os sete valores e
  normaliza mapas de Sistema Planetário antigos para `negro`.
- O livro e o PDF reutilizam o mesmo `MapaCanvas`, então herdam o fundo salvo.

## Capabilities

### New Capabilities

Nenhuma.

### Modified Capabilities

- `world-library`: fundos **Negro**/**Branco** no Sistema Planetário, na modal e
  no cabeçalho do editor.
- `database-foundation`: migração **v30** para o `CHECK` de fundo.
- `world-sheet-export`: seção **Mapas** respeita o fundo escolhido.

## Impact

- **Front-end:** `ModalMapa.jsx`, `MapaEditor.jsx`, `MapaCanvas.jsx`,
  `FundoSistemaPlanetario.jsx` e `mapas.css`.
- **Back-end:** `mapa.rs` (`FUNDOS_SISTEMA_PLANETARIO`, validação por escala e
  `fundosSistema`) e `banco/migracoes.rs` (v30).
- **Banco:** migração **v30**; nenhuma tabela nova e nenhum comando novo.
- **Testes:** migração v29 → v30, validação por escala, `verificar-rf025`,
  `verificar-rf019`, regressão RF020, `npm run verificar:rust` e
  `npm run build`.

## Fora do escopo

- Fundos livres, imagens de fundo ou cor personalizada no Sistema Planetário.
- Mudança do fundo padrão das demais escalas.
- Alterar a cadência do auto-save ou o formato do PDF.
