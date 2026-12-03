## ADDED Requirements

### Requirement: Seleção visual do tipo do corpo celeste
Na modal de Localidade de um corpo celeste, o sistema SHALL substituir o listbox de **Tipo** por uma **grade visual** com os dez desenhos internos, SHALL destacar o tipo atual com borda e `aria-pressed`, SHALL abrir a modal com o item correspondente já selecionado quando ela for acionada por um corpo do mapa ou por um item da paleta, SHALL trocar o Tipo ao clicar em outro desenho e SHALL recalcular as quatro variantes do novo tipo (RF025-TL009, RF025-TL004, RF025-RN016, RF025-CA015).

#### Scenario: Grade visual do tipo
- **GIVEN** a modal de Localidade de um corpo celeste está aberta
- **WHEN** o escritor observa o campo de Tipo
- **THEN** vê os dez desenhos em uma grade clicável, sem o listbox comum (RF025-TL009, RF025-RN016, RF025-CA015)

#### Scenario: Abrir pela paleta
- **GIVEN** o escritor clica no desenho **Lua** da paleta do mapa
- **WHEN** a modal abre
- **THEN** o item **Lua** está destacado e as quatro variantes da Lua aparecem (RF025-TL004, RF025-RN016, RF025-CA015)

#### Scenario: Abrir por um corpo existente
- **GIVEN** existe um corpo **Planeta Habitável** no mapa
- **WHEN** o escritor dá duplo clique nele
- **THEN** a modal abre com o item **Planeta Habitável** destacado e a variante atual selecionada (RF025-TL009, RF025-RN014, RF025-RN016, RF025-CA013, RF025-CA015)

#### Scenario: Trocar o tipo pela grade
- **GIVEN** a modal mostra **Planeta Habitável** selecionado
- **WHEN** o escritor clica no desenho **Estrela**
- **THEN** o destaque passa para **Estrela**, o Tipo muda e as quatro variantes da Estrela são oferecidas (RF025-RN015, RF025-RN016, RF025-CA014, RF025-CA015)

#### Scenario: Localidade comum
- **GIVEN** a modal de uma Localidade comum está aberta
- **WHEN** o escritor abre o campo de Tipo
- **THEN** o listbox com os 49 tipos + **Não definido** continua igual (RF018-TL002, RF025-RN016, RF025-RN012)
