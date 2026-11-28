# in-book-creation

## Purpose

Criação de **Personagens** e **Mundos** globais a partir da seção do livro
aberto (RF021): o formulário completo é exibido em overlay, o registro é
associado automaticamente ao livro e o item recém-criado fica em foco.

## Requirements

### Requirement: Criar personagem a partir do livro
A seção **Personagens** do livro SHALL oferecer a ação **Novo personagem**, que
SHALL abrir o formulário global completo em overlay e, ao salvar, SHALL criar o
personagem na biblioteca global, associá-lo ao livro com papel **Não definido**,
fechar o overlay e abrir o detalhe do vínculo no elenco (RF021-TL001,
RF021-TL003, RF021-FL001, RF021-RN001, RF021-RN002, RF021-RN004, RF021-CA001,
RF021-CA002).

#### Scenario: Criar e associar personagem
- **GIVEN** o livro está salvo e a seção **Personagens** está aberta
- **WHEN** o escritor aciona **Novo personagem**, informa o Nome e salva
- **THEN** o personagem é criado na biblioteca global, o vínculo com o livro
  aparece no elenco e o detalhe do vínculo é aberto com **Papel** **Não
  definido** (RF021-FL001, RF021-CA002)

#### Scenario: Botão em livro não salvo
- **GIVEN** o livro ainda não foi salvo
- **WHEN** o escritor observa a seção **Personagens**
- **THEN** **Novo personagem** fica desabilitado e nenhuma associação é tentada
  (RF021-RN003, RF021-CA005)

### Requirement: Criar mundo a partir do livro
A seção **Worldbuilding** do livro SHALL oferecer a ação **Novo mundo**, que
SHALL abrir o formulário global completo em overlay e, ao salvar, SHALL criar o
mundo e a sua localidade raiz, associá-lo ao livro e ativar a aba do mundo
recém-criado (RF021-TL002, RF021-TL003, RF021-FL002, RF021-RN001, RF021-RN002,
RF021-RN004, RF021-CA003).

#### Scenario: Criar e associar mundo
- **GIVEN** o livro está salvo e a seção **Worldbuilding** está aberta
- **WHEN** o escritor aciona **Novo mundo**, informa o Nome e salva
- **THEN** o mundo é criado com a localidade raiz, o vínculo com o livro é
  gravado e a aba do novo mundo fica ativa (RF021-FL002, RF021-CA003)

#### Scenario: Mundo no estado vazio
- **GIVEN** o livro não tem nenhum mundo associado
- **WHEN** o escritor abre a seção **Worldbuilding**
- **THEN** o estado vazio oferece **Novo mundo** além de **Associar mundos**
  (RF021-TL002, RF021-CA001)

### Requirement: Overlay reutiliza o formulário global
O overlay SHALL reutilizar os formulários globais de Personagem e Mundo, sem
duplicar campos ou validações, SHALL cobrir toda a janela com o fundo do tema
para indicar que é uma nova tela, e SHALL participar da guarda de alterações
pendentes do RF020; cancelar sem dados não cria registros e cancelar com dados
sujos SHALL pedir confirmação (RF021-TL003, RF021-FL003, RF021-RN001,
RF021-RN006, RF021-CA004).

#### Scenario: Overlay cobre a página
- **GIVEN** o escritor abriu o overlay de criação
- **WHEN** observa a tela
- **THEN** o formulário aparece sobre um fundo do tema que cobre toda a janela,
  sem deixar os componentes flutuando sobre a página do livro (RF021-TL003)

#### Scenario: Cancelar overlay limpo
- **GIVEN** o overlay de criação está aberto sem alterações
- **WHEN** o escritor aciona **Voltar**
- **THEN** o overlay fecha e nenhum registro é criado ou associado
  (RF021-FL003, RF021-CA004)

#### Scenario: Cancelar overlay com alterações
- **GIVEN** o escritor preencheu o Nome no overlay e não salvou
- **WHEN** aciona **Voltar**
- **THEN** a modal **Continuar editando / Sair sem salvar** do RF020 aparece e
  o overlay só fecha após a escolha (RF021-RN006, RF021-CA004)

### Requirement: Ações existentes continuam disponíveis
O sistema SHALL manter **Adicionar Personagens** e **Associar mundos** para
registros já cadastrados e SHALL manter a criação das entradas e mapas dentro da
aba do mundo; este requisito cria somente o Mundo e as associações
(RF021-RN005, RF021-CA006).

#### Scenario: Associar registros existentes
- **GIVEN** existem personagens e mundos na biblioteca global
- **WHEN** o escritor usa **Adicionar Personagens** ou **Associar mundos**
- **THEN** os fluxos existentes continuam funcionando (RF021-CA006)

#### Scenario: Entradas continuam na aba do mundo
- **GIVEN** um mundo recém-criado foi associado ao livro
- **WHEN** o escritor abre a aba desse mundo
- **THEN** as seis categorias e os Mapas continuam disponíveis com os controles
  de criação existentes (RF021-RN005)

### Requirement: Falha de associação preserva o registro global
Se o registro for criado mas a associação falhar, o sistema SHALL fechar o
overlay, SHALL manter o registro na biblioteca global e SHALL informar o erro,
orientando o uso de **Adicionar Personagens** ou **Associar mundos**
(RF021-FL004, RF021-CA007).

#### Scenario: Associação recusada
- **GIVEN** o formulário foi salvo e a associação ao livro falha
- **WHEN** o overlay é fechado
- **THEN** o personagem ou mundo continua na biblioteca global e a seção exibe
  um aviso útil para associá-lo manualmente (RF021-FL004, RF021-CA007)
