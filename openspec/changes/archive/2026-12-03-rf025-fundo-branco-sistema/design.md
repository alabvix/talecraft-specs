## Context

O `MapaCanvas` desenha o Sistema Planetário com um retângulo fixo `#060a12` e
`FundoSistemaPlanetario` acrescenta estrelas e órbitas desenhadas para fundo
escuro. A modal escondia o seletor de **Fundo** para essa escala e o editor
mostrava o selo **Órbitas**. O campo `mapa.fundo` já existia, mas o `CHECK` do
banco aceitava apenas os cinco fundos comuns e o domínio ignorava o valor no
Sistema Planetário.

## Goals / Non-Goals

**Goals**

- Dois fundos fechados no Sistema Planetário: **negro** (padrão) e **branco**.
- Escolha disponível na modal e no cabeçalho do editor, com auto-save e
  desfazer/refazer.
- Variante clara legível em mapa, livro e PDF.
- Mapas antigos abrindo em **negro**, sem mudança de aparência.

**Non-Goals**

- Fundos livres, imagens ou cores personalizadas.
- Alterar os cinco fundos das demais escalas.
- Comando novo, tabela nova ou mudança no formato do PDF.

## Decisions

### D1 — Lista separada por escala

`FUNDOS_MAPA` continua com os cinco fundos das escalas comuns.
`FUNDOS_SISTEMA_PLANETARIO = ["negro", "branco"]` é a lista fechada do Sistema.
`validar_fundo(fundo, tipo)` escolhe a lista pelo tipo validado, de modo que
`negro`/`branco` são recusados nas outras escalas e `papel`/`grade`/`hex`/
`blueprint`/`topografico` são recusados no Sistema. `ListasMapa` devolve
`fundosSistema` para o front-end não duplicar valores.

### D2 — Migração v30

O SQLite não altera `CHECK` com `ALTER TABLE`. A v30 recria `mapa` com o
`CHECK` ampliado aos sete valores, copia ids, âncora, fundo e datas, recria o
índice e normaliza `fundo = 'negro'` para mapas de Sistema Planetário que ainda
usam um fundo comum. As demais escalas mantêm o fundo gravado.

### D3 — Modal e troca de tipo

`ModalMapa` mostra **Fundo** para todas as escalas exceto Cidade, Bairro e
Prédio/Casa. A lista vem de `listas.fundosSistema` no Sistema e de
`listas.fundos` nas demais. Ao trocar o tipo, se o fundo atual não pertencer à
nova escala, cai para **negro** (Sistema) ou **papel** (demais). O mesmo ajuste
acontece em `salvarMetadados` no editor.

### D4 — Cabeçalho do editor

`FUNDO_FIXO_POR_ESCALA` perde a entrada do Sistema Planetário. O cabeçalho mostra
um `<select>` **Fundo** com **Negro**/**Branco**; a mudança passa por `aplicar`,
entra no histórico e no auto-save, como qualquer outra alteração do documento.

### D5 — Variante clara no SVG

`MapaCanvas` calcula `sistemaClaro = tipo === "Sistema Planetário" && fundo ===
"branco"` e:
- pinta o plano de `#ffffff` (em vez de `#060a12`);
- passa `claro` a `FundoSistemaPlanetario`, que aplica `mapa-sistema--claro`;
- aplica `mapacanvas--sistema-claro` para nomes, seleção e alças.

No CSS, a variante clara usa órbitas verdes/cinzas, núcleo escuro, estrelas
cinzas, nomes `#101820` com contorno branco e um leve `drop-shadow` nos desenhos
para que estrela anã branca, planeta gelado e lua gelada não desapareçam no
papel.

## Risks / Trade-offs

- **Mapas antigos:** a v30 normaliza para **negro**, preservando a aparência.
- **Contraste:** desenhos originalmente claros recebem contorno/sombra no modo
  branco; a verificação mede a cor do nome e a presença das órbitas.
- **Livro e PDF:** usam o mesmo `MapaCanvas`, então a escolha precisa estar
  salva antes da leitura; o auto-save cobre isso.
- **Troca de tipo:** o modal e o editor normalizam o fundo para evitar valor
  inválido no domínio.

## Migration Plan

Migração **v30** no `banco/migracoes.rs`, aditiva em relação aos dados. Rollback
exige restaurar o `CHECK` anterior e converter `branco` para `negro` antes de
voltar o esquema.

## Open Questions

Nenhuma.
