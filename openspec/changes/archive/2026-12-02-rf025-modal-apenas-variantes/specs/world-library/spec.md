## MODIFIED Requirements

### Requirement: Seleção visual do tipo do corpo celeste
Na modal de Localidade de um corpo celeste, o sistema SHALL NOT oferecer seleção de **Tipo**, porque ele já é definido pelo desenho escolhido na paleta ou pelo corpo existente, SHALL mostrar o tipo apenas como contexto e SHALL exibir somente a **grade visual com as quatro imagens de variante**, com a variante atual destacada e `aria-pressed`; clicar em outra imagem SHALL trocar a variante, salvar a Localidade SHALL inserir o corpo/variante no mapa imediatamente e a seleção SHALL NOT abrir a modal de alterações pendentes (RF025-TL004, RF025-TL009, RF025-RN016, RF025-RN018, RF025-CA013, RF025-CA015, RF025-CA017).

#### Scenario: Modal do corpo sem seleção de tipo
- **GIVEN** o escritor clica no desenho **Lua** da paleta
- **WHEN** a modal abre
- **THEN** não há grade nem listbox de Tipo para selecionar; a modal mostra **Tipo: Lua** apenas como contexto e as quatro imagens de variante (RF025-TL009, RF025-RN016, RF025-CA015)

#### Scenario: Escolher a variante pela imagem
- **GIVEN** a modal de um **Planeta Habitável** está aberta
- **WHEN** o escritor clica na imagem **Com Anéis** e salva
- **THEN** o corpo aparece no mapa com a variante **Com Anéis**, sem diálogo de alterações pendentes por causa da seleção (RF025-TL009, RF025-RN014, RF025-RN016, RF025-CA013, RF025-CA017)

#### Scenario: Editar um corpo existente
- **GIVEN** existe um corpo **Lua** com a variante **Gelada**
- **WHEN** o escritor dá duplo clique nele
- **THEN** a modal abre com **Tipo: Lua** e a imagem **Gelada** destacada; o Tipo não é editável (RF025-TL009, RF025-RN016, RF025-CA015)

#### Scenario: Salvar insere no mapa
- **GIVEN** o escritor preencheu Nome e Variante na modal de um novo corpo
- **WHEN** clica em **Salvar** e depois em **Salvar** no mapa
- **THEN** o corpo e a variante escolhida estão no documento gravado, mesmo que o clique no mapa seja imediato (RF025-RN018, RF025-CA017)

#### Scenario: Localidade comum
- **GIVEN** a modal de uma Localidade comum está aberta
- **WHEN** o escritor abre o campo de Tipo
- **THEN** o listbox com os 49 tipos + **Não definido** continua igual (RF018-TL002, RF025-RN012)
