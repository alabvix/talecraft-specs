## ADDED Requirements

### Requirement: Área de escrita estável e preenchimento da aba
O sistema SHALL fazer a página do editor preencher toda a largura da aba **Escrita** e manter uma altura estável, com rolagem interna do texto, de modo que o miolo não cresça nem encolha conforme o conteúdo digitado; em **tela cheia**, a página SHALL preencher a janela (RF023-TL002, RF023-TL003, RF023-CA002, RF023-CA004).

#### Scenario: Página ocupa a aba
- **GIVEN** a aba **Escrita** está aberta em um capítulo
- **WHEN** o escritor observa o editor antes de digitar
- **THEN** a página branca ocupa toda a largura da área da aba e uma altura estável baseada na janela (RF023-TL002, RF023-CA002)

#### Scenario: Texto longo não muda a altura
- **GIVEN** a aba **Escrita** está aberta
- **WHEN** o escritor digita texto suficiente para passar da altura visível
- **THEN** a altura da página permanece a mesma e o texto rola dentro dela, sem empurrar o rodapé (RF023-TL002, RF023-CA002)

#### Scenario: Tela cheia preenche a janela
- **GIVEN** o editor está em **tela cheia**
- **WHEN** o escritor observa a página
- **THEN** o miolo do editor ocupa a janela, mantendo a toolbar e o rodapé visíveis (RF023-TL003, RF023-CA004)

### Requirement: Ícones de alinhamento
O sistema SHALL representar **Alinhamento esquerdo**, **Alinhamento centralizado**, **Alinhamento direito** e **Alinhamento justificado** com ícones SVG próprios, distinguíveis entre si e coerentes com os demais ícones do aplicativo (RF023-TL002, RF023-CA002).

#### Scenario: Quatro ícones distintos
- **GIVEN** a aba **Escrita** está aberta
- **WHEN** o escritor observa o grupo **Alinhamento** da toolbar
- **THEN** vê quatro ícones SVG com desenhos distintos para esquerdo, centro, direito e justificado, cada um com rótulo acessível (RF023-TL002, RF023-CA002)

#### Scenario: Ícone do alinhamento ativo
- **GIVEN** o escritor escolheu **Alinhamento centralizado**
- **WHEN** o parágrafo atual está centralizado
- **THEN** o botão de centro fica marcado como ativo, como os demais estados da toolbar (RF023-TL002, RF023-CA002)
