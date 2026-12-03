## Why

O primeiro teste do Sistema Planetário mostrou dois pontos de uso: nomes longos
de localidades eram cortados com reticências no mapa, e cada tipo de corpo
celeste tinha um único desenho. O escritor precisa ler o nome inteiro e escolher
entre aparências fixas — por exemplo, um planeta com anéis ou uma estrela azul.

## What Changes

- Nomes de localidades no mapa passam a aparecer **por completo**: quebram em
  linhas e a fonte diminui quando necessário, sem reticências. Vale para corpos
  celestes, marcadores comuns e cômodos de Prédio/Casa.
- Cada um dos dez tipos de corpo celeste ganha **quatro variantes fixas** de
  desenho, com cores e formas próprias (planetas com anéis, estrelas coloridas,
  luas geladas, buracos negros com jatos etc.).
- A modal da Localidade ganha o seletor **Variante do desenho**, com as quatro
  opções do tipo; trocar o Tipo recalcula as opções.
- A variante é gravada em `localidade.variante` (migração **v28**) e aparece no
  mapa, na paleta, na árvore, no livro e no PDF.
- O domínio valida a variante contra a lista fixa do tipo.

## Capabilities

### New Capabilities

Nenhuma.

### Modified Capabilities

- `world-library`: nome completo e variantes no Sistema Planetário.
- `world-entries`: campo de variante na Localidade.
- `database-foundation`: migração v28 da coluna `variante`.

## Impact

- **Banco:** v28 aditiva, `ALTER TABLE localidade ADD COLUMN variante` e
  normalização dos corpos existentes para a primeira variante do tipo.
- **Back-end:** `banco.rs`, `entradas_mundo.rs`, `mapa.rs` e `erro.rs`.
- **Front-end:** `CorpoCeleste.jsx`, `MapaCanvas.jsx`,
  `ModalEntradaMundo.jsx`, `MapaEditor.jsx`, `IconeLocalidade.jsx`,
  `ArvoreLocalidades.jsx` e `entradasMundo.js`.
- **Testes:** novos testes Rust de variante e migração v28; `verificar-rf025`
  ganha nome completo e variantes; regressão RF019, RF018 e RF020.
- **Fora do escopo:** upload de desenhos, animação, variantes por mapa ou
  variantes além das quatro fixas.

## Fora do escopo

- Criar uma biblioteca de imagens editável pelo usuário.
- Variantes diferentes para o mesmo corpo em mapas diferentes.
