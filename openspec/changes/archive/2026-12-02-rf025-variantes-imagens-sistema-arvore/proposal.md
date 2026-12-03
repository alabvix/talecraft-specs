## Why

A variante ainda era escolhida num listbox, embora cada opção já tivesse um
desenho. Ao mesmo tempo, o Sistema Planetário não existia como nó na árvore: os
corpos ficavam diretamente sob o mundo. O escritor precisa ver as imagens das
variantes para escolher e organizar um mundo com vários sistemas estelares.

## What Changes

- A **Variante do desenho** passa de listbox para uma **grade de quatro imagens
  clicáveis**, com a variante atual destacada.
- A modal do mapa de Sistema Planetário ganha o campo **Sistema Estelar**.
- Ao criar o mapa, cria-se uma Localidade interna **Sistema Estelar**, filha da
  raiz do mundo; o mapa é ancorado nela.
- Os corpos celestes do mapa passam a ser filhos do Sistema Estelar. Corpos
  arrastados de outro lugar da árvore são reparentados ao entrar no mapa.
- Um mundo pode ter vários sistemas estelares, cada um com o seu mapa.
- A migração **v29** cria o nó de sistema para mapas legados e reparenta os
  corpos.

## Capabilities

### New Capabilities

Nenhuma.

### Modified Capabilities

- `world-library`: grade de variantes e Sistema Estelar na árvore.
- `world-entries`: tipo interno **Sistema Estelar** como nó do mundo.
- `database-foundation`: migração v29 do Sistema Estelar.

## Impact

- **Banco:** v29 recria `localidade` para aceitar **Sistema Estelar**, cria os
  sistemas dos mapas legados, aponta as âncoras e reparenta os corpos.
- **Back-end:** `banco.rs`, `migracoes.rs` e `entradas_mundo.rs`.
- **Front-end:** `ModalEntradaMundo.jsx`, `ModalMapa.jsx`,
  `TelaMapasMundo.jsx`, `MapaEditor.jsx`, `IconeLocalidade.jsx`,
  `DocumentoMundo.jsx` e `mapas.css`.
- **Testes:** migração v29, tipo interno, árvore, criação de mapa pela UI e
  grade de variantes.
- **Fora do escopo:** excluir sistema estelar junto com o mapa, mover o sistema
  para fora da raiz e escolher um sistema existente no mapa.

## Fora do escopo

- Vários mapas apontando para o mesmo Sistema Estelar pela UI.
- Exclusão automática do nó de sistema ao excluir o mapa.
- Variantes além das quatro fixas.
