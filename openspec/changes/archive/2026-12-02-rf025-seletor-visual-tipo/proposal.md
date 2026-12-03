## Why

Na modal de Localidade do corpo celeste, o Tipo ainda era escolhido num listbox
comum. Como cada tipo tem um desenho próprio, a escolha fica mais direta e
visual quando o escritor vê os dez desenhos e clica no desejado. Também é
preciso deixar claro qual tipo está ativo ao abrir a modal por um corpo do mapa
ou por um item da paleta.

## What Changes

- A modal de Localidade do corpo celeste troca o listbox de Tipo por uma **grade
  visual** com os dez desenhos.
- O item do tipo atual fica destacado com borda e `aria-pressed`.
- Abrir a modal por um corpo do mapa (duplo clique) ou por um item da paleta
  mostra o tipo correspondente já selecionado.
- Clicar em outro desenho troca o Tipo e recalcula as variantes.
- Localidades comuns continuam com o listbox de 49 tipos.
- A grade mostra o desenho da variante atual no tipo selecionado e o desenho
  padrão nos demais.

## Capabilities

### New Capabilities

Nenhuma.

### Modified Capabilities

- `world-library`: seleção visual do tipo na modal do Sistema Planetário.

## Impact

- **Front-end:** `ModalEntradaMundo.jsx`, `CorpoCeleste.jsx` e `mapas.css`.
- **Sem banco, sem comando e sem migração.**
- **Testes:** `verificar-rf025` passa a verificar a grade, o item selecionado e a
  abertura sobre um tipo; RF018 continua cobrindo o listbox comum.
- **Fora do escopo:** grade visual no cadastro de Localidade comum, upload de
  imagens e variantes além das quatro fixas.

## Fora do escopo

- Alterar o seletor de Tipo das Localidades comuns.
- Criar uma tela separada de escolha de tipo.
