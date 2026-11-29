## ADDED Requirements

### Requirement: Tabulação pelo teclado
O sistema SHALL usar a tecla `Tab` para inserir uma tabulação visual no início do parágrafo fora de listas, entrar um nível dentro de listas, e `Shift+Tab` para sair do nível ou remover a tabulação imediatamente anterior; a tabulação SHALL sobreviver ao salvamento e à reabertura do capítulo (RF023-TL002, RF023-CA002, RF023-CA003).

#### Scenario: Tab no parágrafo
- **GIVEN** o cursor está em um parágrafo fora de listas
- **WHEN** o escritor pressiona `Tab`
- **THEN** uma tabulação visual é inserida no ponto do cursor e o foco permanece no editor (RF023-TL002, RF023-CA002)

#### Scenario: Tabulação persistida
- **GIVEN** o escritor inseriu uma tabulação e o texto foi salvo
- **WHEN** reabre o capítulo
- **THEN** o início do parágrafo continua recuado, com a tabulação preservada (RF023-RN002, RF023-CA003)

#### Scenario: Tab em listas
- **GIVEN** o cursor está em um item de lista
- **WHEN** o escritor pressiona `Tab`
- **THEN** o item entra um nível; `Shift+Tab` o devolve ao nível anterior (RF023-TL002, RF023-CA002)

### Requirement: Marcadores visíveis nas listas
O sistema SHALL exibir os marcadores das listas no editor: disco para a lista com marcadores, círculo e quadrado nos níveis aninhados, e decimal ou alfa para a lista numerada e seus níveis (RF023-TL002, RF023-CA002).

#### Scenario: Lista com marcadores
- **GIVEN** o escritor aciona **Lista com marcadores** e digita um item
- **WHEN** observa o editor
- **THEN** o item mostra um marcador de disco antes do texto (RF023-TL002, RF023-CA002)

#### Scenario: Lista numerada
- **GIVEN** o escritor aciona **Lista numerada** e digita itens
- **WHEN** observa o editor
- **THEN** os itens mostram a numeração decimal antes do texto (RF023-TL002, RF023-CA002)
