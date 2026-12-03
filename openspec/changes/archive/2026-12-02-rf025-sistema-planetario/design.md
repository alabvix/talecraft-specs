## Context

O RF019 já entrega Mapas do Mundo com cinco escalas, painel de localidades,
editor SVG de 1000 × 700, formas, ligações, portas, pan/zoom, undo/redo e
salvamento transacional. A planta de Cidade/Bairro e a grade fixa de Prédio/Casa
provam que uma escala pode trocar o fundo e o desenho do marcador sem duplicar o
editor. O Sistema Planetário segue esse precedente.

## Goals / Non-Goals

**Goals**

- Acrescentar a escala **Sistema Planetário** sem quebrar as cinco existentes.
- Representar dez tipos de corpo celeste com desenhos próprios e tamanho
  ajustável.
- Reutilizar `Localidade`, `mapa_localidade` e os comandos existentes.
- Manter o editor completo e a leitura no livro/PDF.
- Preservar dados na migração.

**Non-Goals**

- Órbitas físicas, animação, snap automático ou simulação.
- Tabela/command dedicado a corpos celestes.
- Edição no livro ou no PDF.

## Decisions

### D1 — Nova escala, não novo editor

`TIPOS_MAPA` ganha **Sistema Planetário** e `tipos_da_escala` devolve os dez
tipos internos. O `MapaEditor`, o `MapaCanvas`, as formas, as ligações e o
salvamento continuam os mesmos. O fundo fixo é resolvido pela escala, como
Cidade/Bairro e Prédio/Casa já fazem.

### D2 — Corpos são Localidades internas

Os dez tipos são gravados em `localidade` e aparecem na árvore, mas não entram
em `TIPOS_LOCALIDADE` nem em `listar_tipos_localidade`. O seletor comum continua
com 49 tipos + **Não definido**; a paleta do mapa usa a lista interna.

### D3 — Migração v27

O SQLite não altera `CHECK` in-place. A v27 recria `localidade` (com os dez
tipos internos) e `mapa` (com a nova escala), copiando ids, raiz, hierarquia,
âncoras e filhos. As FKs ficam desligadas durante as migrações.

### D4 — Fundo fixo estelar

O canvas do Sistema Planetário ignora o campo `fundo` e desenha:

- retângulo escuro `#060a12`;
- campo de estrelas determinístico;
- sete círculos concêntricos em verde-limão/branco;
- centro na primeira **Estrela** do mapa, ou no centro do plano sem estrela.

O centro acompanha a estrela quando ela é movida. O fundo não recebe ponteiro.

### D5 — Desenhos SVG próprios

`CorpoCeleste.jsx` concentra os dez desenhos em `viewBox 0 0 100 100`, com cores
fixas (o fundo é escuro). O mesmo componente serve a paleta, o canvas, a árvore
(via `IconeLocalidade`) e o PDF. A imagem cadastrada da Localidade não substitui
o desenho no Sistema Planetário.

### D6 — Tamanho quadrado e proporcional

`mapa_localidade.largura`/`altura` guardam o tamanho. No Sistema Planetário os
dois valores são iguais, entre 40 e 400, e o quadrado precisa caber no plano. O
`MapaCanvas` usa quatro alças de canto e a função proporcional fixa o canto
oposto. O domínio valida de novo em `validar_corpo`.

### D7 — Paleta + modal

O painel esquerdo do Sistema Planetário troca o botão **Nova** pela paleta dos
dez desenhos. O clique abre `ModalEntradaMundo` com `tipoInicial`, `comTamanho`
e `tamanhoInicial`; ao salvar, a Localidade é criada por
`salvar_entrada_mundo` e entra no centro da visão. Duplo clique e **Abrir
localidade** reabrem a modal com o tamanho atual.

### D8 — Livro e PDF sem caminho novo

`MapaVisualizacao` e `DocumentoMundo` já usam `MapaCanvas`; o fundo e os corpos
aparecem automaticamente. No PDF, o fundo escuro usa
`print-color-adjust: exact`. Se a impressão não reproduzir o fundo, a variante
clara fica como ajuste futuro.

### D9 — Verificação

Testes Rust cobrem migração v27, lista fechada, tipo fora da escala, tamanho
inválido e persistência. O E2E `verificar-rf025.mjs` cobre a tela, a paleta, o
redimensionamento, a árvore e o documento do mundo. O RF019 passa a esperar seis
escalas.

## Risks / Trade-offs

- **Fundo escuro no PDF:** o WebView2 pode omitir fundos; o CSS de impressão
  força a cor. Se falhar, uma variante clara resolve sem tocar no domínio.
- **Migração que recria tabelas:** precisa preservar referências; teste dedicado
  cobre localidade, mapa, marcador, forma, ligação e porta.
- **Edição pela árvore:** o seletor comum não contém os tipos internos; a modal
  inclui o tipo atual para não apagar o valor.
- **Exclusividade:** um corpo pertence a um mapa de Sistema Planetário, como as
  demais escalas. Não há compartilhamento além de Mundo/Região.

## Migration Plan

1. Aplicar a v27 ao abrir o banco.
2. Recriar `localidade` e `mapa` com os `CHECK`s ampliados.
3. Preservar ids e dados; nenhum comando novo.
4. Rollback: restaurar o backup do banco antes da v27.

## Open Questions

Nenhuma.
