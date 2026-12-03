## Why

Os Mapas do Mundo (RF019) cobrem escalas geográficas — Mundo, Região, Cidade,
Bairro e Prédio/Casa —, mas não representam um **sistema planetário**. Ficção
científica precisa posicionar estrela, planetas, luas, asteroides, estações e
anomalias num plano espacial, com desenhos próprios e tamanhos ajustáveis.

## What Changes

- Nova escala **Sistema Planetário** nos Mapas do Mundo, com fundo estelar fixo e
  escuro, campo de estrelas e órbitas concêntricas em verde-limão/branco.
- Dez tipos internos de corpo celeste: **Estrela**, **Planeta Habitável**,
  **Planeta Inóspito**, **Lua**, **Asteroide**, **Agrupamento de Asteroides**,
  **Estação Espacial**, **Anomalia Cósmica**, **Buraco Negro** e **Nuvem de
  Poeira**.
- Cada tipo ganha um desenho SVG próprio, reutilizado no mapa, na paleta, na
  árvore de Localidades e no PDF.
- Corpos celestes são gravados como **Localidades** e aparecem na árvore, mas os
  seus tipos ficam fora do seletor comum do RF018.
- Paleta com os dez desenhos e modal de criação/edição com Nome, Tipo e Tamanho.
- Redimensionamento proporcional por alças de canto e campo de tamanho.
- O editor mantém Polígono, Ligação, apagar, desfazer/refazer, pan/zoom e Salvar.
- Leitura na aba Mapas do livro e no Documento do Mundo/PDF.

## Capabilities

### New Capabilities

Nenhuma.

### Modified Capabilities

- `world-library`: nova escala, paleta, fundo, desenhos e redimensionamento.
- `world-entries`: tipos internos de Localidade aceitos e fora do seletor comum.
- `book-workspace`: Mapas do livro renderiza o Sistema Planetário.
- `world-sheet-export`: Documento do Mundo desenha o Sistema Planetário.
- `database-foundation`: migração v27 dos `CHECK`s de `localidade` e `mapa`.

## Impact

- **Banco:** migração **v27** recria `localidade` e `mapa` para ampliar os
  `CHECK`s; preserva ids, raiz, hierarquia, mapas, âncoras e filhos.
- **Back-end:** `banco.rs`, `mapa.rs`, `entradas_mundo.rs` e `erro.rs`. Nenhum
  comando Tauri novo; posição e tamanho continuam em `mapa_localidade`.
- **Front-end:** `CorpoCeleste.jsx`, `FundoSistemaPlanetario.jsx`,
  `MapaCanvas.jsx`, `MapaEditor.jsx`, `ModalMapa.jsx`,
  `ModalEntradaMundo.jsx`, `IconeLocalidade.jsx` e `mapas.css`.
- **Testes:** testes Rust de migração, escala, tipos e tamanho; novo
  `scripts/verificar-rf025.mjs`; regressão RF019, RF018, RF017, RF007 e RF011.
- **Fora do escopo:** encaixe automático dos corpos nas órbitas, simulação
  orbital, edição dos corpos no livro/PDF e biblioteca de imagens alternativa.

## Fora do escopo

- Fazer o corpo orbitar ou animar o mapa.
- Criar tabela ou comando dedicado para corpos celestes.
- Alterar as cinco escalas existentes do RF019.
