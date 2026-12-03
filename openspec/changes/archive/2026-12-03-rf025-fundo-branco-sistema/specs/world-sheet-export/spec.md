## MODIFIED Requirements

### Requirement: Seção Mapas no Documento do Mundo
O **Documento do Mundo** SHALL incluir, ao final, a seção **Mapas** com todos os mapas do mundo que tiverem pelo menos uma localidade ou uma forma, na ordem de criação, cada um com nome, escala, âncora e o desenho; mapas de **Prédio/Casa** SHALL desenhar os cômodos retangulares com o nome central e as portas, mapas de **Sistema Planetário** SHALL desenhar o fundo escolhido — **Negro** ou **Branco** —, as órbitas e os corpos celestes, mapas vazios SHALL ser omitidos e a seção SHALL usar a paleta fixa de impressão, independente do tema (RF019-TL009, RF019-TL012, RF019-RN014, RF019-CA017, RF019-CA028, RF025-TL008, RF025-RN005, RF025-RN020, RF025-CA008, RF025-CA019).

#### Scenario: Mapas com conteúdo no PDF
- **GIVEN** o mundo tem um mapa com localidades e outro sem conteúdo
- **WHEN** o escritor exporta o **Documento do Mundo**
- **THEN** a seção **Mapas** traz só o mapa com conteúdo, com nome, tipo, âncora e o desenho (RF019-TL009, RF019-CA017)

#### Scenario: Paleta de impressão
- **GIVEN** o tema ativo é escuro
- **WHEN** o mapa é renderizado no PDF
- **THEN** o desenho usa a paleta fixa de papel e tinta, legível na impressão (RF019-RN014)

#### Scenario: Cômodos e portas no PDF
- **GIVEN** o mapa de **Prédio/Casa** tem cômodos e portas
- **WHEN** o PDF é gerado
- **THEN** os retângulos com nome e as portas aparecem com o vão branco e a folha/arco na paleta fixa (RF019-TL012, RF019-RN014, RF019-CA028)

#### Scenario: Sistema Planetário no PDF
- **GIVEN** o mundo tem um mapa de **Sistema Planetário** com corpos celestes
- **WHEN** o PDF é gerado
- **THEN** a seção **Mapas** mostra o fundo escolhido, as órbitas e os desenhos próprios dos corpos (RF025-TL008, RF025-RN005, RF025-RN020, RF025-CA008, RF025-CA019)

#### Scenario: Sistema Planetário com fundo branco no PDF
- **GIVEN** o mapa de **Sistema Planetário** está salvo com o fundo **Branco**
- **WHEN** o PDF é gerado
- **THEN** o plano sai branco, com órbitas e nomes em contraste escuro (RF025-RN020, RF025-CA019)

#### Scenario: Ordem de criação
- **GIVEN** o mundo tem três mapas com conteúdo
- **WHEN** o PDF é gerado
- **THEN** os mapas aparecem na ordem em que foram criados (RF019-TL009, RF019-RN014)
