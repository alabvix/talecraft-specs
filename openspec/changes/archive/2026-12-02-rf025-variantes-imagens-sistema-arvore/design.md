## Context

O Sistema Planetário já tem dez tipos, quatro variantes e a âncora opcional do
mapa. A árvore mostra Localidades com pai e filhos. A forma mais econômica de
criar a hierarquia é transformar o próprio sistema em uma Localidade interna e
usar a âncora existente do mapa para apontar para ele.

## Goals / Non-Goals

**Goals**

- Escolher a variante clicando na imagem.
- Criar um nó **Sistema Estelar** por mapa de Sistema Planetário.
- Deixar os corpos como filhos desse nó.
- Permitir vários sistemas no mesmo mundo.
- Migrar mapas legados sem perder corpos.

**Non-Goals**

- Selecionar um sistema existente ao criar outro mapa pela UI.
- Excluir o sistema ao excluir o mapa.
- Mover o sistema para outro pai.

## Decisions

### D1 — Grade de variantes

No corpo celeste, `variantesDisponiveis` vira uma grade de botões
`data-variante-corpo`, com o desenho de cada variante. O item atual usa
`is-selected` e `aria-pressed`; o clique chama `alterar("variante", id)`. O
listbox de variante some. O desenho do tipo selecionado usa a variante atual.

### D2 — Sistema Estelar como Localidade interna

Novo tipo interno `Sistema Estelar` em `banco.rs`, aceito por
`salvar_entrada_mundo`, mas fora de `TIPOS_LOCALIDADE` e da lista de corpos da
paleta. Ele aparece na árvore com um ícone próprio e não pode ser posicionado no
mapa.

### D3 — Âncora do mapa é o sistema

O mapa de Sistema Planetário usa `ancora_localidade_id` para apontar para o nó
**Sistema Estelar**. O editor já usa a âncora como `paiPadraoId`, então os
corpos criados pelo mapa nascem dentro do sistema. A modal esconde a âncora
genérica nessa escala e mostra **Sistema Estelar**.

### D4 — Criação pela UI

Ao criar um mapa de Sistema Planetário, `TelaMapasMundo` cria a Localidade
**Sistema Estelar** com o nome informado (ou o nome do mapa), filha da raiz, e
salva o mapa com a âncora nela. Na edição, o sistema é exibido em leitura; o
nome é alterado na aba Localidades. Um segundo mapa cria outro sistema, o que
permite vários sistemas no mundo.

### D5 — Reparentar ao entrar no mapa

`MapaEditor` já recebe a âncora. Ao adicionar uma localidade ao mapa, se o pai
atual não for o sistema, ele busca a entrada completa e regrava `pai_id` com o
sistema antes de posicionar. Assim, corpos arrastados de outro ponto da árvore
também ficam filhos do sistema.

### D6 — Migração v29

A v29 recria `localidade` para incluir **Sistema Estelar**. Para cada mapa de
Sistema Planetário sem um sistema como âncora, cria um nó com o nome do mapa,
filho da raiz, aponta a âncora do mapa para ele e reparenta os corpos daquele
mapa. Um mapa com mais de um corpo mantém todos no mesmo sistema. A migração
usa uma tabela temporária com os ids gerados para não depender do nome do mapa.

### D7 — Sem comando novo

Tudo usa `salvar_entrada_mundo`, `salvar_mapa`, `obter_mapa` e
`listar_localidades_mundo`. O banco apenas ganha a migração v29.

## Risks / Trade-offs

- **Modal mais alta:** tipo e variante em grades ocupam mais espaço; o corpo da
  modal tem rolagem.
- **Sistema vazio:** excluir o mapa não exclui o sistema; os corpos continuam no
  mundo.
- **Reparentar exige leitura completa:** `MapaEditor` busca a Localidade antes
  de mudar o pai para não apagar descrição ou história.
- **Mapas legados:** a migração usa ids explícitos em uma tabela temporária para
  associar cada mapa ao seu sistema sem ambiguidade.

## Migration Plan

1. Recriar `localidade` com o tipo **Sistema Estelar**.
2. Criar um sistema por mapa legado, filho da raiz.
3. Apontar a âncora do mapa e reparentar os corpos.
4. Rollback: restaurar o backup anterior à v29.

## Open Questions

Nenhuma.
