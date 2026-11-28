## MODIFIED Requirements

### Requirement: Lista de personagens com busca e visualização
A tela principal de Personagens SHALL listar os personagens cadastrados, permitindo **alternar entre a exibição em cards e em lista**, **buscar pelo nome** pela barra de busca, **filtrar por livro** com as opções **Todos os livros**, **Sem livro** e cada livro cadastrado, **iniciar a inclusão de um novo personagem** e SHALL exibir no rodapé de cada card a **quantidade de livros** aos quais o personagem está vinculado — **0 livros** quando não houver — em vez de um valor fixo. **Todos os livros** SHALL incluir os personagens sem vínculo; **Sem livro** SHALL mostrar somente os não vinculados; um livro específico SHALL mostrar somente os personagens associados a ele; o filtro SHALL combinar com a busca (RF004-TL001, RF004-CA004, RF004-CA005, RF004-CA006, RF004-CA010, RF004-RN010, RF014-TL007, RF014-RN015, RF014-CA018).

#### Scenario: Alternar entre cards e lista
- **GIVEN** a tela principal de Personagens está aberta com personagens cadastrados
- **WHEN** o escritor alterna o modo de exibição
- **THEN** os personagens são apresentados em cards ou em lista, conforme a escolha (RF004-CA004)

#### Scenario: Buscar personagem pelo nome
- **GIVEN** existem personagens cadastrados com nomes distintos
- **WHEN** o escritor digita parte de um nome na barra de busca
- **THEN** a lista exibe somente os personagens cujo nome corresponde ao texto, ignorando diferenças entre maiúsculas e minúsculas (RF004-CA006)

#### Scenario: Iniciar a inclusão de um personagem
- **GIVEN** a tela principal de Personagens está aberta
- **WHEN** o escritor aciona a opção de novo personagem
- **THEN** a tela de detalhe é aberta vazia, pronta para o cadastro (RF004-CA005)

#### Scenario: Quantidade de livros no card
- **GIVEN** um personagem está vinculado a dois livros e outro não tem vínculo
- **WHEN** o escritor abre a tela principal de Personagens em cards
- **THEN** o rodapé do card do primeiro mostra **2 livros** e o do segundo mostra **0 livros**, refletindo os vínculos reais (RF014-TL007, RF014-RN015, RF014-CA018)

#### Scenario: Filtrar por livro
- **GIVEN** existem dois livros cadastrados e personagens vinculados a eles
- **WHEN** o escritor escolhe um livro no campo **Filtrar por livro**
- **THEN** a lista mostra somente os personagens associados àquele livro (RF004-CA010, RF004-RN010)

#### Scenario: Personagens sem livro
- **GIVEN** existe personagem sem vínculo com nenhum livro
- **WHEN** o escritor escolhe **Sem livro** no filtro
- **THEN** aparecem somente os personagens sem vínculo; em **Todos os livros** eles também aparecem junto com os vinculados (RF004-CA010, RF004-RN010)

#### Scenario: Busca combinada com o filtro de livro
- **GIVEN** o escritor selecionou um livro no filtro e digitou parte de um nome
- **WHEN** a lista é atualizada
- **THEN** aparecem somente os personagens daquele livro cujo nome corresponde à busca (RF004-CA006, RF004-CA010, RF004-RN010)

#### Scenario: Livro sem personagens
- **GIVEN** existe um livro cadastrado sem personagens associados
- **WHEN** o escritor o seleciona no filtro
- **THEN** a lista mostra o estado vazio de personagens, sem erro (RF004-CA010)

#### Scenario: Filtro sem livros cadastrados
- **GIVEN** não existe nenhum livro cadastrado
- **WHEN** o escritor abre o campo **Filtrar por livro**
- **THEN** o controle permanece desabilitado exibindo **Nenhum livro cadastrado** (RF004-CA010)
