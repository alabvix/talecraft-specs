## Context

O `MapaEditor` reúne o painel esquerdo de localidades, o canvas e o painel
direito de **Propriedades**. A Localidade já tem `descricao`, mas o documento do
mapa não a transportava. O salvamento é explícito e usa `docRef.current` após o
ajuste anterior de inserção imediata. A modal de Localidade mostra
**Nova/Editar + singular**, sem o tipo.

## Goals / Non-Goals

**Goals**

- Título da modal com o tipo atual.
- Descrição somente leitura em todas as escalas, ocupando o espaço restante.
- Auto-save fixo de 10 s quando houver pendência.
- Nenhuma migração e nenhum comando novo.

**Non-Goals**

- Editar a descrição pelo mapa.
- Auto-save da modal.
- Alterar o intervalo ou exibir um aviso de auto-save.

## Decisions

### D1 — Título derivado do formulário

`ModalEntradaMundo` calcula `tituloTipo`: para Localidade, usa `form.tipo`
quando diferente de **Não definido**; senão, o singular. O título e o
`aria-label` usam `Nova/Editar + tituloTipo`. Isso cobre **Nova Lua**, **Editar
Sistema Estelar** e **Editar Cidade**.

### D2 — Descrição no documento do mapa

`LocalidadeNoMapa` e `LocalidadeArvore` ganham `descricao` de leitura, vindos de
`localidade.descricao`. `adicionarLocalidade`, `concluirNovaLocalidade` e
`concluirEdicaoLocalidade` mantêm o campo no item do mapa. Sem migration.

### D3 — Layout do painel direito

O painel direito vira `.mapaeditor__lateral`, uma coluna flex com
**Propriedades** e **Descrição**. O grid fica `align-items: stretch`; a
descrição usa `flex: 1`, `min-height: 0` e corpo com `overflow: auto`,
`white-space: pre-wrap`. Propriedades tem altura natural e rolagem própria.
Sem texto, ou com forma/porta/ligação/nada selecionado, o corpo mostra
`[descrição]` com classe `is-vazio`.

### D4 — Auto-save por intervalo

`MapaEditor` mantém um `setInterval` de 10 s. A cada tique:
- ignora se `salvandoRef` estiver ativo;
- ignora se o documento não tiver id;
- compara o documento atual com `salvoJsonRef`;
- se houver diferença, chama `salvar({ automatico: true })`.

O salvamento automático usa `salvarMapa(docRef.current)`, atualiza
`salvoJson`/`salvoJsonRef`, mas não mostra **Mapa salvo.**, não recarrega a
lista nem chama `aoAlterar`. O manual mantém o comportamento atual. O timer é
limpo ao desmontar.

### D5 — Guarda de alterações

O auto-save apenas limpa a pendência quando conclui. Se falhar, o erro aparece
e o próximo tique tenta de novo. O fluxo de navegação continua usando a guarda
do RF020; os testes de mapa do RF020 agem antes dos 10 s.

## Risks / Trade-offs

- **Salvar durante um arraste:** pode gravar uma posição intermediária; o
  próximo tique salva a final. Aceitável.
- **Descrição grande:** o quadro rola e não altera a altura da coluna.
- **Painel direito estreito:** em telas menores o painel de propriedades pode
  rolar; a descrição mantém `min-height: 140px`.
- **Auto-save e rede/erro:** a pendência permanece e o selo continua visível.

## Migration Plan

Sem migração. Rollback remove o campo de leitura e o intervalo.

## Open Questions

Nenhuma.
