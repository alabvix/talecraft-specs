# unsaved-changes

## Purpose

Guarda transversal de **alterações pendentes** do TaleCraft (RF020): qualquer
formulário editável registra o seu estado sujo e o aplicativo avisa antes de
descartar dados por navegação, seleção interna, fechamento de modal, fechamento
da janela ou recarga.

## Requirements

### Requirement: Registro global de alterações pendentes
O sistema SHALL registrar cada formulário editável como uma fonte de alterações
pendentes, comparando o estado atual com o último estado salvo e tratando
registros novos a partir do formulário vazio, e SHALL manter um selo global
**Alterações não salvas** enquanto houver ao menos uma fonte pendente
(RF020-TL001, RF020-RN001, RF020-RN006, RF020-CA001, RF020-CA009).

#### Scenario: Formulário sujo acende o selo
- **GIVEN** uma página com formulário editável está aberta
- **WHEN** o escritor altera qualquer campo em relação ao último estado salvo
- **THEN** o selo **Alterações não salvas** aparece e relaciona a página como
  origem pendente (RF020-TL001, RF020-CA001)

#### Scenario: Salvar limpa a pendência
- **GIVEN** um formulário com alterações pendentes
- **WHEN** o escritor clica em **Salvar** e a gravação conclui com sucesso
- **THEN** a fonte deixa de contar, o selo some quando não há outras fontes e a
  navegação seguinte não pede confirmação (RF020-FL002, RF020-RN006,
  RF020-RN009)

#### Scenario: Falha ao salvar mantém a pendência
- **GIVEN** um formulário com alterações pendentes e um valor inválido
- **WHEN** o escritor tenta salvar e o domínio recusa
- **THEN** o erro é exibido, o formulário continua preenchido e o selo
  permanece (RF020-RN009)

#### Scenario: Registro novo conta como pendente
- **GIVEN** um personagem, mundo, livro ou modal de cadastro novo, ainda sem
  registro salvo
- **WHEN** o escritor preenche qualquer campo e tenta sair
- **THEN** a saída é interceptada pela modal de confirmação (RF020-FL005,
  RF020-CA005)

### Requirement: Confirmação antes de descartar
O sistema SHALL interceptar toda ação que descartaria uma fonte pendente e
SHALL exibir uma modal com as ações **Continuar editando** e **Sair sem salvar**,
sem salvar automaticamente e sem fechar a modal por clique no fundo
(RF020-TL002, RF020-FL001, RF020-RN005, RF020-RN008, RF020-CA002,
RF020-CA003, RF020-CA004).

#### Scenario: Navegação com pendência
- **GIVEN** a página atual tem alterações pendentes
- **WHEN** o escritor clica em outro item do menu, troca de livro, abre outro
  personagem/mundo ou aciona **Início — Sair do livro**
- **THEN** a modal **Alterações não salvas** é exibida e a página atual continua
  visível (RF020-FL001, RF020-CA002)

#### Scenario: Continuar editando preserva os dados
- **GIVEN** a modal de confirmação está aberta
- **WHEN** o escritor escolhe **Continuar editando**
- **THEN** a modal fecha, a página permanece e todos os campos continuam
  preenchidos (RF020-CA003)

#### Scenario: Sair sem salvar descarta
- **GIVEN** a modal de confirmação está aberta
- **WHEN** o escritor escolhe **Sair sem salvar**
- **THEN** a navegação é concluída, o rascunho é descartado e nenhum dado novo é
  gravado no banco (RF020-CA004)

#### Scenario: Escopo por grupo
- **GIVEN** somente o formulário de Dados do Livro está pendente
- **WHEN** o escritor troca de aba entre Dados Gerais, Resumo ou Sinopse
- **THEN** nenhuma confirmação é exibida, porque o formulário continua montado
  (RF020-RN004)

### Requirement: Guarda nas seleções internas e modais
O sistema SHALL aplicar a mesma confirmação às seleções internas que
descartariam edições pendentes e ao fechamento de modais com edição ou seleção
pendente, mantendo a modal de origem aberta quando o escritor cancelar
(RF020-FL004, RF020-CA006, RF020-CA007).

#### Scenario: Troca de capítulo com painel sujo
- **GIVEN** o painel de um capítulo tem alterações não salvas
- **WHEN** o escritor clica em outro capítulo ou cria um novo
- **THEN** a modal de confirmação aparece antes da troca (RF020-CA006)

#### Scenario: Troca de personagem no elenco
- **GIVEN** o detalhe de um personagem do livro tem o vínculo alterado
- **WHEN** o escritor clica em outro personagem do elenco
- **THEN** a modal de confirmação aparece antes da troca (RF020-CA006)

#### Scenario: Saída do editor de mapa
- **GIVEN** o editor de mapa tem desenho ou metadados alterados
- **WHEN** o escritor clica em **Voltar aos mapas** ou troca de aba saindo de
  **Mapas**
- **THEN** a modal de confirmação aparece antes de desmontar o editor
  (RF020-CA006)

#### Scenario: Fechamento de modal com edição
- **GIVEN** uma modal de entrada, facção, mapa ou seleção tem edição ou
  marcação pendente
- **WHEN** o escritor clica no X, no fundo ou em **Cancelar/Fechar**
- **THEN** a modal de confirmação aparece; cancelar mantém a modal original
  aberta (RF020-CA007)

### Requirement: Fechamento da janela e recarga
O sistema SHALL interceptar o pedido de fechamento da janela e a recarga do
WebView quando houver alterações pendentes, exibindo a mesma confirmação e
encerrando somente após **Sair sem salvar**, sem reabrir o aviso em laço
(RF020-FL003, RF020-RN007, RF020-CA008).

#### Scenario: Fechar a janela com pendência
- **GIVEN** há alterações pendentes na página atual
- **WHEN** o escritor fecha a janela do aplicativo
- **THEN** o fechamento é cancelado, a modal de confirmação aparece e a janela
  continua aberta até a escolha (RF020-CA008)

#### Scenario: Fechar sem pendência
- **GIVEN** não há nenhuma fonte pendente
- **WHEN** o escritor fecha a janela
- **THEN** o aplicativo encerra normalmente (RF020-CA008, RF020-CA010)

#### Scenario: Janelas de documento
- **GIVEN** a janela oculta de exportação da ficha ou do documento do mundo
- **WHEN** ela é carregada
- **THEN** não exibe selo nem guarda de alterações, porque não edita dados
  (RF020-RN011)

### Requirement: Cobertura de todas as páginas editáveis
O sistema SHALL cobrir Dados do Livro, Personagem, Mundo, Capítulo, vínculo
Personagem–Livro, Mapa e modais de cadastro/seleção, sem considerar busca,
filtros, aba ativa, tema ou itens somente leitura como alterações pendentes
(RF020-RN002, RF020-RN010, RF020-CA009).

#### Scenario: Selo em cada página editável
- **GIVEN** cada uma das páginas editáveis está aberta
- **WHEN** o escritor altera um campo e não salva
- **THEN** o selo aparece e a tentativa de sair é interceptada; ao salvar, o
  selo some (RF020-CA009)

#### Scenario: Estado não persistente não conta
- **GIVEN** o escritor digitou na busca, trocou de aba ou mudou o tema sem
  alterar dados
- **WHEN** tenta navegar
- **THEN** nenhuma confirmação é exibida (RF020-RN010)
