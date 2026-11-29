## Why

O editor da aba **Escrita** usava `min-height` e largura fixa: a página crescia
e encolhia conforme o texto digitado, em vez de preencher a área da aba. Os
quatro botões de alinhamento também usavam símbolos de texto, com desenhos
ambíguos.

## What Changes

- A página do editor passa a preencher **toda a largura da aba** e a ter uma
  **altura estável** baseada na janela, com rolagem interna do texto.
- Em **tela cheia**, o miolo do editor preenche a janela, mantendo toolbar e
  rodapé visíveis.
- Os alinhamentos **esquerdo**, **centralizado**, **direito** e **justificado**
  passam a usar ícones SVG próprios, no padrão dos demais ícones do app.

## Capabilities

### New Capabilities

Nenhuma.

### Modified Capabilities

- `chapter-writing`: nova exigência de área de escrita estável e ícones de
  alinhamento.

## Impact

- **Front-end:** `EditorCapitulo.jsx`, `Icone.jsx` e `livros.css`.
- **Testes:** `verificar-rf023.mjs` ganha a medição de largura/altura, a
  verificação dos quatro ícones e a rolagem interna com texto longo.
- **Sem banco, sem comando e sem migração.**
- **Fora do escopo:** alterar a toolbar de formatação, adicionar novos comandos
  de alinhamento ou mudar o formato de armazenamento.
