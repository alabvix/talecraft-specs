## Context

A modal `ModalEntradaMundo` é compartilhada por todas as Localidades e já
diferencia o corpo celeste pelo tipo interno. O `CorpoCeleste` desenha os dez
tipos e as quatro variantes. A mudança é de interface: substituir o listbox
apenas no contexto de corpo celeste, mantendo o restante da modal.

## Goals / Non-Goals

**Goals**

- Escolher o tipo clicando no desenho.
- Destacar o tipo atual, inclusive ao abrir por um corpo existente ou pela
  paleta.
- Manter o listbox para Localidades comuns.
- Recalcular as variantes ao trocar o Tipo.

**Non-Goals**

- Mudar o cadastro comum de Localidades.
- Criar novas variantes ou upload de imagens.
- Alterar o banco ou os comandos.

## Decisions

### D1 — Grade condicionada ao tipo interno

A modal calcula `variantesCorpo(form.tipo)`. Quando a lista não está vazia, o
Tipo é interno e a grade visual substitui o listbox. Quando está vazia, o
listbox de 49 tipos + **Não definido** continua igual.

### D2 — Item selecionado pelo estado do formulário

Cada botão da grade usa `data-tipo-corpo`, `aria-pressed` e a classe
`is-selected` quando `form.tipo` bate. Abrir a modal pela paleta já chega com
`tipoInicial`; abrir por um corpo existente carrega o tipo do banco. Nos dois
casos o item correspondente fica destacado.

### D3 — Desenho da variante atual

No item selecionado, a grade usa `form.variante` se ela for válida para o tipo;
nos demais, usa a primeira variante. Assim o desenho do tipo ativo reflete a
aparência atual do corpo.

### D4 — Troca de tipo reutiliza a regra existente

O clique chama `alterarTipoLocalidade`, que já recalcula a variante: mantém a
atual se existir no novo tipo e escolhe a primeira caso contrário.

### D5 — Acessibilidade e layout

A grade é um `role="group"` com botões `type="button"`, `aria-pressed`, `title`
e rótulo visível. Em cinco colunas, os dez tipos ocupam duas linhas na modal.
A borda usa o token `--accent-world`, respeitando os três temas.

## Risks / Trade-offs

- **Modal mais alta:** duas linhas de desenhos ocupam mais espaço que o select;
  o corpo da modal já tem rolagem.
- **Abertura por corpo antigo:** se a variante ainda estiver vazia, a grade cai
  na primeira variante e a modal normaliza na leitura.
- **Testes antigos:** RF025 deixa de usar `#entrada-localidade-tipo` no corpo
  celeste; a verificação passa a consultar `data-tipo-corpo`.

## Migration Plan

Sem migração. Rollback é restaurar o bloco do listbox no corpo celeste.

## Open Questions

Nenhuma.
