# settings

## Purpose

Preferências globais do TaleCraft (RF022). A primeira preferência é o **tamanho
da interface/texto**, acessível pela modal **Configurações** na barra superior,
aplicada por zoom do WebView e persistida localmente.

## Requirements

### Requirement: Acesso às configurações na barra superior
O sistema SHALL exibir o botão **Configurações** com engrenagem e rótulo na
topbar da casca raiz e da casca do livro, mantendo-o acessível em todas as
páginas; em larguras menores, o rótulo pode ser ocultado e o ícone SHALL manter
`aria-label` e tooltip (RF022-TL001, RF022-CA001).

#### Scenario: Botão visível na raiz e no livro
- **GIVEN** o escritor está em qualquer página da casca raiz ou de um livro
- **WHEN** observa a barra superior
- **THEN** vê **Configurações** com a engrenagem e o rótulo, ou apenas a
  engrenagem em largura reduzida (RF022-TL001, RF022-CA001)

#### Scenario: Botão abre a modal
- **GIVEN** a página atual está aberta
- **WHEN** o escritor aciona **Configurações**
- **THEN** a modal de configurações é exibida sobre a página, sem navegar para
  outra tela (RF022-TL001, RF022-TL002)

### Requirement: Escala de leitura em cinco níveis
A modal SHALL oferecer **Pequeno 90%**, **Padrão 100%**, **Grande 110%**,
**Muito grande 125%** e **Extra grande 140%**, com texto de exemplo,
**Restaurar padrão** e **Fechar**; somente esses fatores SHALL ser aceitos e
valor ausente ou inválido SHALL cair em 100% (RF022-TL002, RF022-TL003,
RF022-RN001, RF022-RN002, RF022-CA002, RF022-CA005).

#### Scenario: Padrão selecionado
- **GIVEN** não há preferência salva
- **WHEN** o escritor abre **Configurações**
- **THEN** **Padrão 100%** aparece selecionado (RF022-TL002, RF022-CA002)

#### Scenario: Escolher um nível
- **GIVEN** a modal de configurações está aberta
- **WHEN** o escritor escolhe **Muito grande 125%**
- **THEN** a interface é redimensionada imediatamente e a opção fica marcada
  (RF022-FL001, RF022-CA003)

#### Scenario: Valor inválido no armazenamento
- **GIVEN** a preferência salva contém um valor fora da lista
- **WHEN** o aplicativo abre
- **THEN** a escala usada é **100%** (RF022-RN002)

### Requirement: Persistência e restauração
A preferência SHALL ser gravada em `localStorage` na chave
`talecraft.escalaLeitura`, SHALL ser aplicada na abertura antes do fim do splash
e **Restaurar padrão** SHALL voltar para 100% e gravar a escolha
(RF022-FL002, RF022-FL003, RF022-RN003, RF022-CA004, RF022-CA005).

#### Scenario: Persistir entre execuções
- **GIVEN** o escritor escolheu **Grande 110%**
- **WHEN** fecha e reabre o aplicativo
- **THEN** a interface volta em 110%, sem ficar no tamanho padrão (RF022-FL002,
  RF022-RN003, RF022-CA004)

#### Scenario: Restaurar o padrão
- **GIVEN** a escala atual é **Extra grande 140%**
- **WHEN** o escritor aciona **Restaurar padrão**
- **THEN** a interface volta a 100% e a preferência é regravada (RF022-FL003,
  RF022-CA005)

### Requirement: Fechamento sem rascunho
A modal SHALL fechar por **Fechar**, `Esc` e clique no fundo, SHALL manter a
escala escolhida e SHALL NOT participar da guarda de alterações pendentes do
RF020 (RF022-FL004, RF022-TL003, RF022-RN005, RF022-CA006, RF022-CA008).

#### Scenario: Fechar mantendo a escala
- **GIVEN** o escritor escolheu **Grande 110%**
- **WHEN** fecha a modal por **Fechar**, `Esc` ou clique no fundo
- **THEN** a modal fecha e a interface continua em 110% (RF022-FL004,
  RF022-CA006)

#### Scenario: Página com alterações pendentes
- **GIVEN** uma página tem dados não salvos
- **WHEN** o escritor abre e fecha **Configurações**
- **THEN** nenhuma modal de alterações pendentes é exibida (RF022-RN005,
  RF022-CA008)

### Requirement: Documentos e regressão
A escala SHALL NOT ser aplicada às janelas de exportação da ficha e do documento
do mundo, e a topbar SHALL continuar funcional nos três temas e nos cinco níveis
(RF022-RN004, RF022-RN007, RF022-CA007).

#### Scenario: PDF preservado
- **GIVEN** a interface está em **Extra grande 140%**
- **WHEN** o escritor exporta a ficha ou o documento do mundo
- **THEN** o documento é gerado no tamanho normal de impressão (RF022-RN004,
  RF022-CA007)

#### Scenario: Topbar nos extremos
- **GIVEN** a interface está em 90% ou 140%
- **WHEN** o escritor percorre a topbar nos três temas
- **THEN** busca, tema, configurações e versão continuam acessíveis
  (RF022-RN007)
