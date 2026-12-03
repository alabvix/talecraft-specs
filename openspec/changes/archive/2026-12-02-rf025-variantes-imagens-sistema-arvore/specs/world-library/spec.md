## MODIFIED Requirements

### Requirement: Seleção visual do tipo do corpo celeste
Na modal de Localidade de um corpo celeste, o sistema SHALL substituir o listbox de **Tipo** por uma **grade visual** com os dez desenhos internos, SHALL substituir o listbox de **Variante** por uma **grade visual com as quatro imagens** do tipo, SHALL destacar o tipo e a variante atuais com borda e `aria-pressed`, SHALL abrir a modal com o tipo e a variante correspondentes já selecionados quando ela for acionada por um corpo do mapa ou por um item da paleta, SHALL trocar o Tipo ao clicar em outro desenho, SHALL trocar a Variante ao clicar na imagem e SHALL recalcular as quatro variantes do novo tipo (RF025-TL009, RF025-TL004, RF025-RN016, RF025-CA013, RF025-CA015).

#### Scenario: Grade visual do tipo
- **GIVEN** a modal de Localidade de um corpo celeste está aberta
- **WHEN** o escritor observa o campo de Tipo
- **THEN** vê os dez desenhos em uma grade clicável, sem o listbox comum (RF025-TL009, RF025-RN016, RF025-CA015)

#### Scenario: Grade visual da variante
- **GIVEN** a modal de um corpo **Planeta Habitável** está aberta
- **WHEN** o escritor observa o campo de Variante
- **THEN** vê as quatro imagens — **Oceânico**, **Terroso**, **Com Anéis** e **Gélido** — com a atual destacada, sem listbox (RF025-TL009, RF025-RN016, RF025-CA013)

#### Scenario: Abrir pela paleta
- **GIVEN** o escritor clica no desenho **Lua** da paleta do mapa
- **WHEN** a modal abre
- **THEN** o item **Lua** está destacado e as quatro imagens de variante da Lua aparecem (RF025-TL004, RF025-RN016, RF025-CA015)

#### Scenario: Abrir por um corpo existente
- **GIVEN** existe um corpo **Planeta Habitável** no mapa com a variante **Com Anéis**
- **WHEN** o escritor dá duplo clique nele
- **THEN** a modal abre com o item **Planeta Habitável** e a imagem **Com Anéis** destacados (RF025-TL009, RF025-RN014, RF025-RN016, RF025-CA013, RF025-CA015)

#### Scenario: Trocar o tipo pela grade
- **GIVEN** a modal mostra **Planeta Habitável** selecionado
- **WHEN** o escritor clica no desenho **Estrela**
- **THEN** o destaque passa para **Estrela**, o Tipo muda e as quatro imagens de variante da Estrela são oferecidas (RF025-RN015, RF025-RN016, RF025-CA014, RF025-CA015)

#### Scenario: Localidade comum
- **GIVEN** a modal de uma Localidade comum está aberta
- **WHEN** o escritor abre o campo de Tipo
- **THEN** o listbox com os 49 tipos + **Não definido** continua igual (RF018-TL002, RF025-RN016, RF025-RN012)

## ADDED Requirements

### Requirement: Sistema Estelar na árvore
O sistema SHALL criar uma Localidade interna do tipo **Sistema Estelar** para cada mapa de **Sistema Planetário**, filha da raiz do mundo, SHALL ancorar o mapa nessa Localidade, SHALL manter os corpos celestes do mapa como filhos do sistema e SHALL permitir vários sistemas estelares no mesmo mundo; a migração **v29** SHALL criar o sistema dos mapas legados e reparentar os corpos (RF025-TL010, RF025-RN017, RF025-CA016).

#### Scenario: Criar mapa de Sistema Planetário
- **GIVEN** o mundo está salvo
- **WHEN** o escritor cria um mapa do tipo **Sistema Planetário** com o nome **Sistema Gama**
- **THEN** a aba Localidades mostra **Sistema Gama** como filho do mundo, o mapa aponta para ele e os corpos do mapa ficam dentro dele (RF025-TL010, RF025-RN017, RF025-CA016)

#### Scenario: Vários sistemas no mundo
- **GIVEN** o mundo já tem **Sistema Alpha**
- **WHEN** o escritor cria outro mapa de Sistema Planetário chamado **Sistema Beta**
- **THEN** a árvore mostra os dois sistemas lado a lado como filhos do mundo (RF025-RN017, RF025-CA016)

#### Scenario: Corpo arrastado para o mapa
- **GIVEN** um corpo celeste está em outro ponto da árvore
- **WHEN** o escritor o arrasta para o mapa de Sistema Planetário
- **THEN** o corpo é reparentado para o Sistema Estelar daquele mapa antes de ser posicionado (RF025-RN017, RF025-CA016)

#### Scenario: Mapa legado
- **GIVEN** um banco v28 tem um mapa de Sistema Planetário sem nó de sistema
- **WHEN** o banco migra para a v29
- **THEN** um nó **Sistema Estelar** é criado com o nome do mapa, a âncora do mapa aponta para ele e os corpos são reparentados (RF025-RN007, RF025-RN017, RF025-CA010, RF025-CA016)

#### Scenario: Sistema não é marcador
- **GIVEN** um mapa de Sistema Planetário está aberto
- **WHEN** o escritor observa a paleta e a lista de corpos
- **THEN** o nó **Sistema Estelar** não aparece como corpo posicionável (RF025-RN017)
