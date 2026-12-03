## Context

A modal de Localidade é compartilhada por Localidades comuns e corpos
celestes. Nos corpos, `variantesCorpo(form.tipo)` identifica o tipo interno. A
paleta do mapa já abre a modal com `tipoInicial`; a edição carrega o tipo do
banco. O corpo é incluído no mapa por `concluirNovaLocalidade`, que antes
esperava `listar_localidades_mundo` e podia perder a corrida com o Salvar.

## Goals / Non-Goals

**Goals**

- Mostrar apenas as variantes em imagem na modal do corpo.
- Abrir com o tipo correto e sem controle de troca de tipo.
- Adicionar o corpo/variante ao mapa imediatamente ao salvar.
- Evitar o diálogo de pendências por uma simples seleção.

**Non-Goals**

- Mudar o cadastro de Localidade comum.
- Permitir trocar o tipo de um corpo.
- Alterar o banco.

## Decisions

### D1 — Tipo somente leitura no corpo

Quando `variantesCorpo(form.tipo)` não está vazio, a modal não renderiza a grade
de tipos. Mostra apenas uma linha de contexto `Tipo: X` com
`data-tipo-corpo-atual` para os testes e a grade de variantes. O tipo veio de
`tipoInicial` (paleta) ou do corpo editado.

### D2 — Variantes como única seleção

A grade `.localidadevariantes` tem quatro botões `data-variante-corpo`, com o
desenho de cada variante, `is-selected` e `aria-pressed`. Clicar troca
`form.variante`; a variante atual é a única seleção visual.

### D3 — Inserção imediata no mapa

`ModalEntradaMundo` passa a entrada salva (nome, tipo, variante, imagem e pai)
para `aoSalvar`. `concluirNovaLocalidade` monta o item do mapa com esses dados e
chama `adicionarLocalidade` antes de qualquer recarga. A recarga da lista fica
em segundo plano. `concluirEdicaoLocalidade` também atualiza o item do mapa com
a entrada salva, sem esperar a lista.

### D4 — Salvar usa o documento mais recente

`MapaEditor.salvar` usa `docRef.current` em vez do `documento` do último render,
para incluir um corpo recém-adicionado mesmo que o clique em Salvar aconteça
logo depois.

### D5 — Sem diálogo por seleção

A seleção de variante apenas marca o formulário como pendente (como qualquer
edição). Não chama `solicitarSaida` nem abre `.modal--pendencias`. O selo
global de alterações pendentes continua valendo, mas o teste garante que não há
diálogo bloqueante ao selecionar.

## Risks / Trade-offs

- **Nome/descrição/imagem:** continuam editáveis na modal; apenas o tipo fica
  fixo. Para trocar o tipo, o escritor cria outro corpo pela paleta.
- **Imagem da Localidade:** a entrada salva passa a carregar o caminho relativo
  associado, para o item do mapa já nascer com a imagem certa.
- **Mapa legado:** o corpo é posicionado antes do reparentamento; o
  reparentamento continua em segundo plano e não bloqueia o Salvar.

## Migration Plan

Sem migração. Rollback é restaurar o bloco da grade de tipos e a recarga
síncrona.

## Open Questions

Nenhuma.
