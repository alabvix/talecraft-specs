# database-foundation Specification

## Purpose
TBD - created by archiving change rf003-infraestrutura-banco-dados. Update Purpose after archive.
## Requirements
### Requirement: SQLite embutido via rusqlite
O back-end Rust SHALL usar **SQLite** por meio da biblioteca **`rusqlite`**
compilada em modo **`bundled`** (o SQLite vai dentro do executável), de modo
que o aplicativo possa ser compilado e executado no Windows **sem instalação
separada do SQLite** e continue funcionando **offline** (RF003-CA001,
RF003-CA011).

#### Scenario: Aplicativo roda sem SQLite instalado
- **GIVEN** uma máquina Windows sem SQLite instalado separadamente
- **WHEN** o aplicativo é compilado e executado
- **THEN** o banco funciona normalmente, porque o SQLite está embutido no
  executável (RF003-CA001, RF003-CA011)

#### Scenario: Nenhuma dependência de rede
- **GIVEN** a máquina está sem conexão de internet
- **WHEN** o aplicativo abre o banco e executa operações
- **THEN** tudo funciona, pois o banco é local e não busca nada na rede
  (RF003-CA011)

### Requirement: Local persistente do banco
O aplicativo SHALL armazenar o arquivo do banco em um **diretório persistente
de dados da aplicação**, resolvido pelo próprio aplicativo (por exemplo, o
diretório de dados do app no Tauri) — **nunca** na pasta de instalação nem no
diretório de execução do Vite (RF003-CA003).

#### Scenario: Banco fica em diretório de dados do aplicativo
- **GIVEN** o aplicativo é executado
- **WHEN** o arquivo do banco é criado
- **THEN** ele é gravado em um diretório de dados persistente do aplicativo,
  fora da pasta de instalação (RF003-CA003)

### Requirement: Criação automática do banco
O aplicativo SHALL criar o arquivo do banco **automaticamente** na primeira
execução, caso o arquivo ainda não exista (RF003-CA002).

#### Scenario: Primeira execução cria o banco
- **GIVEN** o arquivo do banco ainda não existe
- **WHEN** o aplicativo inicia
- **THEN** o arquivo do banco é criado automaticamente (RF003-CA002)

### Requirement: Reuso do banco entre execuções
Nas execuções seguintes, o aplicativo SHALL **reutilizar** o banco existente,
**preservando os dados** gravados anteriormente (RF003-CA004).

#### Scenario: Dados preservados após reabrir
- **GIVEN** o aplicativo gravou um dado no banco em uma execução anterior
- **WHEN** o aplicativo é fechado e reaberto
- **THEN** o banco existente é reutilizado e o dado gravado continua presente
  (RF003-CA004)

### Requirement: Migrações versionadas na subida
A inicialização do banco e a aplicação de **migrações versionadas** SHALL
acontecer **automaticamente quando a aplicação sobe**, e a **tela de
carregamento (splash)** SHALL permanecer ativa enquanto isso acontece
(RF003-CA005).

#### Scenario: Migrações executam na inicialização
- **GIVEN** o aplicativo é iniciado
- **WHEN** a inicialização ocorre
- **THEN** o banco é inicializado e as migrações versionadas são aplicadas
  automaticamente nesse momento (RF003-CA005)

#### Scenario: Splash permanece durante a inicialização
- **GIVEN** o aplicativo está iniciando e o banco está sendo preparado
- **WHEN** a inicialização do banco ainda não terminou
- **THEN** a tela de carregamento (splash) permanece ativa até a inicialização
  concluir (RF003-CA005)

### Requirement: Migrações idempotentes e não destrutivas
As migrações SHALL ser aplicadas **somente quando necessárias** (isto é, quando
o esquema ainda não está na versão alvo), **sem recriar ou apagar dados
existentes** (RF003-CA006). Migrações que criam **tabelas de domínio** de
requisitos posteriores SHALL seguir a mesma regra: apenas **adicionam** tabelas e
colunas, nunca removem nem recriam dados já gravados (RF003-CA006, RF004-CA020).
O mesmo vale quando o requisito posterior precisa **ampliar uma restrição já
publicada** — como o `CHECK` dos tipos de relação —: a mudança SHALL entrar como
**novo passo de migração**, preservando os dados gravados, e **nunca** editando
um passo já publicado (RF005-RN010, RF005-CA015). A migração do domínio de
**mundos** SHALL seguir a mesma regra: a versão **v4** apenas acrescenta as
tabelas do mundo e dos seus gêneros, sem alterar as tabelas de personagens e
relações já publicadas (RF007-RN023, RF007-CA030).

#### Scenario: Banco já atualizado não é migrado de novo
- **GIVEN** o banco já está na versão de esquema mais recente
- **WHEN** o aplicativo inicia novamente
- **THEN** nenhuma migração é reaplicada e os dados existentes permanecem
  intactos (RF003-CA006)

#### Scenario: Migração não destrói dados
- **GIVEN** existe um dado gravado por uma versão anterior do esquema
- **WHEN** uma nova migração é aplicada
- **THEN** os dados existentes são preservados, sem recriação ou remoção de
  tabelas com dados (RF003-CA006)

#### Scenario: Migração de domínio apenas acrescenta o esquema
- **GIVEN** um banco já inicializado pelo RF003, com dados na infraestrutura
- **WHEN** o RF004 aplica a migração que cria as tabelas de personagens
- **THEN** as tabelas de domínio são acrescentadas por uma nova versão de
  esquema, e os dados anteriores permanecem intactos (RF004-CA020)

#### Scenario: Migração amplia restrição sem perder dados
- **GIVEN** um banco criado no RF004, com o `CHECK` de oito tipos e personagens
  e relações já gravados
- **WHEN** o RF005 aplica a migração que amplia a lista de tipos para dez
- **THEN** o esquema passa a aceitar os tipos novos e os personagens e relações
  existentes permanecem intactos (RF005-RN010, RF005-CA015)

#### Scenario: Banco do RF004 aceita os tipos novos após migrar
- **GIVEN** um banco do RF004 foi migrado para o esquema do RF005
- **WHEN** uma relação com o tipo Irmão/Irmã ou Aprendiz é gravada
- **THEN** a gravação é aceita, pois o `CHECK` do esquema foi ampliado
  (RF005-RN010, RF005-CA015)

#### Scenario: Migração de mundos preserva personagens e relações
- **GIVEN** um banco criado no RF006, com personagens, retratos e relações
  familiares gravados
- **WHEN** o RF007 aplica a migração v4 que cria as tabelas de mundos
- **THEN** as tabelas de mundos são acrescentadas e os personagens, retratos e
  relações existentes permanecem intactos (RF007-RN023, RF007-CA030)

#### Scenario: Banco do RF006 aceita mundos após migrar
- **GIVEN** um banco do RF006 foi migrado para o esquema do RF007
- **WHEN** um mundo com Tipo de Mundo e Gêneros válidos é gravado
- **THEN** a gravação é aceita, pois a migração v4 acrescentou as tabelas e as
  restrições do domínio de mundos (RF007-RN023, RF007-CA030)

### Requirement: Conexão gerenciada pelo back-end
A conexão com o banco SHALL ser gerenciada **exclusivamente pelo back-end
Rust**, que expõe operações ao front-end por **comandos Tauri**; o front-end
React SHALL **não** acessar o SQLite diretamente (RF003-CA007).

#### Scenario: Front-end não acessa o banco diretamente
- **GIVEN** o front-end React precisa de dados do banco
- **WHEN** ele obtém esse resultado
- **THEN** isso acontece por meio de um comando Tauri, e não por acesso direto
  ao SQLite a partir do React (RF003-CA007)

### Requirement: Operação de teste de comunicação
O back-end SHALL disponibilizar uma **operação de teste** acessível pelo
front-end para **validar a comunicação com o banco de dados**
(RF003-CA008).

#### Scenario: Teste de comunicação com o banco
- **GIVEN** o aplicativo está em execução com o banco aberto
- **WHEN** o front-end invoca a operação de teste
- **THEN** o back-end responde confirmando que o banco respondeu corretamente
  (RF003-CA008)

### Requirement: Tratamento de falhas do banco
Falhas de **abertura, criação ou migração** do banco SHALL ser tratadas e
retornar **mensagens de erro úteis para diagnóstico**, **sem encerrar
silenciosamente** a aplicação (RF003-CA009).

#### Scenario: Falha ao abrir o banco informa o motivo
- **GIVEN** o banco não pode ser aberto, criado ou migrado (por exemplo,
  caminho sem permissão de escrita)
- **WHEN** o aplicativo tenta inicializar o banco
- **THEN** a falha é tratada e retorna uma mensagem de erro compreensível para
  diagnóstico, sem fechar silenciosamente (RF003-CA009)

### Requirement: Testes automatizados do banco
O projeto SHALL incluir **testes automatizados** que cubram a **criação do
banco**, a **execução das migrações**, a **persistência de dados** e o
**tratamento de falhas** (RF003-CA010).

#### Scenario: Testes cobrem o ciclo do banco
- **GIVEN** o projeto é compilado para testes
- **WHEN** os testes do back-end são executados
- **THEN** existem testes que verificam criação do banco, execução de
  migrações, persistência entre conexões e tratamento de falhas, e todos
  passam (RF003-CA010)

### Requirement: Sem entidades de negócio
Este requisito SHALL **não** introduzir entidades ou funcionalidades de negócio
(como livros, personagens ou capítulos): a infraestrutura é genérica e será
usada pelos requisitos posteriores (RF003-CA012). Essa restrição vale **para o
escopo do RF003**; requisitos posteriores SHALL acrescentar suas próprias
entidades por **migrações versionadas aditivas**, sem alterar a infraestrutura
criada aqui (RF003-CA012, RF004-CA020).

#### Scenario: Banco sem tabelas de domínio
- **GIVEN** a infraestrutura do banco foi implementada
- **WHEN** o esquema inicial é inspecionado
- **THEN** ele contém apenas o necessário para a infraestrutura e as migrações,
  sem tabelas de livros, personagens ou capítulos (RF003-CA012)

#### Scenario: Requisito de domínio acrescenta sua própria migração
- **GIVEN** a infraestrutura do banco já está implementada e validada
- **WHEN** um requisito de domínio precisa de tabelas próprias
- **THEN** ele as cria por uma nova migração versionada, sem modificar a
  migração original do RF003 (RF004-CA020)

### Requirement: Esquema de livros
O sistema SHALL criar, na migração **v7** aditiva, as tabelas `livro` e `livro_subgenero`, sem alterar os passos publicados da v1 à v6 e preservando os dados de bancos existentes (RF011-RN002, RF011-RN003, RF011-RN004, RF011-RN005, RF011-RN006, RF011-RN007).

#### Scenario: Banco v6 migra para v7
- **GIVEN** um banco criado e migrado até a v6 (RF010)
- **WHEN** o aplicativo abre o banco com o RF011
- **THEN** as tabelas `livro` e `livro_subgenero` são criadas e os dados anteriores permanecem intactos (RF011-RN007)

#### Scenario: Título único garantido pelo banco
- **GIVEN** a tabela `livro` existe
- **WHEN** o desenvolvedor inspeciona o esquema
- **THEN** `titulo` é `NOT NULL`, `UNIQUE` e `COLLATE NOCASE`, e as listas fechadas de gênero, faixa de público, idioma e subgênero têm `CHECK` (RF011-RN002 a RF011-RN006)

#### Scenario: Subgêneros pertencem ao livro
- **GIVEN** a tabela `livro_subgenero` existe
- **WHEN** um livro é gravado com subgêneros
- **THEN** cada subgênero é uma linha associada ao `livro_id`, com chave primária composta que impede repetição (RF011-RN004)

### Requirement: Migração v8 dos subgêneros de Fantasia
O sistema SHALL aplicar a migração **v8** aditiva, recriando `livro_subgenero` com o `CHECK` que inclui os doze subgêneros de **Fantasia**, sem editar o passo v7 e preservando os livros e subgêneros existentes (RF011-RN004).

#### Scenario: Banco v7 migra para v8
- **GIVEN** um banco na v7 com um livro e um subgênero de Fantasia já gravados
- **WHEN** o aplicativo abre o banco com este ajuste
- **THEN** a tabela `livro_subgenero` é recriada com o `CHECK` ampliado e o livro e o subgênero anterior continuam gravados (RF011-RN004)

#### Scenario: Novos subgêneros aceitos
- **GIVEN** um livro com Gênero Principal **Fantasia**
- **WHEN** o escritor grava **Grindark**, **Mitológica** ou **Espada e Feitiçaria**
- **THEN** o banco aceita os subgêneros e a leitura devolve a seleção (RF011-RN004, RF011-CA008)

#### Scenario: Subgênero fora da lista continua recusado
- **GIVEN** um livro com Gênero Principal **Fantasia**
- **WHEN** o escritor tenta gravar um subgênero que não pertence à lista de Fantasia
- **THEN** a gravação é recusada com mensagem útil (RF011-RN004)

### Requirement: Migração v9 do resumo e final do livro
O sistema SHALL acrescentar, na migração **v9** aditiva, as colunas `resumo` e `final_livro` à tabela `livro`, com texto vazio como padrão, sem editar passos publicados da v1 à v8 e preservando os dados de bancos existentes (RF012-RN002, RF012-CA007).

#### Scenario: Banco v8 migra para v9
- **GIVEN** um banco criado e migrado até a v8 (RF011)
- **WHEN** o aplicativo abre o banco com o RF012
- **THEN** as colunas `resumo` e `final_livro` são criadas e os livros, subgêneros e dados anteriores permanecem intactos (RF012-RN002, RF012-CA007)

#### Scenario: Livros existentes ganham texto vazio
- **GIVEN** um livro foi criado antes da v9, sem resumo nem final
- **WHEN** o banco migra para a v9
- **THEN** o livro passa a ter `resumo` e `final_livro` vazios, sem erro e sem conteúdo fictício (RF012-RN002, RF012-RN007, RF012-CA007)

#### Scenario: Textos pertencem ao livro
- **GIVEN** a tabela `livro` está na v9
- **WHEN** o escritor salva um livro com **Resumo** e **Final do Livro**
- **THEN** os dois textos ficam gravados nas colunas do mesmo registro do livro (RF012-RN003, RF012-CA003)

### Requirement: Migração v10 das abas narrativas
O sistema SHALL acrescentar, na migração **v10** aditiva, as colunas de texto e de listas fechadas das abas **Sinopse**, **Tema**, **Conflito** e **Voz Narrativa/Tom/Tempo** à tabela `livro` e SHALL criar a tabela filha `livro_humor`, sem editar passos publicados da v1 à v9 e preservando os dados de bancos existentes (RF013-RN003, RF013-CA010).

#### Scenario: Banco v9 migra para v10
- **GIVEN** um banco criado e migrado até a v9 (RF012)
- **WHEN** o aplicativo abre o banco com o RF013
- **THEN** as colunas novas e a tabela `livro_humor` são criadas e os livros, subgêneros, resumo, final e dados anteriores permanecem intactos (RF013-RN003, RF013-CA010)

#### Scenario: Livro existente ganha valores vazios
- **GIVEN** um livro foi criado antes da v10
- **WHEN** o banco migra para a v10
- **THEN** os textos novos ficam vazios, as listas ficam sem valor e o livro não tem nenhum humor, sem erro e sem conteúdo fictício (RF013-RN003, RF013-RN008, RF013-CA010)

#### Scenario: Humor múltiplo no esquema
- **GIVEN** a tabela `livro_humor` existe
- **WHEN** um livro é gravado com **Ironia** e **Sátira**
- **THEN** cada valor é uma linha associada ao `livro_id`, sem repetição do mesmo par (RF013-RN002, RF013-RN006, RF013-CA006)

#### Scenario: Valores fora das listas são recusados
- **GIVEN** o esquema da v10 está aplicado
- **WHEN** o desenvolvedor tenta gravar um humor ou um narrador fora das listas fechadas
- **THEN** o `CHECK` do SQLite recusa a gravação (RF013-RN002, RF013-RN005)

### Requirement: Migração v11 do período da história
O sistema SHALL acrescentar, na migração **v11** aditiva, as colunas `periodo_de` e `periodo_ate` à tabela `livro`, com texto vazio como padrão, sem editar passos publicados da v1 à v10 e preservando os dados de bancos existentes (RF011-RN018, RF011-CA023).

#### Scenario: Banco v10 migra para v11
- **GIVEN** um banco criado e migrado até a v10 (RF013)
- **WHEN** o aplicativo abre o banco com o ajuste do período
- **THEN** as colunas `periodo_de` e `periodo_ate` são criadas e os livros e dados anteriores permanecem intactos (RF011-RN018, RF011-CA023)

#### Scenario: Livro existente ganha período vazio
- **GIVEN** um livro foi criado antes da v11
- **WHEN** o banco migra para a v11
- **THEN** o livro passa a ter `periodo_de` e `periodo_ate` vazios, sem erro e sem conteúdo fictício (RF011-RN018)

#### Scenario: Período é texto livre
- **GIVEN** a tabela `livro` está na v11
- **WHEN** o escritor grava **De** = `Século XXII` e **Até** = `2189`
- **THEN** os dois valores ficam gravados no mesmo registro do livro (RF011-RN018, RF011-CA023)

### Requirement: Migração v12 dos personagens do livro
O sistema SHALL acrescentar, na migração **v12** aditiva, a tabela `livro_personagem` com o par `livro_id` + `personagem_id` como chave primária, referências ao livro e ao personagem global, `CHECK` do **Papel** e as colunas de texto do vínculo, sem editar passos publicados da v1 à v11 e preservando os dados de bancos existentes (RF014-RN006, RF014-RN007, RF014-CA013).

#### Scenario: Banco v11 migra para v12
- **GIVEN** um banco criado e migrado até a v11 (RF011/RF013)
- **WHEN** o aplicativo abre o banco com o RF014
- **THEN** a tabela `livro_personagem` é criada e os livros, subgêneros, abas narrativas, humor, personagens, relações, mundos, entradas e facções permanecem intactos (RF014-RN006, RF014-CA013)

#### Scenario: Livro existente começa sem elenco
- **GIVEN** um livro foi criado antes da v12
- **WHEN** o banco migra para a v12
- **THEN** o livro não tem nenhum personagem associado, sem erro e sem conteúdo fictício (RF014-RN012, RF014-CA013)

#### Scenario: Vínculo duplicado é recusado pelo esquema
- **GIVEN** a tabela `livro_personagem` existe e o par livro–personagem já foi gravado
- **WHEN** o desenvolvedor tenta inserir o mesmo par novamente
- **THEN** a chave primária composta recusa a gravação e o vínculo existente não é alterado (RF014-RN005, RF014-CA013)

#### Scenario: Papel fora da lista é recusado pelo esquema
- **GIVEN** o esquema da v12 está aplicado
- **WHEN** o desenvolvedor tenta gravar um **Papel** fora dos seis valores definidos e do valor vazio
- **THEN** o `CHECK` do SQLite recusa a gravação (RF014-RN004, RF014-CA008, RF014-CA013)

#### Scenario: Personagem em vários livros
- **GIVEN** um personagem global já está associado a um livro
- **WHEN** o mesmo personagem é associado a um segundo livro
- **THEN** existem dois vínculos distintos, um por livro, e a ficha global continua única (RF014-RN001, RF014-CA014)

#### Scenario: Referências exigem livro e personagem existentes
- **GIVEN** a tabela `livro_personagem` existe
- **WHEN** o desenvolvedor tenta gravar um vínculo com `livro_id` ou `personagem_id` inexistente
- **THEN** a chave estrangeira recusa a gravação (RF014-RN006)

### Requirement: Migração v13 dos papéis do vínculo
O sistema SHALL ampliar, na migração **v13** aditiva, o `CHECK` do **Papel** de `livro_personagem` para os treze valores definidos no RF014, recriando a tabela, copiando os vínculos existentes com os seus textos e recriando o índice por `personagem_id`, sem editar passos publicados da v1 à v12 (RF014-RN004, RF014-RN006, RF014-CA008, RF014-CA013).

#### Scenario: Banco v12 migra para v13
- **GIVEN** um banco na v12 com vínculos livro–personagem gravados
- **WHEN** o aplicativo abre o banco com o ajuste do RF014
- **THEN** a tabela `livro_personagem` passa a aceitar os treze papéis, e os vínculos, papéis e textos anteriores permanecem intactos (RF014-RN004, RF014-CA013)

#### Scenario: Papéis novos aceitos pelo esquema
- **GIVEN** o esquema da v13 está aplicado
- **WHEN** o desenvolvedor grava um vínculo com **Oponente**, **Confidente**, **Figurante**, **Coprotagonista**, **Mentor**, **Herói** ou **Vilão**
- **THEN** o `CHECK` do SQLite aceita cada um dos novos valores (RF014-RN004, RF014-CA008)

#### Scenario: Papel fora da lista continua recusado
- **GIVEN** o esquema da v13 está aplicado
- **WHEN** o desenvolvedor tenta gravar um **Papel** fora dos treze valores e do valor vazio
- **THEN** o `CHECK` do SQLite recusa a gravação (RF014-RN004, RF014-CA008)

#### Scenario: Chave composta e referências continuam valendo
- **GIVEN** a tabela `livro_personagem` foi recriada na v13
- **WHEN** o desenvolvedor tenta inserir o mesmo par livro–personagem ou uma referência inexistente
- **THEN** a chave primária composta ou a chave estrangeira recusa a gravação (RF014-RN005, RF014-RN006)

### Requirement: Migração v14 dos capítulos
O sistema SHALL acrescentar, na migração **v14** aditiva, as tabelas `capitulo` (livro, número inteiro único por livro, título, status, tipo, textos de planejamento, cenário e datas) e `capitulo_personagem` (personagem, evento e tipo de evento com `CHECK` da combinação), sem editar passos publicados da v1 à v13 e preservando os dados de bancos existentes (RF015-RN003, RF015-RN006, RF015-RN012, RF015-CA011).

#### Scenario: Banco v13 migra para v14
- **GIVEN** um banco na v13 com livros, personagens, vínculos de elenco e demais dados
- **WHEN** o aplicativo abre o banco com o RF015
- **THEN** as tabelas `capitulo` e `capitulo_personagem` são criadas e os dados anteriores permanecem intactos (RF015-RN006, RF015-CA011)

#### Scenario: Capítulo nasce com os padrões
- **GIVEN** o esquema da v14 está aplicado
- **WHEN** o desenvolvedor insere um capítulo apenas com o livro e o número
- **THEN** o status é **Esboço**, o tipo é **Não definido** e a data de criação é preenchida (RF015-RN002, RF015-RN004)

#### Scenario: Número único por livro
- **GIVEN** um livro já tem o capítulo de número 1
- **WHEN** o desenvolvedor tenta inserir outro capítulo de número 1 no mesmo livro
- **THEN** a chave única recusa a gravação; o mesmo número em outro livro é aceito (RF015-RN003, RF015-CA003)

#### Scenario: Par evento/tipo inválido é recusado
- **GIVEN** a associação capítulo–personagem existe
- **WHEN** o desenvolvedor tenta gravar **Ponto de Virada** com **Ascensão** ou **Neutro** com **Apogeu**
- **THEN** o `CHECK` do SQLite recusa a gravação (RF015-RN005, RF015-CA008, RF015-CA011)

#### Scenario: Referências exigem livro e personagem existentes
- **GIVEN** as tabelas da v14 existem
- **WHEN** o desenvolvedor tenta gravar um capítulo com livro inexistente ou uma associação com personagem inexistente
- **THEN** a chave estrangeira recusa a gravação (RF015-RN001, RF015-RN006)

### Requirement: Migração v15 do motivo do evento
O sistema SHALL acrescentar, na migração **v15** aditiva, a coluna `motivo` em `capitulo_personagem`, com texto livre e valor padrão vazio, sem recriar a tabela nem editar passos publicados da v1 à v14, preservando os capítulos, os personagens do arco e os dados dos livros (RF015-RN005, RF015-RN006, RF015-CA008, RF015-CA018).

#### Scenario: Banco v14 migra para v15
- **GIVEN** um banco na v14 com livros, capítulos e personagens do arco
- **WHEN** o aplicativo abre o banco com o ajuste do RF015
- **THEN** a coluna `motivo` é criada e os capítulos e vínculos anteriores permanecem intactos (RF015-RN006, RF015-CA018)

#### Scenario: Vínculo antigo ganha motivo vazio
- **GIVEN** um vínculo capítulo–personagem gravado antes da v15, com Evento e Tipo de Evento
- **WHEN** a migração v15 termina
- **THEN** o Evento e o Tipo de Evento continuam os mesmos e o **Motivo do Evento** fica vazio (RF015-RN005, RF015-CA018)

#### Scenario: Motivo é gravado e relido
- **GIVEN** a coluna `motivo` existe
- **WHEN** o desenvolvedor grava um texto no vínculo e lê de volta
- **THEN** o mesmo texto é devolvido, sem alterar o Evento nem o Tipo de Evento (RF015-RN005, RF015-CA008)

### Requirement: Migração v16 do motivo do tipo
O sistema SHALL acrescentar, na migração **v16** aditiva, a coluna `motivo_tipo` em `capitulo`, com texto livre e valor padrão vazio, sem recriar a tabela nem editar passos publicados da v1 à v15, preservando os capítulos, os personagens do arco e os dados dos livros (RF015-RN006, RF015-RN013, RF015-CA019).

#### Scenario: Banco v15 migra para v16
- **GIVEN** um banco na v15 com livros, capítulos e personagens do arco
- **WHEN** o aplicativo abre o banco com o ajuste do RF015
- **THEN** a coluna `motivo_tipo` é criada e os capítulos anteriores permanecem intactos (RF015-RN006, RF015-CA019)

#### Scenario: Capítulo antigo ganha motivo vazio
- **GIVEN** um capítulo gravado antes da v16, com Tipo definido
- **WHEN** a migração v16 termina
- **THEN** o Tipo continua o mesmo e o **Motivo do Tipo** fica vazio (RF015-RN013, RF015-CA019)

#### Scenario: Motivo do Tipo é gravado e relido
- **GIVEN** a coluna `motivo_tipo` existe
- **WHEN** o desenvolvedor grava um texto no capítulo e lê de volta
- **THEN** o mesmo texto é devolvido, sem alterar o Tipo nem os demais campos (RF015-RN013, RF015-CA019)

### Requirement: Migração v17 dos mundos do livro
O sistema SHALL evoluir o esquema para a **v17** por um passo **aditivo** que cria a tabela `livro_mundo` com a chave composta `(livro_id, mundo_id)`, a coluna `ordem` da associação, `criado_em`, chaves estrangeiras para `livro` e `mundo_global` e índice por `mundo_id`, sem recriar nem apagar tabelas existentes, e SHALL preservar livros, personagens, relações, mundos, entradas, facções, vínculos, capítulos e humor ao migrar de um banco v16 (RF017-RN011, RF017-CA020).

#### Scenario: Banco v16 migra para a v17
- **GIVEN** um banco na v16 com livros, personagens, mundos, entradas, facções, vínculos e capítulos
- **WHEN** o aplicativo abre e aplica as migrações
- **THEN** o esquema fica na v17, a tabela `livro_mundo` existe e nenhum dado anterior é perdido (RF017-RN011, RF017-CA020)

#### Scenario: Associação duplicada recusada
- **GIVEN** o livro e o mundo já estão associados
- **WHEN** uma segunda associação do mesmo par é tentada no banco
- **THEN** a chave composta recusa a duplicidade (RF017-RN004)

#### Scenario: Ordem preservada
- **GIVEN** dois mundos foram associados ao livro em sequência
- **WHEN** as associações são lidas
- **THEN** a coluna `ordem` devolve a sequência de associação (RF017-RN002)

### Requirement: Migração v18 das localidades
O sistema SHALL evoluir o esquema para a **v18** por um passo **aditivo** que acrescenta à tabela `localidade` as colunas `tipo` (texto com `DEFAULT 'Não definido'` e `CHECK` da lista fechada), `imagem` (caminho relativo, opcional) e `pai_id` (chave estrangeira para `localidade`, opcional), além de um índice por `pai_id`, sem recriar nem apagar tabelas; as localidades existentes SHALL ficar com **Não definido**, sem imagem e na raiz (RF018-RN006, RF018-CA015).

#### Scenario: Banco v17 migra para a v18
- **GIVEN** um banco na v17 com mundos, localidades, entradas, facções, livros, personagens, capítulos e associações
- **WHEN** o aplicativo abre e aplica as migrações
- **THEN** o esquema fica na v18, a coluna `tipo` vale **Não definido**, `imagem` e `pai_id` ficam nulos e nenhum dado anterior é perdido (RF018-RN006, RF018-CA015)

#### Scenario: Tipo inválido recusado pelo banco
- **GIVEN** a tabela `localidade` já está na v18
- **WHEN** uma gravação tenta um tipo fora da lista fechada
- **THEN** o `CHECK` do banco recusa o valor (RF018-RN002)

### Requirement: Migração v19 dos novos tipos de Localidade
O sistema SHALL evoluir o esquema para a **v19** recriando a tabela `localidade` com o `CHECK` ampliado aos **49** tipos, copiando todas as linhas com os mesmos `id` e recriando os índices, sem perder localidades, imagens, hierarquia, entradas, facções, livros, capítulos ou associações; as migrações SHALL rodar com as chaves estrangeiras desligadas e religá-las ao final (RF018-RN002, RF018-RN006, RF018-CA015).

#### Scenario: Banco v18 migra para a v19
- **GIVEN** um banco na v18 com localidades típadas e capítulos com cenário em localidades
- **WHEN** o aplicativo abre e aplica a v19
- **THEN** as localidades mantêm os ids e os tipos, a FK do cenário continua válida e nenhum dado é perdido (RF018-RN006, RF018-CA015)

#### Scenario: Tipos novos aceitos e inválidos recusados
- **GIVEN** a tabela `localidade` já está na v19
- **WHEN** uma localidade recebe **Igreja**, **Praça** ou **Estádio**
- **THEN** a gravação é aceita; um tipo fora da lista continua recusado pelo `CHECK` (RF018-RN002)

### Requirement: Migração v20 dos mapas
O sistema SHALL evoluir o esquema para a **v20** por um passo **aditivo** que cria `mapa` (mundo, nome, escala com `CHECK`, âncora opcional, fundo com `CHECK`, datas), `mapa_localidade` (chave composta mapa + localidade, posição), `mapa_forma` (pontos, rótulo, cor com `CHECK`, ordem) e `mapa_ligacao` (origem, destino, rótulo, estilo com `CHECK`, par único), com chaves estrangeiras e **cascata do mapa** para os filhos, sem recriar nem apagar tabelas existentes e sem perder dados (RF019-RN011, RF019-CA018).

#### Scenario: Banco v19 migra para a v20
- **GIVEN** um banco na v19 com mundos, localidades, entradas, facções, livros e capítulos
- **WHEN** o aplicativo abre e aplica as migrações
- **THEN** o esquema fica na v20, as quatro tabelas existem e nenhum dado anterior é perdido (RF019-RN011, RF019-CA018)

#### Scenario: Cascata do mapa
- **GIVEN** um mapa com posições, formas e ligações
- **WHEN** o mapa é excluído
- **THEN** os filhos saem por cascata e as localidades continuam (RF019-RN010, RF019-CA013)

#### Scenario: Escala e fundo inválidos
- **GIVEN** a tabela `mapa` já está na v20
- **WHEN** uma gravação tenta uma escala ou um fundo fora da lista
- **THEN** o `CHECK` do banco recusa o valor (RF019-RN002, RF019-RN004)

### Requirement: Migração v21 dos cômodos e portas
O sistema SHALL evoluir o esquema para a **v21** por um passo **aditivo** que acrescenta `largura` e `altura` (`REAL NOT NULL DEFAULT 120`) em `mapa_localidade` e cria `mapa_porta` (`mapa_id`, `localidade_id`, `lado` com `CHECK` em norte/sul/leste/oeste, `posicao` de 0 a 1 e `largura` positiva), com chaves estrangeiras, cascata do mapa e da localidade e sem recriar nem apagar tabelas existentes (RF019-RN022, RF019-CA027).

#### Scenario: Banco v20 migra para a v21
- **GIVEN** um banco na v20 com mapas, posições, formas e ligações
- **WHEN** o aplicativo abre e aplica as migrações
- **THEN** o esquema fica na v21, as posições antigas ganham 120 × 120 e nenhum dado é perdido (RF019-RN022, RF019-CA027)

#### Scenario: Lado inválido recusado
- **GIVEN** a tabela `mapa_porta` já está na v21
- **WHEN** uma gravação tenta um lado fora de norte/sul/leste/oeste ou uma posição fora de 0..1
- **THEN** o `CHECK` do banco recusa o valor (RF019-RN021, RF019-RN022)

#### Scenario: Cascata das portas
- **GIVEN** um mapa com cômodos e portas
- **WHEN** o mapa ou o cômodo é excluído
- **THEN** as portas saem por cascata e as localidades continuam (RF019-RN021, RF019-RN022)

### Requirement: Migração v22 da raiz do mundo
O sistema SHALL evoluir o esquema para a **v22** por um passo **aditivo** que recria `localidade` com o tipo interno **Mundo** no `CHECK` e a coluna `raiz` (`0/1`), insere uma raiz com o nome de cada mundo existente, reparenta as localidades sem pai para essa raiz e cria um índice único parcial de uma raiz por mundo, sem perder ids, imagens ou hierarquia das linhas existentes, e SHALL aplicar a **v23** corretiva que recria `capitulo` para `cenario_localidade_id` voltar a referenciar `localidade`, corrigindo bancos que ficaram com `localidade_antiga` (RF018-RN006, RF018-CA020).

#### Scenario: Banco v21 migra para a v22
- **GIVEN** um banco na v21 com mundos e localidades, algumas sem pai
- **WHEN** o aplicativo abre e aplica as migrações
- **THEN** o esquema fica na v22, cada mundo ganha uma raiz do tipo **Mundo** e as localidades sem pai passam a ser filhas dela (RF018-RN006, RF018-CA020)

#### Scenario: Uma raiz por mundo
- **GIVEN** o mundo já tem a sua raiz
- **WHEN** uma gravação tenta inserir outra linha com `raiz = 1` para o mesmo mundo
- **THEN** o índice único parcial recusa (RF018-RN003, RF018-CA020)

#### Scenario: Tipo Mundo no CHECK
- **GIVEN** a tabela `localidade` está na v22
- **WHEN** uma gravação insere o tipo **Mundo** para a raiz
- **THEN** o `CHECK` aceita; um tipo fora da lista continua recusado (RF018-RN002, RF018-RN006)

#### Scenario: Banco v22 com FK quebrada migra para a v23
- **GIVEN** um banco na v22 com `capitulo.cenario_localidade_id` referenciando `localidade_antiga`
- **WHEN** o aplicativo abre e aplica a v23
- **THEN** a FK volta a referenciar `localidade`, as linhas de capítulo são preservadas e a gravação de cenário volta a funcionar (RF018-RN006, RF018-CA020)

### Requirement: Migração v24 dos múltiplos cenários do capítulo
O sistema SHALL evoluir o esquema para a **v24** por um passo **aditivo** que cria a tabela `capitulo_cenario` com `capitulo_id`, `localidade_id` e `ordem`, chave primária composta, chaves estrangeiras para `capitulo` e `localidade` e índice por `localidade_id`, SHALL copiar para ela o valor existente de `capitulo.cenario_localidade_id` como primeira posição e SHALL manter a coluna antiga no esquema, sem perder capítulos, cenários ou hierarquia das localidades (RF017-RN015, RF017-CA023).

#### Scenario: Banco v23 migra para a v24
- **GIVEN** um banco na v23 com capítulos e a coluna `cenario_localidade_id`
- **WHEN** o aplicativo abre e aplica as migrações
- **THEN** o esquema fica na v24 com a tabela `capitulo_cenario` criada e os capítulos preservados (RF017-RN015, RF017-CA023)

#### Scenario: Cenário único copiado para a lista
- **GIVEN** um capítulo da v23 tem `cenario_localidade_id` apontando para uma localidade válida
- **WHEN** a migração v24 termina
- **THEN** a tabela `capitulo_cenario` tem uma linha para o capítulo e a localidade, na ordem 0, e o capítulo lê esse cenário na lista (RF017-RN015, RF017-CA023)

#### Scenario: Muitos cenários por capítulo
- **GIVEN** a tabela `capitulo_cenario` está na v24
- **WHEN** uma gravação tenta inserir o mesmo par capítulo–localidade duas vezes
- **THEN** a chave primária composta recusa a duplicata e a ordem das linhas válidas é preservada (RF017-RN015)

#### Scenario: Remoção de mundo limpa todos os cenários
- **GIVEN** um capítulo tem cenários em localidades de dois mundos do livro
- **WHEN** um dos mundos é removido do livro
- **THEN** somente os cenários daquele mundo saem na mesma transação, o capítulo continua com os cenários do outro mundo e a contagem informa capítulos distintos afetados (RF017-RN006, RF017-RN015, RF017-CA011)

### Requirement: Migração v25 dos gêneros, subgêneros e tipo de narrativa
O sistema SHALL evoluir o esquema para a **v25** por um passo **aditivo** que recria `livro` com o `CHECK` de `genero_principal` ampliado para **Ficção Científica**, **Terror**, **Fantasia**, **Aventura**, **Suspense** e **Thriller** e com a coluna anulável `tipo_narrativa` limitada a **Romance**, **Novela**, **Conto**, **Fábula** e **Mito**, e que recria `livro_subgenero` com o `CHECK` ampliado para a união dos subgêneros dos seis gêneros, copiando os livros, subgêneros, textos e datas existentes sem editar os passos publicados (RF011-RN003, RF011-RN004, RF011-RN019, RF011-CA007, RF011-CA008, RF011-CA024).

#### Scenario: Banco v24 migra para a v25
- **GIVEN** um banco na v24 com livros, subgêneros, humores, elenco e capítulos
- **WHEN** o aplicativo abre e aplica as migrações
- **THEN** o esquema fica na v25, os registros e os ids são preservados e os campos `tipo_narrativa` dos livros existentes ficam nulos (RF011-RN003, RF011-RN004, RF011-RN019)

#### Scenario: Novos gêneros e subgêneros aceitos
- **GIVEN** o esquema está na v25
- **WHEN** uma gravação insere os gêneros **Aventura**, **Suspense** e **Thriller** e os subgêneros novos de cada lista
- **THEN** o `CHECK` aceita; um gênero ou subgênero fora das listas continua recusado (RF011-RN003, RF011-RN004)

#### Scenario: Tipo de Narrativa restrito à lista
- **GIVEN** a tabela `livro` está na v25
- **WHEN** uma gravação tenta inserir um `tipo_narrativa` fora de **Romance**, **Novela**, **Conto**, **Fábula** e **Mito**
- **THEN** o `CHECK` recusa e a coluna aceita `NULL` para **Não definido** (RF011-RN019, RF011-CA024)

### Requirement: Migração v26 do texto do capítulo
O sistema SHALL evoluir o esquema para a **v26** por um passo **aditivo** que acrescenta a coluna `texto` em `capitulo` como `TEXT NOT NULL DEFAULT ''`, sem recriar a tabela e sem editar os passos publicados, preservando capítulos, personagens do arco, cenários e datas existentes (RF023-RN008, RF023-CA009).

#### Scenario: Banco v25 migra para a v26
- **GIVEN** um banco na v25 com um capítulo gravado
- **WHEN** o aplicativo abre e aplica as migrações
- **THEN** o esquema fica na v26, o capítulo mantém título, meta e datas e o novo campo `texto` começa vazio (RF023-RN008, RF023-CA009)

#### Scenario: Texto gravado na v26
- **GIVEN** o esquema está na v26
- **WHEN** o texto do capítulo é gravado e relido
- **THEN** o HTML é preservado exatamente, inclusive formatação e alinhamento (RF023-RN008, RF023-CA003)

### Requirement: Migração v27 do Sistema Planetário
O sistema SHALL aplicar a migração aditiva **v27**, que recria `localidade` para aceitar os dez tipos internos do Sistema Planetário e `mapa` para aceitar a escala **Sistema Planetário**, preservando ids, raiz, hierarquia, mapas, âncoras e os filhos de mapa, sem editar passos publicados e sem criar tabela nova (RF025-RN007, RF025-RN008, RF025-CA010).

#### Scenario: Banco da v26 migra para a v27
- **GIVEN** um banco na v26 com um mundo, a raiz, uma localidade filha, um mapa, um marcador e uma porta
- **WHEN** o banco é reaberto
- **THEN** a versão passa a ser 27 e todos os registros continuam com os mesmos ids (RF025-RN007, RF025-CA010)

#### Scenario: Tipos internos aceitos
- **GIVEN** um banco já na v27
- **WHEN** o domínio grava os dez tipos internos
- **THEN** o `CHECK` de `localidade` aceita todos e o `CHECK` de `mapa` aceita **Sistema Planetário** (RF025-RN001, RF025-RN002, RF025-RN007)

#### Scenario: Escala antiga continua válida
- **GIVEN** um mapa existente de **Mundo**, **Região**, **Cidade**, **Bairro** ou **Prédio/Casa**
- **WHEN** o banco migra para a v27
- **THEN** a escala e os filhos do mapa são preservados (RF025-RN012, RF025-CA010)

### Requirement: Migração v28 da variante do corpo celeste
O sistema SHALL aplicar a migração aditiva **v28**, acrescentando `variante TEXT NOT NULL DEFAULT ''` em `localidade` e preenchendo os corpos celestes existentes com a primeira variante do seu tipo, sem recriar a tabela e sem alterar localidades comuns (RF025-RN007, RF025-RN014, RF025-CA010).

#### Scenario: Banco da v27 migra para a v28
- **GIVEN** um banco na v27 com uma **Estrela** e uma **Lua** sem variante
- **WHEN** o banco é reaberto
- **THEN** a versão passa a ser 28 e a Estrela recebe `amarela` e a Lua recebe `rochosa` (RF025-RN014, RF025-CA010)

#### Scenario: Localidade comum continua vazia
- **GIVEN** uma localidade do tipo **Cidade**
- **WHEN** o banco migra para a v28
- **THEN** a coluna `variante` continua vazia e o tipo comum não muda (RF025-RN014, RF025-CA010)

### Requirement: Migração v29 do Sistema Estelar
O sistema SHALL aplicar a migração **v29**, que recria `localidade` para aceitar o tipo interno **Sistema Estelar**, cria um nó de sistema para cada mapa de **Sistema Planetário** que ainda não tem um, aponta a âncora do mapa para ele e reparenta os corpos daquele mapa, sem recriar `mapa` e sem perder ids, raiz, hierarquia, variantes ou filhos (RF025-RN007, RF025-RN017, RF025-CA010, RF025-CA016).

#### Scenario: Mapa legado sem sistema
- **GIVEN** um banco na v28 tem um mapa de Sistema Planetário com âncora vazia e dois corpos
- **WHEN** o banco é reaberto
- **THEN** a v29 cria um **Sistema Estelar** com o nome do mapa, aponta a âncora para ele e coloca os dois corpos como filhos (RF025-RN017, RF025-CA016)

#### Scenario: Vários mapas legados
- **GIVEN** o mesmo mundo tem dois mapas de Sistema Planetário
- **WHEN** o banco migra para a v29
- **THEN** cada mapa ganha o seu próprio sistema, ambos filhos da raiz, e cada corpo fica no sistema do seu mapa (RF025-RN017, RF025-CA016)

#### Scenario: Tipos antigos preservados
- **GIVEN** a v28 tem localidades comuns e corpos celestes
- **WHEN** a v29 recria `localidade`
- **THEN** ids, raiz, hierarquia, variantes e a FK de mapa/localidade continuam válidos (RF025-RN007, RF025-RN012, RF025-CA010)

### Requirement: Migração v30 do fundo do Sistema Planetário
O sistema SHALL aplicar a migração **v30**, que recria `mapa` para aceitar os fundos **negro** e **branco** além dos cinco fundos comuns, copia ids, mundo, nome, tipo, âncora, fundo e datas, recria o índice, normaliza mapas de **Sistema Planetário** que ainda usam um fundo comum para **negro** e SHALL manter o fundo das demais escalas (RF025-RN004, RF025-RN020, RF025-CA010, RF025-CA019).

#### Scenario: Banco da v29 migra para a v30
- **GIVEN** um banco na v29 com um mapa de Sistema Planetário em `papel` e uma Região em `grade`
- **WHEN** o banco é reaberto
- **THEN** a versão passa a ser 30, o Sistema Planetário fica em `negro` e a Região continua em `grade` (RF025-RN020, RF025-CA019)

#### Scenario: Fundo branco aceito
- **GIVEN** um mapa de Sistema Planetário na v30
- **WHEN** o escritor grava o fundo `branco`
- **THEN** o `CHECK` do banco aceita o valor (RF025-RN004, RF025-RN020)

#### Scenario: Fundo comum recusado no Sistema
- **GIVEN** um mapa de Sistema Planetário na v30
- **WHEN** o banco tenta gravar `papel`
- **THEN** o `CHECK` recusa o valor (RF025-RN004, RF025-CA019)

#### Scenario: Fundo do Sistema recusado nas outras escalas
- **GIVEN** um mapa de **Mundo** na v30
- **WHEN** o banco tenta gravar `negro` ou `branco`
- **THEN** o `CHECK` recusa o valor e os cinco fundos comuns continuam válidos (RF025-RN004, RF025-RN012)

### Requirement: Migração v31 do gênero Ficção Histórica
O sistema SHALL aplicar a migração aditiva **v31**, que recria `livro` para aceitar o gênero **Ficção Histórica** e `livro_subgenero` para aceitar **Aventura** e **Fantasia**, copia ids, todos os textos, `tipo_narrativa`, datas e subgêneros, recria o índice de subgêneros e preserva elenco, capítulos, humor e vínculos com mundos (RF011-RN003, RF011-RN004).

#### Scenario: Banco da v30 migra para a v31
- **GIVEN** um banco na v30 com um livro de **Fantasia**, tipo de narrativa **Conto** e um subgênero gravado
- **WHEN** o banco é reaberto
- **THEN** a versão passa a ser 31 e o livro, o tipo de narrativa e o subgênero continuam intactos (RF011-RN003, RF011-RN004)

#### Scenario: Gênero e subgêneros novos aceitos
- **GIVEN** o esquema está na v31
- **WHEN** o banco grava um livro de **Ficção Histórica** com os onze subgêneros do requisito
- **THEN** o `CHECK` aceita o gênero e todos os subgêneros (RF011-RN003, RF011-RN004)

#### Scenario: Valores fora das listas continuam recusados
- **GIVEN** o esquema está na v31
- **WHEN** o banco tenta gravar um gênero ou subgênero fora das listas fechadas
- **THEN** o `CHECK` recusa a gravação (RF011-RN003, RF011-RN004)

