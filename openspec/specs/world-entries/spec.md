# world-entries Specification

## Purpose
TBD - created by archiving change rf008-entradas-mundo. Update Purpose after archive.
## Requirements
### Requirement: Entradas do Mundo vinculadas a um mundo global
O sistema SHALL permitir cadastrar entradas vinculadas a um **Mundo global** (RF007), organizadas por tipo: **Localidades**, **Raças e Povos**, **Artefatos**, **Armas**, **Eventos** e **Sistemas**. Cada entrada pertence obrigatoriamente a um `mundo_id` e NÃO existe de forma global compartilhada entre mundos.

#### Scenario: RF008-CA001 - Entradas pertencem ao mundo
- **WHEN** uma entrada for criada ou consultada
- **THEN** ela SHALL estar vinculada a exatamente um `mundo_id` válido de `mundo_global`
- **AND** não SHALL existir mecanismo de compartilhamento global entre mundos neste requisito.

### Requirement: Abas de entradas na tela de detalhe do Mundo
Na tela `TelaMundo`, após as abas **Dados gerais** e **Imagem do mundo**, o sistema SHALL exibir as abas **Localidades**, **Raças e Povos**, **Artefatos**, **Armas**, **Eventos** e **Sistemas**, no mesmo padrão visual das abas já existentes.

#### Scenario: RF008-CA002 - Abas adicionadas
- **WHEN** o escritor abrir a tela de detalhe de um Mundo
- **THEN** as seis abas de entradas SHALL aparecer após as abas já existentes
- **AND** a navegação entre abas SHALL seguir o padrão já utilizado.

### Requirement: Listagem em tabela com paginação e ação Editar
Cada aba de sub-entidade SHALL exibir uma tabela com os itens cadastrados para aquele mundo, contendo pelo menos o **Nome** e as colunas mais relevantes, com **paginação**, botão **Novo(a) <entidade>** e ação **Editar** por item; a aba **Localidades** SHALL ser a exceção e exibir a **árvore** do RF018, com **Nova Localidade**, ação **Editar** por nó, contador de filhos e **paginação de 20 em 20 localidades sem cortar subárvores**.

#### Scenario: RF008-CA003 - Tabela com paginação e Editar
- **WHEN** o escritor acessar uma aba de entrada com itens cadastrados, exceto **Localidades**
- **THEN** os itens SHALL ser exibidos em tabela com paginação
- **AND** SHALL existir ação **Editar** por item
- **AND** SHALL existir o botão **Novo(a) <entidade>**.

#### Scenario: RF018-CA001 - Localidades em árvore
- **WHEN** o escritor acessar a aba **Localidades**
- **THEN** os itens SHALL ser exibidos em árvore, com paginação de 20 em 20 e os controles sempre visíveis
- **AND** SHALL existir o botão **Nova Localidade** e ação **Editar** por nó (RF018-TL001, RF018-CA001, RF018-CA019)

### Requirement: Janela responsiva para inclusão e edição
A inclusão e edição de qualquer entrada SHALL ocorrer em **janela responsiva (modal/diálogo)** com botões **Salvar** e **Cancelar**, rolagem interna quando necessário, validação de campos obrigatórios e adaptação ao tamanho da tela.

#### Scenario: RF008-CA004 - Janela responsiva
- **WHEN** o escritor clicar em **Novo(a) <entidade>** ou em **Editar**
- **THEN** uma janela responsiva SHALL ser aberta com os campos da sub-entidade
- **AND** SHALL conter botões **Salvar** e **Cancelar**
- **AND** SHALL ter rolagem interna quando o conteúdo não couber
- **AND** SHALL validar os campos obrigatórios ao salvar.

### Requirement: Mundo deve estar salvo para criar ou editar entradas
Para criar ou editar qualquer entrada, o **Mundo** SHALL estar salvo no banco. Enquanto o mundo não estiver salvo, os botões de inclusão SHALL ficar desabilitados com aviso orientativo.

#### Scenario: RF008-CA005 - Botões desabilitados enquanto não salvo
- **WHEN** a tela estiver aberta para um **Novo mundo** ainda não salvo
- **THEN** os botões de inclusão nas abas de entradas SHALL ficar desabilitados
- **AND** SHALL ser exibido um aviso orientativo informando que o mundo precisa estar salvo.

### Requirement: Nome obrigatório em todas as sub-entidades
O campo **Nome** SHALL ser obrigatório em **Localidades**, **Raças e Povos**, **Artefatos**, **Armas**, **Eventos** e **Sistemas**. Não SHALL ser possível salvar sem Nome.

#### Scenario: RF008-CA006 - Nome obrigatório
- **WHEN** o escritor tentar salvar uma entrada sem preencher o **Nome**
- **THEN** a aplicação SHALL impedir a gravação
- **AND** SHALL informar que o **Nome** é obrigatório.

### Requirement: Campos específicos por sub-entidade
O sistema SHALL aceitar os campos definidos para cada sub-entidade: **Localidades** (Nome obrigatório, Descrição, História, **Tipo da Localidade**, **Imagem** e **Fica dentro de**); **Raças e Povos** (Nome obrigatório, Descrição, Características, Forças, Fraquezas); **Artefatos** (Nome obrigatório, Descrição, Poder, Funcionamento, Limitações, Custo de aquisição); **Armas** (Nome obrigatório, Descrição, Dano, Funcionamento, Limitações, Custo de aquisição); **Eventos** (Nome obrigatório, Descrição, Data **texto livre**, Impacto); **Sistemas** (Nome obrigatório, Descrição, Tipo em lista fechada, Regras).

#### Scenario: RF008-CA007 - Campos por entidade
- **WHEN** forem exibidos os formulários de cada sub-entidade
- **THEN** SHALL aparecer os campos conforme o requisito
- **AND** o campo **Data** de **Evento** SHALL aceitar **texto livre**
- **AND** o campo **Tipo** de **Sistema** SHALL ter os valores **Magia**, **Energia** ou **Combate**.

#### Scenario: RF018-CA005 - Campos novos da Localidade
- **WHEN** o escritor abrir a janela de uma **Localidade**
- **THEN** SHALL ver **Tipo da Localidade**, **Imagem** e **Fica dentro de**, além de Nome, Descrição e História (RF018-TL002, RF018-RN002)

### Requirement: Regras ordenadas para Sistemas
Para **Sistemas**, SHALL existir uma lista de **Regras** gerenciável. Cada regra SHALL ter descrição obrigatória. O escritor SHALL poder **adicionar, remover e reordenar** as regras, e a **ordem** SHALL ser preservada.

#### Scenario: RF008-CA008 - Gerenciar regras ordenadas
- **WHEN** o escritor editar ou criar um **Sistema**
- **THEN** a janela SHALL permitir adicionar, remover e reordenar regras
- **AND** cada regra SHALL possuir descrição obrigatória
- **AND** a ordem das regras SHALL ser preservada ao salvar e ao exibir.

### Requirement: Migração v5 aditiva
O esquema SHALL ser evoluído por **migração versionada aditiva (v5)**, criando as tabelas das seis sub-entidades e `sistema_regra`, sem recriar nem apagar dados dos requisitos anteriores.

#### Scenario: RF008-CA009 - Migração aditiva sem perda
- **WHEN** um banco existente (RF001–RF007) for aberto
- **THEN** a migração v5 SHALL ser aplicada
- **AND** os dados existentes SHALL permanecer intactos
- **AND** as novas tabelas SHALL estar disponíveis.

### Requirement: Sem exclusão e sem associação a livros/capítulos neste requisito
A **exclusão** de entradas SHALL NOT fazer parte deste requisito. A **associação** dessas entradas a capítulos ou a utilização em livros SHALL NOT fazer parte deste requisito.

#### Scenario: RF008-CA010 - Escopo restrito
- **WHEN** forem implementadas as funcionalidades deste requisito
- **THEN** NÃO SHALL existir comando de exclusão de entradas
- **AND** NÃO SHALL existir associação entre entradas e livros/capítulos neste requisito.

### Requirement: Localidades com imagem, tipo e hierarquia
O sistema SHALL exibir a categoria **Localidades** como uma **árvore expansível** com a localidade raiz do tipo **Mundo** fixa no topo e sem **Editar** — cada nó com miniatura da imagem ou, sem imagem, o **ícone do Tipo da Localidade** no estilo do **Tipo do Mundo** no mesmo quadradinho, **Nome**, **Tipo** e contador de filhos, filhos indentados e ordem alfabética por nível —, SHALL permitir **Nova Localidade** e **Editar**, com toda localidade tendo um pai do mesmo mundo e a raiz como pai padrão, e a janela da localidade SHALL ter **Tipo da Localidade** (lista fechada de 49 valores em ordem alfabética + **Não definido**, acrescida dos dez tipos internos do RF025 quando a localidade já é um corpo celeste), **Variante do desenho** (quatro opções fixas do tipo interno, gravadas em `localidade.variante`), **Imagem** (JPG/PNG/WEBP até 4 MB, copiada para `<app_data_dir>/localidades/`) e **Fica dentro de** (localidade pai do mesmo mundo, obrigatória, com a raiz do mundo), recusando ciclos no domínio e a edição da própria raiz (RF018-TL001 a RF018-TL003, RF018-FL001 a RF018-FL005, RF018-RN003 a RF018-RN006, RF018-CA001 a RF018-CA011, RF018-CA020, RF025-TL007, RF025-TL009, RF025-RN002, RF025-RN011, RF025-RN014, RF025-CA007, RF025-CA013).

#### Scenario: Árvore com vários níveis
- **GIVEN** o mundo tem a Cidade **Porto**, o Bairro **Centro** dentro dela e a Casa **Solar** dentro do bairro
- **WHEN** o escritor abre a aba **Localidades**
- **THEN** vê **Porto** no primeiro nível, **Centro** indentada abaixo e **Solar** no nível seguinte (RF018-TL001, RF018-CA001, RF018-CA002)

#### Scenario: Raiz do mundo
- **GIVEN** o mundo **Ravória** foi salvo
- **WHEN** o escritor abre a aba **Localidades**
- **THEN** vê **Ravória** no topo com o tipo **Mundo**, sem **Editar**, e todas as outras localidades abaixo dela (RF018-TL001, RF018-RN003, RF018-CA020)

#### Scenario: Nó com vários filhos
- **GIVEN** a Cidade **Porto** contém a Taverna **O Lobo** e a Loja **Armazém do Sal**
- **WHEN** o escritor observa o nó **Porto**
- **THEN** as duas sublocalidades aparecem abaixo dele, em ordem alfabética, e o contador mostra **2** (RF018-RN003, RF018-RN005, RF018-CA002, RF018-CA003)

#### Scenario: Expandir e recolher
- **GIVEN** a árvore está expandida
- **WHEN** o escritor clica na seta de **Porto**
- **THEN** a subárvore é recolhida e, ao clicar de novo, expandida, sem gravar nada (RF018-TL001, RF018-FL003, RF018-CA004)

#### Scenario: Tipo da localidade
- **GIVEN** a janela de nova localidade está aberta
- **WHEN** o escritor abre o campo **Tipo da Localidade**
- **THEN** vê os 49 tipos previstos, em ordem alfabética, mais **Não definido**, que vem selecionado (RF018-TL002, RF018-RN002, RF018-CA005)

#### Scenario: Imagem válida
- **GIVEN** a localidade já está salva
- **WHEN** o escritor envia um PNG de 1 MB
- **THEN** o arquivo é copiado para `localidades/`, a prévia aparece na modal e a miniatura aparece na árvore (RF018-TL002, RF018-TL003, RF018-RN001, RF018-CA006, RF018-CA007)

#### Scenario: Imagem inválida
- **GIVEN** a janela de localidade está aberta
- **WHEN** o escritor escolhe um arquivo de 5 MB ou um PDF
- **THEN** a aplicação recusa com mensagem útil e nada é copiado (RF018-RN001, RF018-CA006)

#### Scenario: Localidade sem imagem
- **GIVEN** uma localidade não tem imagem
- **WHEN** o escritor observa a árvore
- **THEN** o quadradinho antes do nome mostra o ícone do **Tipo da Localidade** no estilo do **Tipo do Mundo**; tipos sem glifo e **Não definido** continuam com o quadrado vazio (RF018-TL003, RF018-CA007)

#### Scenario: Corpo celeste na árvore
- **GIVEN** o escritor criou uma **Lua** pelo mapa de Sistema Planetário com a variante **Gelada**
- **WHEN** ele abre a aba **Localidades**
- **THEN** a **Lua** aparece com o desenho da variante escolhida e os seus dados de Localidade (RF025-TL007, RF025-RN002, RF025-RN011, RF025-RN014, RF025-CA007, RF025-CA013)

#### Scenario: Editar a variante pela árvore
- **GIVEN** um corpo celeste está na árvore
- **WHEN** o escritor abre **Editar** e escolhe outra variante
- **THEN** a árvore, o mapa, o livro e o PDF passam a usar o novo desenho (RF025-TL009, RF025-RN014, RF025-CA013)

#### Scenario: Escolher o pai
- **GIVEN** o mundo tem **Porto** e **Centro** (dentro de Porto)
- **WHEN** o escritor edita **Centro** e abre **Fica dentro de**
- **THEN** a lista mostra a raiz do mundo e as localidades do mesmo mundo com o caminho, e não mostra **Centro** nem os seus descendentes (RF018-TL002, RF018-CA008)

#### Scenario: Ciclo recusado
- **GIVEN** **Porto** contém **Centro**
- **WHEN** o escritor tenta colocar **Porto** dentro de **Centro**
- **THEN** o domínio recusa a gravação com erro próprio e a árvore não muda (RF018-RN004, RF018-FL005, RF018-CA009)

#### Scenario: Mover uma subárvore
- **GIVEN** **Centro** tem a Casa **Solar** dentro
- **WHEN** o escritor muda o pai de **Centro** para outra cidade
- **THEN** **Centro** e **Solar** passam juntos para o novo nível (RF018-FL002, RF018-CA010)

#### Scenario: Pai de outro mundo
- **GIVEN** existem dois mundos com localidades
- **WHEN** o escritor tenta usar como pai uma localidade de outro mundo
- **THEN** o domínio recusa e nada é gravado (RF018-RN003, RF018-CA011)

#### Scenario: Raiz não editável
- **GIVEN** a localidade raiz do mundo existe
- **WHEN** o domínio recebe uma tentativa de salvar a raiz pela modal
- **THEN** devolve erro e a raiz continua igual (RF018-RN003, RF018-CA020)

#### Scenario: Outras categorias continuam em tabela
- **GIVEN** o mundo tem Raças e Povos, Artefatos e Sistemas
- **WHEN** o escritor abre essas categorias
- **THEN** elas continuam na tabela paginada com paginação e **Editar** (RF018-RN007, RF018-CA014)

#### Scenario: Localidade antiga após a migração
- **GIVEN** um banco v18 com uma localidade sem tipo nem imagem
- **WHEN** o banco migra para a v19
- **THEN** a localidade fica com **Não definido**, sem imagem e na raiz, e os tipos novos passam a ser aceitos (RF018-RN002, RF018-RN006, RF018-CA015)

#### Scenario: Seletor comum sem tipos internos
- **GIVEN** a janela de nova localidade comum está aberta
- **WHEN** o escritor abre o campo **Tipo da Localidade**
- **THEN** os dez tipos do Sistema Planetário não aparecem; eles só são oferecidos pela paleta do mapa (RF025-RN002, RF025-CA003)

### Requirement: Sistema Estelar como nó do mundo
O sistema SHALL aceitar a Localidade interna do tipo **Sistema Estelar** na árvore de Localidades, sempre como filha da raiz do mundo, SHALL exibi-la com o ícone próprio de sistema e o tipo **Sistema Estelar**, SHALL permitir renomeá-la e editar descrição/história/imagem, mas SHALL manter o tipo e o pai somente leitura, e SHALL permitir que os corpos celestes sejam seus filhos (RF025-TL010, RF025-RN017, RF025-CA016).

#### Scenario: Sistema na árvore
- **GIVEN** o mundo **Kepler** tem o sistema **Sistema Alpha**
- **WHEN** o escritor abre a aba **Localidades**
- **THEN** **Sistema Alpha** aparece no primeiro nível, abaixo da raiz, com o tipo **Sistema Estelar** e o ícone de sistema (RF025-TL010, RF025-RN017, RF025-CA016)

#### Scenario: Corpos dentro do sistema
- **GIVEN** o sistema tem a Estrela e três planetas
- **WHEN** o escritor expande o nó do sistema
- **THEN** a Estrela e os planetas aparecem indentados abaixo dele (RF025-RN017, RF025-CA016)

#### Scenario: Editar o sistema
- **GIVEN** o escritor abre **Editar** no nó do sistema
- **WHEN** ele tenta trocar o tipo ou o pai
- **THEN** o tipo e o pai estão em modo somente leitura; nome, descrição, história e imagem continuam editáveis (RF025-RN017, RF025-CA016)

### Requirement: Título da modal com o tipo
A modal de Localidade SHALL exibir no título **Nova/Editar + Tipo** quando o tipo estiver definido — **Nova Lua**, **Editar Lua**, **Editar Planeta Habitável**, **Editar Sistema Estelar**, **Nova Cidade** —, SHALL manter o mesmo texto no `aria-label` e SHALL cair para **Localidade** quando o tipo for **Não definido**; as demais entidades continuam usando o singular do cadastro (RF025-TL011, RF025-CA018).

#### Scenario: Corpo celeste novo
- **GIVEN** o escritor clica no desenho **Lua** da paleta
- **WHEN** a modal abre
- **THEN** o título é **Nova Lua** (RF025-TL011, RF025-CA018)

#### Scenario: Corpo celeste existente
- **GIVEN** existe um corpo **Planeta Habitável**
- **WHEN** o escritor o edita
- **THEN** o título é **Editar Planeta Habitável** (RF025-TL011, RF025-CA018)

#### Scenario: Localidade comum
- **GIVEN** a modal de Localidade comum está aberta com o tipo **Cidade**
- **WHEN** o escritor observa o título
- **THEN** vê **Nova Cidade** ou **Editar Cidade**; em **Não definido**, vê **Localidade** (RF025-TL011, RF025-CA018)

