## 1. Banco e domínio

- [x] 1.1 Criar a migração v27 recriando `localidade` e `mapa`.
- [x] 1.2 Acrescentar `TIPOS_CORPO_CELESTE` e manter o seletor comum com 49 tipos.
- [x] 1.3 Aceitar os tipos internos em `salvar_entrada_mundo`.
- [x] 1.4 Acrescentar a escala, a lista por escala e os limites de tamanho em `mapa.rs`.
- [x] 1.5 Validar corpo quadrado, limites e plano inteiro em `validar_corpo`.
- [x] 1.6 Cobrir migração, escala, tipo e tamanho com testes Rust.

## 2. Desenhos e fundo

- [x] 2.1 Criar `CorpoCeleste.jsx` com os dez desenhos.
- [x] 2.2 Criar `FundoSistemaPlanetario.jsx` com estrelas e órbitas.
- [x] 2.3 Usar o desenho na árvore via `IconeLocalidade`.
- [x] 2.4 Estilizar fundo, órbitas, corpos, nomes e alças em `mapas.css`.

## 3. Editor e modal

- [x] 3.1 Renderizar o fundo e os corpos no `MapaCanvas`.
- [x] 3.2 Redimensionar proporcionalmente pelas quatro alças de canto.
- [x] 3.3 Criar a paleta dos dez tipos no `MapaEditor`.
- [x] 3.4 Criar o corpo pela paleta e posicioná-lo no centro da visão.
- [x] 3.5 Abrir a edição por duplo clique e pelo painel.
- [x] 3.6 Acrescentar Nome, Tipo e Tamanho à modal de Localidade.
- [x] 3.7 Esconder o seletor de Fundo no Sistema Planetário.
- [x] 3.8 Manter Polígono, Ligação, undo/redo, pan/zoom e Salvar.

## 4. Livro e PDF

- [x] 4.1 Reutilizar o `MapaCanvas` na aba Mapas do livro.
- [x] 4.2 Reutilizar o `MapaCanvas` no Documento do Mundo/PDF.
- [x] 4.3 Manter o fundo escuro na impressão com `print-color-adjust`.

## 5. Verificação

- [x] 5.1 Criar `scripts/verificar-rf025.mjs`.
- [x] 5.2 Atualizar `verificar-rf019.mjs` para seis escalas.
- [x] 5.3 Rodar `npm run verificar:rust`, `npm run build`, `verificar-rf025` e a regressão.
- [x] 5.4 Rodar `openspec validate --all` e arquivar o change.
