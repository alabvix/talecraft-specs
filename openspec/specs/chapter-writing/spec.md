# chapter-writing Specification

## Purpose
TBD - created by archiving change rf023-escrita-capitulos. Update Purpose after archive.
## Requirements
### Requirement: Aba Escrita no painel do capítulo
O sistema SHALL exibir a aba **Escrita** no painel do capítulo, depois de **Personagens do Capítulo**, e o painel SHALL manter o mesmo formulário e o mesmo **Salvar** do cabeçalho ao alternar entre as quatro abas (RF023-TL001, RF023-CA001).

#### Scenario: Quarta aba visível
- **GIVEN** um capítulo está aberto no painel de edição
- **WHEN** o escritor observa as abas do painel
- **THEN** vê **Dados do Capítulo**, **Dados Complementares**, **Personagens do Capítulo** e **Escrita**, nesta ordem, com a aba ativa inicial em **Dados do Capítulo** (RF023-TL001, RF023-CA001)

#### Scenario: Trocar de aba preserva o texto
- **GIVEN** o escritor digitou no editor da aba **Escrita** sem salvar
- **WHEN** troca para outra aba e volta para **Escrita**
- **THEN** o texto digitado continua no editor e nada foi gravado antes do autosave ou do **Salvar** (RF023-TL001, RF023-RN005)

### Requirement: Editor de texto rico com formatação
O sistema SHALL oferecer um editor de texto rico com negrito, itálico, sublinhado, parágrafo, título 1, título 2, lista com marcadores, lista numerada, citação, alinhamento esquerdo, central, direito e justificado, desfazer, refazer e limpar formatação, com atalhos `Ctrl+B`, `Ctrl+I`, `Ctrl+U`, `Ctrl+Z` e `Ctrl+Shift+Z` (RF023-TL002, RF023-RN001, RF023-RN006, RF023-CA002).

#### Scenario: Formatação aplicada
- **GIVEN** a aba **Escrita** está aberta com o cursor no editor
- **WHEN** o escritor aciona **Negrito**, **Itálico** e **Sublinhado** e digita um parágrafo
- **THEN** o texto é gravado com `strong`, `em` e `u` no HTML do capítulo (RF023-TL002, RF023-RN001, RF023-CA002)

#### Scenario: Alinhamento
- **GIVEN** a aba **Escrita** está aberta
- **WHEN** o escritor escolhe **Alinhamento centralizado** e digita um parágrafo
- **THEN** o parágrafo é gravado com `text-align: center` e o botão correspondente fica ativo (RF023-TL002, RF023-RN001, RF023-CA002)

#### Scenario: Conteúdo restrito ao esquema
- **GIVEN** o escritor cola conteúdo externo no editor
- **WHEN** o texto é gravado
- **THEN** somente os nós e marcas do esquema do editor são mantidos, sem `script`, `iframe` ou atributos arbitrários (RF023-RN001, RF023-RN006)

### Requirement: Contador e indicador de salvamento
O sistema SHALL exibir no rodapé do editor a contagem de palavras e de caracteres e o estado do salvamento do texto, com **Salvando…**, **Salvo** e **Falha ao salvar** (RF023-TL002, RF023-RN003, RF023-CA005).

#### Scenario: Contagem acompanha o texto
- **GIVEN** a aba **Escrita** está aberta
- **WHEN** o escritor digita palavras
- **THEN** o contador mostra a quantidade de palavras e de caracteres do documento, atualizada a cada alteração (RF023-TL002, RF023-CA005)

#### Scenario: Falha ao salvar
- **GIVEN** o autosave do texto falhou
- **WHEN** o editor exibe o estado
- **THEN** aparece **Falha ao salvar**, o texto continua no editor e a pendência permanece para nova tentativa ou para o **Salvar** do painel (RF023-RN003)

### Requirement: Autosave do texto
O sistema SHALL gravar o texto automaticamente após cerca de 800 ms sem digitação, usando um comando dedicado que atualiza somente o texto e a data de atualização do capítulo, e SHALL ignorar respostas de gravações antigas (RF023-FL001, RF023-RN003, RF023-RN007, RF023-CA002).

#### Scenario: Autosave após a pausa
- **GIVEN** o escritor digitou um parágrafo na aba **Escrita**
- **WHEN** permanece sem digitar pelo intervalo do debounce
- **THEN** o texto é gravado no capítulo, o estado passa por **Salvando…** e termina em **Salvo** (RF023-FL001, RF023-RN003)

#### Scenario: Gravação antiga descartada
- **GIVEN** duas alterações seguidas geraram duas gravações
- **WHEN** a resposta da primeira chega depois da segunda
- **THEN** o estado e o texto consideram apenas a gravação mais recente (RF023-RN007)

### Requirement: Persistência e preservação do planejamento
O sistema SHALL armazenar o texto como HTML no capítulo, SHALL devolvê-lo em `obter_capitulo` e SHALL NOT alterá-lo em `salvar_capitulo`, de modo que um payload de planejamento sem o texto nunca apague o que já foi escrito (RF023-FL002, RF023-RN002, RF023-RN008, RF023-CA003, RF023-CA008).

#### Scenario: Reabrir o capítulo
- **GIVEN** o escritor gravou texto com formatação e alinhamento
- **WHEN** fecha e reabre o capítulo
- **THEN** o editor mostra o mesmo HTML e a mesma formatação (RF023-FL002, RF023-CA003)

#### Scenario: Salvar o planejamento sem o texto
- **GIVEN** o capítulo tem texto gravado
- **WHEN** o escritor altera **Meta** ou **Título** e aciona **Salvar**
- **THEN** os campos de planejamento são atualizados e o texto existente permanece intacto (RF023-RN002, RF023-CA008)

### Requirement: Salvar do painel grava o texto
O sistema SHALL gravar o texto pendente quando o escritor aciona o **Salvar** do painel, antes ou junto da gravação dos metadados, sem corrida com o autosave e sem perder a alteração mais recente (RF023-FL004, RF023-RN004, RF023-CA007).

#### Scenario: Texto salvo pelo botão
- **GIVEN** o escritor digitou no editor e ainda não ocorreu o autosave
- **WHEN** aciona **Salvar** no cabeçalho do painel
- **THEN** o texto é gravado junto com os dados do capítulo e o aviso **Capítulo salvo** é exibido (RF023-FL004, RF023-RN004, RF023-CA007)

### Requirement: Modo foco com Maximizar
O sistema SHALL expandir a aba **Escrita** em uma camada de foco que cobre a janela ao acionar **Maximizar**, mantendo toolbar, editor e contador, e SHALL sair do modo por **Sair da tela cheia** ou `Esc`, sem criar janela separada (RF023-TL003, RF023-FL003, RF023-RN009, RF023-CA004).

#### Scenario: Maximizar
- **GIVEN** a aba **Escrita** está aberta
- **WHEN** o escritor aciona **Maximizar**
- **THEN** o editor ocupa toda a janela do aplicativo, com a toolbar e o botão de saída visíveis (RF023-TL003, RF023-FL003, RF023-CA004)

#### Scenario: Sair com Esc
- **GIVEN** o editor está maximizado
- **WHEN** o escritor pressiona `Esc` ou aciona **Sair da tela cheia**
- **THEN** o painel volta ao tamanho normal, mantendo texto, seleção e histórico do editor (RF023-TL003, RF023-FL003, RF023-CA004)

### Requirement: Participação na guarda de alterações pendentes
O sistema SHALL considerar o texto digitado na comparação de alterações pendentes do RF020, de modo que trocar de capítulo, sair da seção ou fechar a janela com texto não salvo abra a modal **Continuar editando / Sair sem salvar** (RF023-RN005, RF023-CA006).

#### Scenario: Trocar de capítulo com texto pendente
- **GIVEN** o escritor digitou no editor de um capítulo e o autosave ainda não concluiu
- **WHEN** clica em outro capítulo
- **THEN** a modal de alterações pendentes é exibida; **Continuar editando** mantém o capítulo e o texto, e **Sair sem salvar** troca de capítulo descartando o rascunho (RF023-RN005, RF023-CA006)

#### Scenario: Autosave concluído limpa a pendência
- **GIVEN** o texto foi gravado pelo autosave
- **WHEN** o escritor troca de capítulo
- **THEN** nenhuma confirmação é exibida, porque o texto já coincide com o último salvamento (RF023-RN005, RF023-CA006)

### Requirement: Migração v26 e carregamento sob demanda
O sistema SHALL migrar bancos anteriores para a versão 26 acrescentando `capitulo.texto` com valor vazio, sem recriar a tabela nem perder capítulos, e SHALL carregar o editor somente quando a aba **Escrita** é aberta (RF023-RN008, RF023-RN010, RF023-CA009).

#### Scenario: Banco anterior migra
- **GIVEN** um banco na versão 25 com capítulos gravados
- **WHEN** o aplicativo abre
- **THEN** a versão passa a 26, os capítulos continuam com os mesmos dados e o texto começa vazio (RF023-RN008, RF023-CA009)

#### Scenario: Editor sob demanda
- **GIVEN** a seção **Capítulos** está aberta sem a aba **Escrita** selecionada
- **WHEN** o escritor observa o painel
- **THEN** o editor rico ainda não foi carregado e a abertura da seção não depende dele (RF023-RN010)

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

