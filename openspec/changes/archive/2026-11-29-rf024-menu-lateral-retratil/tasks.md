## 1. Estado e persistência

- [x] 1.1 Criar `src/menuLateral.js` com leitura/gravação em `localStorage`.
- [x] 1.2 Guardar o estado no `App` e alternar com gravação.
- [x] 1.3 Passar o estado e a alternância para a casca do livro.

## 2. Botão e modo recolhido

- [x] 2.1 Adicionar o botão **Recolher/Expandir menu** às duas sidebars.
- [x] 2.2 Criar os ícones `menu-recolher` e `menu-expandir`.
- [x] 2.3 Aplicar `app--menu-retraido` nas duas cascas.
- [x] 2.4 Estilizar a faixa de 72 px, divisórias, tooltips e marca/faixa.
- [x] 2.5 Manter `aria-label`, `aria-expanded` e `title` nos itens e no botão.

## 3. Verificação

- [x] 3.1 Criar `scripts/verificar-rf024.mjs`.
- [x] 3.2 Cobrir recolher, expandir, persistência, modo livro e estado compartilhado.
- [x] 3.3 Cobrir a ausência da guarda do RF020 ao alternar.
- [x] 3.4 Rodar `npm run build`, `verificar-rf024`, `verificar-rf002`,
  `verificar-rf011` e `verificar-rf020`.
- [x] 3.5 Rodar `openspec validate --all`.
