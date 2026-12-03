## Context

O RF025 introduziu a escala Sistema Planetário, os dez tipos internos e o
redimensionamento proporcional. O teste do usuário pediu nomes completos e mais
de uma aparência por tipo. O editor já reutiliza `MapaCanvas` no mapa, no livro
e no PDF, então as duas mudanças podem ficar no renderizador e na Localidade.

## Goals / Non-Goals

**Goals**

- Nunca truncar o nome de uma localidade no mapa.
- Reduzir a fonte e quebrar em linhas quando o nome não couber.
- Oferecer quatro variantes fixas por tipo de corpo celeste.
- Persistir a variante escolhida e validá-la no domínio.
- Manter compatibilidade com corpos criados antes do ajuste.

**Non-Goals**

- Upload de imagens ou variantes editáveis.
- Variante por mapa; a escolha é da Localidade.
- Novas variantes além das quatro fixas.

## Decisions

### D1 — Nome com ajuste no SVG

`MapaCanvas` ganha `NomeMapa`, que calcula a largura disponível, quebra o texto
em linhas e testa fontes de 12 até 4,5 até o nome inteiro caber em até três
linhas. Palavras maiores que a linha são divididas por caractere. O componente
é usado nos corpos celestes, nos marcadores comuns e nos cômodos; nos cômodos, o
número máximo de linhas vem da altura do retângulo. Não há reticências.

### D2 — Quatro variantes fixas por tipo

`CorpoCeleste.jsx` passa a ter `VARIANTES_CORPO_CELESTE`, com quatro objetos por
tipo. Cada objeto tem `id` estável, `rotulo` e parâmetros de desenho (cores,
anéis, crateras, forma da estação, jatos do buraco negro etc.). O desenho usa
esses parâmetros; não são imagens externas.

### D3 — Variante na Localidade

A coluna `localidade.variante` guarda o `id`. A migração **v28** é aditiva e
normaliza os corpos existentes para a primeira variante do tipo. Localidades
comuns ficam com a coluna vazia. `EntradaMundo::Localidade`,
`LocalidadeArvore` e `LocalidadeNoMapa` transportam o campo.

### D4 — Validação fechada no domínio

`variantes_corpo(tipo)` no Rust devolve as quatro opções; `salvar_entrada`
recusa variante fora da lista com `VarianteCorpoInvalida`. Variante vazia em
tipo interno vira a primeira; tipo comum força vazio.

### D5 — Modal e troca de tipo

A modal mostra **Variante do desenho** quando o tipo é interno. Trocar o tipo
recalcula a lista e escolhe a primeira variante se a anterior não existir. A
árvore também permite editar a variante; o mapa atualiza o desenho depois do
salvar.

### D6 — Sem quebra do RF025

As funções de salvar mapa não gravam a variante: ela pertence à Localidade e é
lida no `JOIN`. O `MapaCanvas` continua recebendo `variante` no
`LocalidadeNoMapa` e repassa ao desenho.

## Risks / Trade-offs

- **Nome muito longo:** mesmo com fonte mínima pode ocupar várias linhas e
  ultrapassar a área do marcador; a prioridade é mostrar o texto completo.
- **Variante em localidade comum:** a coluna fica vazia e o domínio a limpa se o
  tipo deixar de ser interno.
- **Migração v28:** é `ADD COLUMN`, sem recriar tabela; o risco é baixo e há
  teste com corpos existentes.

## Migration Plan

1. Aplicar a v28 ao abrir o banco.
2. Adicionar `variante` com `DEFAULT ''`.
3. Preencher os tipos internos com a primeira variante.
4. Rollback: restaurar o backup anterior à v28.

## Open Questions

Nenhuma.
