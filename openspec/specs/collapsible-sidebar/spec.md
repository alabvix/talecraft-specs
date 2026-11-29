# collapsible-sidebar Specification

## Purpose
TBD - created by archiving change rf024-menu-lateral-retratil. Update Purpose after archive.
## Requirements
### Requirement: Botão de recolher e expandir o menu
O sistema SHALL exibir no topo do menu lateral da tela inicial e do modo livro um botão **Recolher menu** que, ao ser acionado, transforma o menu em uma faixa de ícones e passa a oferecer **Expandir menu**, com `aria-label`, `aria-expanded` e `title` coerentes com o estado (RF024-TL001, RF024-TL002, RF024-RN003).

#### Scenario: Recolher na tela inicial
- **GIVEN** a tela inicial está aberta com o menu expandido
- **WHEN** o escritor aciona **Recolher menu**
- **THEN** o menu passa para a faixa de ícones e o botão passa a **Expandir menu**, com `aria-expanded="false"` (RF024-TL001, RF024-FL001, RF024-CA001)

#### Scenario: Expandir novamente
- **GIVEN** o menu está recolhido
- **WHEN** o escritor aciona **Expandir menu**
- **THEN** o menu volta à largura normal, com rótulos e subtítulos visíveis (RF024-TL001, RF024-FL001, RF024-CA001)

### Requirement: Faixa de ícones e conteúdo liberado
O sistema SHALL reduzir o menu recolhido para 72 px, exibindo apenas os ícones dos itens, converter os rótulos de grupo em divisórias e liberar a área restante para o conteúdo principal; a marca TaleCraft e a faixa do livro SHALL mostrar somente o símbolo (RF024-TL003, RF024-RN002, RF024-CA001, RF024-CA003).

#### Scenario: Menu recolhido
- **GIVEN** o menu foi recolhido
- **WHEN** o escritor observa o layout
- **THEN** o menu tem 72 px, os itens mostram só os ícones e o conteúdo principal ocupa a área liberada (RF024-TL003, RF024-RN002, RF024-CA001)

#### Scenario: Itens acessíveis no modo recolhido
- **GIVEN** o menu está recolhido
- **WHEN** o escritor passa o mouse ou navega por teclado nos itens
- **THEN** cada item mostra o título por tooltip e mantém `aria-label` (RF024-TL003, RF024-RN003)

### Requirement: Estado compartilhado e persistente
O sistema SHALL compartilhar o estado do menu entre a casca raiz e a casca do livro e SHALL persistir a preferência em `localStorage`, de modo que recolher em uma casca reflita na outra e a escolha sobreviva a reabrir o aplicativo (RF024-FL002, RF024-RN001, RF024-RN005, RF024-CA002, RF024-CA003).

#### Scenario: Abrir um livro com o menu recolhido
- **GIVEN** o menu foi recolhido na tela inicial
- **WHEN** o escritor abre um livro
- **THEN** o menu do livro já aparece recolhido, e expandi-lo na raiz ou no livro mantém as duas cascas iguais (RF024-FL002, RF024-RN001, RF024-CA002, RF024-CA003)

#### Scenario: Reabrir o aplicativo
- **GIVEN** o escritor deixou o menu recolhido
- **WHEN** fecha e reabre o aplicativo
- **THEN** o menu inicia recolhido, sem flash de menu aberto (RF024-FL002, RF024-RN005, RF024-CA002)

### Requirement: Sem participação na guarda de rascunho
O sistema SHALL tratar a alternância do menu como estado de interface, sem criar alteração pendente nem abrir a modal do RF020 (RF024-RN004, RF024-CA004).

#### Scenario: Página com dados não salvos
- **GIVEN** uma página tem alterações pendentes
- **WHEN** o escritor recolhe ou expande o menu
- **THEN** nenhuma modal de alterações pendentes é exibida e a página continua como estava (RF024-RN004, RF024-CA004)

