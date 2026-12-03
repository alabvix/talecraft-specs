## 1. Nome completo

- [x] 1.1 Criar `NomeMapa` com quebra de linha e fonte ajustável.
- [x] 1.2 Aplicar aos corpos celestes, marcadores e cômodos.
- [x] 1.3 Remover as reticências e a função `nomeCurto`.

## 2. Variantes

- [x] 2.1 Definir as quatro variantes fixas de cada tipo em `CorpoCeleste.jsx`.
- [x] 2.2 Parametrizar os dez desenhos pelas variantes.
- [x] 2.3 Adicionar o seletor Variante na modal de Localidade.
- [x] 2.4 Recalcular as variantes ao trocar o Tipo.
- [x] 2.5 Propagar a variante para mapa, árvore, livro e PDF.

## 3. Banco e domínio

- [x] 3.1 Criar a migração v28 com a coluna `variante`.
- [x] 3.2 Normalizar os corpos existentes para a primeira variante.
- [x] 3.3 Validar a variante no domínio e recusar valor inválido.
- [x] 3.4 Transportar a variante em `EntradaMundo::Localidade`,
  `LocalidadeArvore` e `LocalidadeNoMapa`.
- [x] 3.5 Cobrir migração, variante padrão e variante inválida com testes.

## 4. Verificação

- [x] 4.1 Atualizar `verificar-rf025.mjs` para nome completo e variantes.
- [x] 4.2 Rodar `npm run verificar:rust`, `npm run build`, `verificar-rf025`,
  RF019, RF018 e RF020.
- [x] 4.3 Rodar `openspec validate --all` e arquivar o change.
