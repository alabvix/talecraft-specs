## 1. Grade de variantes

- [x] 1.1 Trocar o listbox de Variante por uma grade de quatro imagens.
- [x] 1.2 Destacar a variante atual e atualizar o desenho do tipo selecionado.
- [x] 1.3 Manter a troca de tipo recalculando as variantes.
- [x] 1.4 Estilizar a grade nos três temas.

## 2. Sistema Estelar

- [x] 2.1 Criar o tipo interno **Sistema Estelar** e aceitá-lo no domínio.
- [x] 2.2 Criar a migração v29 e o backfill dos mapas legados.
- [x] 2.3 Criar o sistema ao criar um mapa de Sistema Planetário pela UI.
- [x] 2.4 Ancorar o mapa no sistema e usá-lo como pai dos corpos.
- [x] 2.5 Reparentar corpos arrastados para o mapa.
- [x] 2.6 Mostrar o sistema na árvore com ícone próprio e tipo somente leitura.
- [x] 2.7 Exibir **Sistema** no card e no PDF quando a escala for Sistema
  Planetário.

## 3. Verificação

- [x] 3.1 Cobrir migração v29 e tipo interno com testes Rust.
- [x] 3.2 Atualizar `verificar-rf025.mjs` para variantes em imagem, hierarquia e
  criação de mapa pela UI.
- [x] 3.3 Rodar `npm run verificar:rust`, `npm run build`, `verificar-rf025`,
  RF019 e RF018.
- [x] 3.4 Rodar `openspec validate --all` e arquivar o change.
