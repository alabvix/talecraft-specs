## Why

A modal de Localidade ainda não identificava o tipo no título, o editor de mapas
não mostrava a descrição da Localidade selecionada e o escritor precisava
lembrar de clicar em **Salvar** periodicamente. Também faltava uma proteção
contra perda de alterações quando o editor ficava aberto.

## What Changes

- Título da modal de Localidade com o tipo: **Nova Lua**, **Editar Lua**,
  **Editar Sistema Estelar**, **Nova Cidade** etc.
- Painel **Descrição** abaixo de **Propriedades** em todas as escalas de mapa,
  somente leitura, com placeholder **`[descrição]`** e rolagem para textos
  grandes.
- Salvamento automático do mapa **a cada 10 segundos** quando houver alterações
  pendentes, sem substituir o **Salvar** manual.
- O `LocalidadeNoMapa` e a árvore passam a transportar `descricao`; sem migração.

## Capabilities

### New Capabilities

Nenhuma.

### Modified Capabilities

- `world-library`: painel de descrição e auto-save no editor de mapas.
- `world-entries`: título da modal com o tipo.

## Impact

- **Front-end:** `ModalEntradaMundo.jsx`, `MapaEditor.jsx` e `mapas.css`.
- **Back-end:** `entradas_mundo.rs` e `mapa.rs` (campo de leitura `descricao`).
- **Sem banco, sem migração e sem comando novo.**
- **Testes:** Rust para a descrição no mapa; `verificar-rf025` para título,
  descrição, placeholder e auto-save; `verificar-rf019` para descrição em
  Prédio/Casa; regressão RF020.
- **Fora do escopo:** editar a descrição pelo mapa, auto-save do formulário de
  Localidade e alteração da cadência de 10 segundos.

## Fora do escopo

- Editar a descrição no painel do mapa.
- Auto-save da modal de Localidade antes do Salvar.
- Intervalo de auto-save configurável.
