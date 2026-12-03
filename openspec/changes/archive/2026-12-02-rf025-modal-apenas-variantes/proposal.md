## Why

O tipo do corpo celeste já é escolhido fora da modal — pelo desenho clicado na
paleta ou pelo corpo existente. Repetir a escolha de Tipo dentro da modal
polui a tela e permite trocar o tipo sem necessidade. O escritor deve apenas
escolher a variante visual.

## What Changes

- Remover a grade de seleção de **Tipo** da modal do corpo celeste.
- Abrir a modal já com o tipo definido pelo item da paleta ou pelo corpo
  editado, mostrando o tipo apenas como contexto.
- Manter a **grade visual com as quatro imagens de variante** como única
  seleção de aparência.
- Localidades comuns continuam com o listbox de 49 tipos.
- Corrigir a adição do corpo/variante ao mapa: o corpo é inserido usando os
  dados salvos pela modal, sem depender da recarga da lista, e o Salvar do mapa
  usa o documento mais recente.
- Não abrir a modal de alterações pendentes ao apenas selecionar o corpo ou a
  variante.

## Capabilities

### New Capabilities

Nenhuma.

### Modified Capabilities

- `world-library`: modal do corpo celeste sem seleção de Tipo e com variantes
  em imagens.

## Impact

- **Front-end:** `ModalEntradaMundo.jsx`, `MapaEditor.jsx` e `mapas.css`.
- **Sem banco, sem migração e sem comando novo.**
- **Testes:** `verificar-rf025` passa a validar que o tipo é fixo, que a grade
  de variantes aparece, que a variante é salva no mapa e que não há diálogo de
  pendências ao selecionar.
- **Fora do escopo:** alterar o tipo de um corpo existente, mudar o listbox das
  Localidades comuns e criar novas variantes.

## Fora do escopo

- Grade de tipos no cadastro de Localidade comum.
- Troca de tipo de um corpo já criado.
- Novas variantes além das quatro fixas.
