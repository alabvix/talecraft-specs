# book-workspace Specification

## Purpose
A página do livro e a sua navegação: faixa do livro aberto, menu lateral próprio,
Painel do Livro, página **Dados do Livro** com Tab Panel e a aba **Dados Gerais**,
incluindo título único, gênero, subgêneros, faixa de público e idioma (RF011).
## Requirements
### Requirement: Página do livro aberta a partir de Meus Livros
O sistema SHALL abrir a página do livro ao acionar **+ Novo Livro** ou ao clicar em um card de livro, substituindo a casca da raiz pela faixa do livro aberto e pelo menu lateral do livro (RF011-TL001, RF011-FL001, RF011-FL003, RF011-RN001, RF011-CA001).

#### Scenario: Abrir a página em modo de criação
- **GIVEN** a tela Meus Livros está aberta
- **WHEN** o escritor clica em **+ Novo Livro**
- **THEN** a página do livro abre em modo de criação, sem modal e sem registro no banco (RF011-CA001, RF011-CA002)

#### Scenario: Abrir um livro existente
- **GIVEN** existe um livro cadastrado e visível em Meus Livros
- **WHEN** o escritor clica no card do livro
- **THEN** a página do livro abre no **Painel do Livro** com os dados gravados (RF011-CA006)

#### Scenario: Faixa do livro e retorno
- **GIVEN** um livro está aberto
- **WHEN** o escritor observa a faixa do livro ou clica em **Trocar livro**
- **THEN** a faixa mostra o nome do livro e **Livro aberto**, e o clique retorna a Meus Livros (RF011-TL001, RF011-CA012, RF011-CA020)

### Requirement: Menu lateral do livro
O sistema SHALL exibir o menu lateral do livro com o nome do livro como rótulo e os itens na ordem **Painel do Livro**, **Dados do Livro**, **Personagens**, **Capítulos**, **Worldbuilding**, grupo **Análise** com **Gráficos** e **Exportar**, e **Início — Sair do livro**; o item **Worldbuilding** SHALL exibir como subtítulo **Entradas de \<mundo\>** quando o livro tiver um mundo associado e **N mundos** quando tiver vários (RF011-TL002, RF011-RN011, RF011-CA012, RF017-TL006, RF017-CA016).

#### Scenario: Ordem dos itens
- **GIVEN** a página do livro está aberta
- **WHEN** o escritor lê o menu lateral
- **THEN** os itens aparecem exatamente na ordem definida, com **Análise** antes de **Gráficos** e **Exportar** e **Início** por último (RF011-CA012)

#### Scenario: Nome do livro no menu
- **GIVEN** um livro foi salvo com o título **A Órbita Silenciosa**
- **WHEN** a página do livro termina de carregar
- **THEN** o rótulo do menu, a faixa do livro e o breadcrumb exibem **A Órbita Silenciosa** (RF011-RN013)

#### Scenario: Subtítulo do Worldbuilding com um mundo
- **GIVEN** o livro tem o mundo **Kepler** associado
- **WHEN** o escritor lê o item **Worldbuilding** no menu lateral
- **THEN** o subtítulo mostra **Entradas de Kepler** (RF017-TL006, RF017-CA016)

#### Scenario: Subtítulo do Worldbuilding com vários mundos
- **GIVEN** o livro tem dois mundos associados
- **WHEN** o escritor lê o item **Worldbuilding** no menu lateral
- **THEN** o subtítulo mostra **2 mundos** (RF017-TL006, RF017-CA016)

### Requirement: Painel do Livro
O sistema SHALL exibir no **Painel do Livro** o título do livro, um subtítulo com os dados preenchidos, quatro métricas — **Personagens**, **Entradas de worldbuilding**, **Capítulos planejados** e **Planejamento concluído** —, a grade de módulos na ordem **Dados do Livro**, **Personagens**, **Capítulos**, **Worldbuilding**, **Gráficos** e **Exportar**, e o botão **Dados do livro**, sem dados fictícios do protótipo; as métricas **Personagens** e **Capítulos planejados** SHALL refletir os vínculos e capítulos reais, e **Entradas de worldbuilding** SHALL refletir as entradas dos mundos associados, com o módulo **Worldbuilding** mostrando a quantidade de mundos e o total de entradas; logo abaixo de **Módulos deste livro**, o Painel SHALL exibir o painel **Curva de Progressão por Capítulo** com o mesmo gráfico da seção **Gráficos** e, sem capítulos, o aviso **Ainda não existem dados** (RF011-TL003, RF011-CA013, RF011-CA019, RF011-CA023, RF014-RN011, RF015-RN008, RF017-TL006, RF017-RN010, RF017-CA015, RF016-TL006, RF016-RN011, RF016-CA016).

#### Scenario: Painel de um livro recém-criado
- **GIVEN** um livro foi criado apenas com o título
- **WHEN** o escritor abre o **Painel do Livro**
- **THEN** vê o título, as métricas **Personagens**, **Entradas de worldbuilding**, **Capítulos planejados** e **Planejamento concluído** com valor **0**, e os seis módulos (RF011-CA013, RF011-CA018)

#### Scenario: Ordem dos módulos
- **GIVEN** o **Painel do Livro** está aberto
- **WHEN** o escritor lê os cards de **Módulos deste livro**
- **THEN** a ordem é **Dados do Livro**, **Personagens**, **Capítulos**, **Worldbuilding**, **Gráficos** e **Exportar** (RF011-TL003, RF011-CA013, RF011-CA023)

#### Scenario: Atalho para Dados do Livro
- **GIVEN** o **Painel do Livro** está aberto
- **WHEN** o escritor clica em **Dados do livro**
- **THEN** a seção **Dados do Livro** é aberta (RF011-FL004, RF011-CA013)

#### Scenario: Métricas reais de personagens e capítulos
- **GIVEN** o livro tem personagens associados e capítulos cadastrados
- **WHEN** o escritor abre o **Painel do Livro**
- **THEN** **Personagens** e **Capítulos planejados** mostram os totais reais e os cards correspondentes também (RF014-RN011, RF015-RN008)

#### Scenario: Métricas reais de worldbuilding
- **GIVEN** o livro tem dois mundos associados, somando entradas nas seis categorias
- **WHEN** o escritor abre o **Painel do Livro**
- **THEN** **Entradas de worldbuilding** conta as entradas dos dois mundos e o módulo **Worldbuilding** mostra a quantidade de mundos e o total de entradas (RF017-TL006, RF017-RN010, RF017-CA015)

#### Scenario: Curva de Progressão no Painel com capítulos
- **GIVEN** o livro tem capítulos com tipos variados
- **WHEN** o escritor abre o **Painel do Livro**
- **THEN** vê, abaixo dos módulos, o painel **Curva de Progressão por Capítulo** com a mesma curva da seção Gráficos, os badges de ações e progresso, sem duplicar dados (RF016-TL006, RF016-RN011, RF016-CA016)

#### Scenario: Curva de Progressão no Painel sem capítulos
- **GIVEN** o livro não tem capítulos
- **WHEN** o escritor abre o **Painel do Livro**
- **THEN** o painel **Curva de Progressão por Capítulo** permanece visível e informa **Ainda não existem dados**, sem gráfico quebrado (RF016-TL006, RF016-RN011, RF016-CA016)

### Requirement: Dados do Livro com Tab Panel
O sistema SHALL exibir a página **Dados do Livro** com o componente reutilizável **Tab Panel**, com as abas **Dados Gerais**, **Resumo**, **Sinopse**, **Tema**, **Conflito** e **Voz Narrativa/Tom/Tempo** nesta ordem e **Dados Gerais** selecionada ao abrir; a aba **Dados Gerais** SHALL conter título, gênero principal, subgêneros, tipo de narrativa, faixa de público, idioma e o período da história (**De** e **Até**), com **De** e **Até** lado a lado e aceitando somente dígitos, embora o período seja gravado como texto; valores legados em texto livre SHALL ser exibidos intactos, sinalizados e convertidos apenas por ação explícita do escritor, sem filtro destrutivo no primeiro caractere digitado; o **Gênero Principal** SHALL oferecer, em ordem alfabética, **Aventura**, **Fantasia**, **Ficção Científica**, **Ficção Histórica**, **Suspense**, **Terror** e **Thriller**; o **Tipo de Narrativa** SHALL oferecer **Romance**, **Novela**, **Conto**, **Fábula** e **Mito** como lista opcional; a lista de subgêneros de **Fantasia** SHALL conter **Alta Fantasia**, **Fantasia Sombria**, **Distopia**, **Fantasia Urbana**, **Romantasia**, **Gótico**, **Baixa Fantasia**, **Grindark**, **Mitológica**, **Histórica**, **Científica**, **Espada e Feitiçaria**, **Épico**, **Sobrenatural**, **Político**, **Noir**, **Folk**, **Comédia** e **Adulto**; a lista de **Terror** SHALL conter **Psicológico**, **Sobrenatural**, **Gótico**, **Cósmico**, **Slasher**, **Gore**, **Folk**, **Noir**, **Comédia** e **Adulto**; **Aventura** SHALL conter **Épico**, **Sobrenatural**, **Político**, **Folk**, **Comédia** e **Histórico**; **Suspense** SHALL conter **Político**, **Noir**, **Psicológico**, **Sobrenatural**, **Cósmico** e **Adulto**; **Thriller** SHALL conter **Político**, **Noir**, **Psicológico**, **Slasher**, **Gore**, **Cósmico** e **Adulto**; **Ficção Histórica** SHALL conter **Adulto**, **Gótico**, **Aventura**, **Fantasia**, **Gore**, **Sobrenatural**, **Noir**, **Comédia**, **Político**, **Militar** e **Distopia**; a página SHALL ter somente a ação **Salvar**, sem o botão **Descartar** nem ação equivalente; a seleção de subgêneros SHALL ser preservada por gênero enquanto o livro não for salvo, e ao voltar a um gênero os subgêneros já marcados — inclusive os salvos — SHALL reaparecer selecionados (RF011-TL004, RF011-RN004, RF011-RN012, RF011-RN018, RF011-RN019, RF012-TL001, RF012-TL003, RF012-RN005, RF013-TL001, RF011-FL004, RF011-FL009, RF011-CA008, RF011-CA009, RF011-CA015, RF011-CA023, RF011-CA024, RF012-CA001, RF012-CA006, RF013-CA001).

#### Scenario: Seis abas na ordem
- **GIVEN** a página Dados do Livro está aberta
- **WHEN** o escritor lê o Tab Panel
- **THEN** vê **Dados Gerais**, **Resumo**, **Sinopse**, **Tema**, **Conflito** e **Voz Narrativa/Tom/Tempo**, nesta ordem, com **Dados Gerais** selecionada (RF013-TL001, RF013-CA001)

#### Scenario: Aba Dados Gerais
- **GIVEN** a página Dados do Livro está aberta
- **WHEN** o escritor observa o Tab Panel
- **THEN** a aba **Dados Gerais** está selecionada e o formulário correspondente é exibido (RF011-CA015, RF012-CA001)

#### Scenario: Listas fechadas
- **GIVEN** a aba **Dados Gerais** está aberta
- **WHEN** o escritor abre os controles de gênero, tipo de narrativa, faixa de público e idioma
- **THEN** vê exatamente as opções previstas no requisito (RF011-CA007, RF011-CA010, RF011-CA011, RF011-CA024)

#### Scenario: Período da história
- **GIVEN** a aba **Dados Gerais** está aberta
- **WHEN** o escritor observa o formulário
- **THEN** vê os campos **De** e **Até** lado a lado, como texto curto e opcionais (RF011-RN018, RF011-CA023)

#### Scenario: Período aceita somente dígitos
- **GIVEN** a aba **Dados Gerais** está aberta
- **WHEN** o escritor digita ou cola letras, espaços ou sinais em **De** ou **Até**
- **THEN** o campo mantém somente os dígitos do valor informado e o texto permanece opcional (RF011-RN018, RF011-CA023)

#### Scenario: Período legado preservado na edição
- **GIVEN** um livro gravado antes do ajuste com **De** “Século XXII” e **Até** “1921–1923”
- **WHEN** o escritor abre **Dados Gerais** e edita um dos campos
- **THEN** os valores antigos continuam exibidos e sinalizados, o texto não é apagado pela digitação e o aviso oferece **Usar 1921**, **Usar 1923** e **Limpar** (RF011-RN018)

#### Scenario: Subgêneros filtrados pelo gênero
- **GIVEN** a aba **Dados Gerais** está aberta
- **WHEN** o escritor escolhe **Ficção Científica**, **Fantasia**, **Terror**, **Aventura**, **Suspense**, **Thriller** ou **Ficção Histórica**
- **THEN** a seleção múltipla de subgêneros mostra apenas a lista daquele gênero (RF011-CA008)

#### Scenario: Subgêneros de Fantasia ampliados
- **GIVEN** o escritor escolhe **Fantasia** como Gênero Principal
- **WHEN** observa a seleção múltipla de subgêneros
- **THEN** vê os dezenove valores da lista de Fantasia, incluindo **Gótico**, **Baixa Fantasia**, **Grindark**, **Mitológica**, **Histórica**, **Científica**, **Espada e Feitiçaria**, **Épico**, **Sobrenatural**, **Político**, **Noir**, **Folk**, **Comédia** e **Adulto** (RF011-RN004, RF011-CA008)

#### Scenario: Subgêneros de Aventura, Suspense e Thriller
- **GIVEN** o escritor escolhe **Aventura**, **Suspense** ou **Thriller**
- **WHEN** observa a seleção múltipla de subgêneros
- **THEN** vê exatamente a lista daquele gênero, com **Histórico** em Aventura, **Sobrenatural** em Suspense e **Slasher** e **Gore** em Thriller (RF011-RN004, RF011-CA008)

#### Scenario: Subgêneros de Ficção Histórica
- **GIVEN** o escritor escolhe **Ficção Histórica**
- **WHEN** observa a seleção múltipla de subgêneros
- **THEN** vê os onze valores **Adulto**, **Gótico**, **Aventura**, **Fantasia**, **Gore**, **Sobrenatural**, **Noir**, **Comédia**, **Político**, **Militar** e **Distopia** (RF011-RN004, RF011-CA008)

#### Scenario: Tipo de Narrativa opcional
- **GIVEN** a aba **Dados Gerais** está aberta
- **WHEN** o escritor abre o controle **Tipo de Narrativa**
- **THEN** vê **Não definido**, **Romance**, **Novela**, **Conto**, **Fábula** e **Mito**, e pode deixar o campo sem valor (RF011-RN019, RF011-CA024)

#### Scenario: Voltar ao gênero preserva os subgêneros salvos
- **GIVEN** um livro salvo com **Ficção Científica** e os subgêneros **Hard SciFi** e **Space Opera** marcados
- **WHEN** o escritor troca para **Terror** e volta para **Ficção Científica** sem salvar
- **THEN** **Hard SciFi** e **Space Opera** continuam marcados (RF011-CA009)

#### Scenario: Seleção pendente de outro gênero é preservada
- **GIVEN** o escritor marcou **Gótico** em **Terror** sem salvar
- **WHEN** troca para **Ficção Científica** e volta para **Terror**
- **THEN** **Gótico** continua marcado (RF011-FL009)

#### Scenario: Gravar somente o gênero atual
- **GIVEN** o escritor trocou o gênero e marcou subgêneros do novo gênero
- **WHEN** clica em **Salvar**
- **THEN** somente os subgêneros do gênero atual são gravados e os dos outros gêneros não vão para o banco (RF011-RN004, RF011-CA009)

#### Scenario: Página sem Descartar
- **GIVEN** a página Dados do Livro está aberta
- **WHEN** o escritor procura as ações da página
- **THEN** encontra somente **Salvar**, sem **Descartar** e sem ação equivalente (RF012-TL003, RF012-RN005, RF012-CA006)

### Requirement: Salvar o livro e os dados gerais
O sistema SHALL validar o título como obrigatório e único sem diferenciar maiúsculas, aceitar os demais campos como opcionais e gravar o livro, os subgêneros, o tipo de narrativa, o período da história, os textos das abas, as listas de voz narrativa e o humor em uma transação; período legado em texto livre SHALL ser preservado inalterado ao salvar, com aviso de que precisa ser ajustado, sem bloquear a gravação dos demais dados (RF011-FL002, RF011-RN002 a RF011-RN007, RF011-RN018, RF011-RN019, RF012-RN003, RF013-RN003, RF013-RN004, RF013-CA007, RF013-CA009).

#### Scenario: Título obrigatório
- **GIVEN** o livro está em modo de criação e o título está vazio
- **WHEN** o escritor clica em **Salvar**
- **THEN** uma mensagem útil é exibida e nenhum livro é criado (RF011-CA003)

#### Scenario: Título duplicado
- **GIVEN** já existe um livro chamado **A Órbita Silenciosa**
- **WHEN** o escritor tenta salvar **a órbita silenciosa**
- **THEN** uma mensagem útil é exibida e o segundo livro não é gravado (RF011-CA004)

#### Scenario: Criar e reabrir
- **GIVEN** o livro está em modo de criação com título válido e dados opcionais preenchidos
- **WHEN** o escritor clica em **Salvar**
- **THEN** o livro é criado, a faixa e o menu exibem o título e o livro aparece em Meus Livros para ser reaberto (RF011-CA005, RF011-CA006)

#### Scenario: Período da história gravado
- **GIVEN** o escritor preencheu **De** e **Até**
- **WHEN** clica em **Salvar**
- **THEN** os dois valores são gravados e relidos com o restante dos dados (RF011-RN018, RF011-CA023)

#### Scenario: Tipo de Narrativa gravado
- **GIVEN** o escritor escolheu **Conto** em **Tipo de Narrativa**
- **WHEN** clica em **Salvar** e reabre o livro
- **THEN** o valor continua selecionado e os livros sem escolha permanecem como **Não definido** (RF011-RN019, RF011-CA024)

#### Scenario: Período legado preservado ao salvar
- **GIVEN** um livro com período em texto livre, anterior ao ajuste numérico
- **WHEN** o escritor clica em **Salvar** sem corrigir o período
- **THEN** o texto antigo é preservado inalterado e um aviso informa que o período precisa ser ajustado para apenas números (RF011-RN018, RF011-CA023)

#### Scenario: Salvar todas as abas
- **GIVEN** o escritor preencheu campos em **Sinopse**, **Tema**, **Conflito** e **Voz Narrativa/Tom/Tempo**
- **WHEN** clica em **Salvar** estando em qualquer aba
- **THEN** os campos de todas as abas são gravados juntos (RF013-FL004, RF013-CA009)

#### Scenario: Rascunho descartado ao sair
- **GIVEN** o livro está em modo de criação sem nunca ter sido salvo
- **WHEN** o escritor clica em **Trocar livro** ou em **Início — Sair do livro**
- **THEN** nenhum registro é criado e a tela Meus Livros é exibida (RF011-RN008, RF011-CA020)

### Requirement: Seções do livro em requisito posterior
O sistema SHALL manter **Exportar** no menu lateral do livro e SHALL abrir, ao acioná-lo, uma tela informativa da seção, sem conteúdo de domínio e sem navegação para tela inexistente; **Personagens** SHALL ser entregue pelo RF014, **Capítulos** pelo RF015, **Gráficos** pelo RF016 e **Worldbuilding** pelo RF017, todos com seção real (RF011-TL006, RF011-RN010, RF011-CA014, RF014-CA001, RF015-CA001, RF016-CA001, RF017-CA001).

#### Scenario: Seção futura informativa
- **GIVEN** a página do livro está aberta
- **WHEN** o escritor clica em **Exportar**
- **THEN** a seção abre uma tela informativa, sem erro e sem tela em branco (RF011-CA014)

#### Scenario: Personagens, Capítulos, Gráficos e Worldbuilding fora das seções futuras
- **GIVEN** os RF014, RF015, RF016 e RF017 estão implementados
- **WHEN** o escritor clica em **Personagens**, **Capítulos**, **Gráficos** ou **Worldbuilding**
- **THEN** a seção abre o elenco, o quadro de capítulos, os gráficos ou os mundos associados, não a tela informativa (RF014-CA001, RF015-CA001, RF016-CA001, RF017-CA001)

#### Scenario: Sem conteúdo antecipado
- **GIVEN** os RF014, RF015, RF016 e RF017 estão implementados
- **WHEN** o desenvolvedor inspeciona a seção ainda futura
- **THEN** não há exportação de livro implementada (RF011-RN010, RF017-RN014)

### Requirement: Aba Resumo do livro
O sistema SHALL exibir, na página **Dados do Livro**, a aba **Resumo** depois de **Dados Gerais**, com os campos de texto longo **Resumo** e **Final do Livro**, ambos opcionais e com quebras de linha preservadas, gravados no registro do livro junto com os dados gerais e os subgêneros na mesma transação, mantendo a edição pendente ao alternar entre as abas (RF012-TL001, RF012-TL002, RF012-FL001 a RF012-FL004, RF012-RN001 a RF012-RN004, RF012-RN006, RF012-RN007, RF012-CA001 a RF012-CA005).

#### Scenario: Aba Resumo com os dois campos
- **GIVEN** a página Dados do Livro está aberta
- **WHEN** o escritor clica na aba **Resumo**
- **THEN** vê os campos **Resumo** e **Final do Livro** como texto longo, ambos vazios em um livro recém-criado (RF012-TL002, RF012-CA002, RF012-RN007)

#### Scenario: Abas na ordem definida
- **GIVEN** a página Dados do Livro está aberta
- **WHEN** o escritor lê o Tab Panel
- **THEN** as abas aparecem exatamente como **Dados Gerais** e **Resumo**, nesta ordem, com **Dados Gerais** selecionada (RF012-TL001, RF012-CA001)

#### Scenario: Alternar abas preserva a edição
- **GIVEN** o escritor digitou texto no **Resumo** sem salvar
- **WHEN** alterna para **Dados Gerais** e volta para **Resumo**
- **THEN** o texto digitado continua no campo (RF012-FL002, RF012-RN004, RF012-CA004)

#### Scenario: Gravar e reabrir o livro
- **GIVEN** o escritor preencheu **Resumo** e **Final do Livro**
- **WHEN** clica em **Salvar** e depois reabre o livro na aba **Resumo**
- **THEN** os dois textos aparecem exatamente como foram gravados, com as quebras de linha preservadas (RF012-FL001, RF012-FL003, RF012-RN001, RF012-RN003, RF012-CA003)

#### Scenario: Salvar a partir da aba Resumo
- **GIVEN** o escritor alterou o título em **Dados Gerais** e o resumo na aba **Resumo**
- **WHEN** clica em **Salvar** estando na aba **Resumo**
- **THEN** os dados gerais e os dois textos são gravados juntos (RF012-FL004, RF012-CA005)

#### Scenario: Resumo restrito a Dados do Livro
- **GIVEN** o livro foi salvo com **Resumo** e **Final do Livro** preenchidos
- **WHEN** o escritor observa o card em Meus Livros e o **Painel do Livro**
- **THEN** os textos não são exibidos fora da aba **Resumo** (RF012-RN006)

### Requirement: Abas Sinopse, Tema, Conflito e Voz Narrativa/Tom/Tempo
O sistema SHALL exibir, na página **Dados do Livro**, as abas **Sinopse**, **Tema**, **Conflito** e **Voz Narrativa/Tom/Tempo**, com os campos de texto **Sinopse Comercial**, **Sinopse Editorial**, **Tema Central**, **Subtemas**, **Nuvem de Palavras**, **Ponto de Conflito Principal**, **Polos de Conflito** e **Resolução do Conflito Principal**, opcionais e com quebras de linha preservadas, e as listas fechadas **Narrador**, **Tom**, **Tempo**, **Humor**, **Estilo** e **Ritmo**, em que **Humor** SHALL aceitar múltiplos valores e os demais um valor cada (RF013-TL002 a RF013-TL005, RF013-FL001 a RF013-FL005, RF013-RN001, RF013-RN002, RF013-RN006, RF013-RN007, RF013-CA002 a RF013-CA006).

#### Scenario: Aba Sinopse com dois textos longos
- **GIVEN** a página Dados do Livro está aberta
- **WHEN** o escritor clica na aba **Sinopse**
- **THEN** vê **Sinopse Comercial** e **Sinopse Editorial** como campos de texto longo, vazios em um livro recém-criado (RF013-TL002, RF013-CA002, RF013-RN008)

#### Scenario: Aba Tema com textos de tamanhos diferentes
- **GIVEN** a aba **Tema** está aberta
- **WHEN** o escritor observa os campos
- **THEN** **Tema Central** é texto curto e **Subtemas** e **Nuvem de Palavras** são texto médio (RF013-TL003, RF013-CA003, RF013-RN001)

#### Scenario: Aba Conflito com textos de tamanhos diferentes
- **GIVEN** a aba **Conflito** está aberta
- **WHEN** o escritor observa os campos
- **THEN** **Ponto de Conflito Principal** é texto curto, **Polos de Conflito** é texto longo e **Resolução do Conflito Principal** é texto médio (RF013-TL004, RF013-CA004, RF013-RN001)

#### Scenario: Listas fechadas de voz narrativa
- **GIVEN** a aba **Voz Narrativa/Tom/Tempo** está aberta
- **WHEN** o escritor abre os controles de **Narrador**, **Tom**, **Tempo**, **Estilo** e **Ritmo**
- **THEN** vê exatamente as opções previstas no requisito (RF013-TL005, RF013-RN002, RF013-CA005)

#### Scenario: Humor múltiplo
- **GIVEN** a aba **Voz Narrativa/Tom/Tempo** está aberta
- **WHEN** o escritor marca **Ironia** e **Sátira** em **Humor** e clica em **Salvar**
- **THEN** os dois valores são gravados juntos, sem repetição (RF013-FL005, RF013-RN002, RF013-RN006, RF013-CA006)

#### Scenario: Alternar abas preserva a edição
- **GIVEN** o escritor digitou uma sinopse e selecionou um narrador sem salvar
- **WHEN** alterna para **Tema** e volta para **Sinopse**
- **THEN** a sinopse e o narrador continuam preenchidos (RF013-FL002, RF013-CA008)

#### Scenario: Gravar e reabrir as quatro abas
- **GIVEN** o escritor preencheu as abas **Sinopse**, **Tema**, **Conflito** e **Voz Narrativa/Tom/Tempo**
- **WHEN** clica em **Salvar** e reabre o livro
- **THEN** cada aba mostra os valores gravados, com as quebras de linha preservadas (RF013-FL001, RF013-FL003, RF013-RN001, RF013-CA007)

#### Scenario: Salvar a partir de uma aba nova
- **GIVEN** o escritor preencheu **Conflito** e depois **Voz Narrativa/Tom/Tempo**
- **WHEN** clica em **Salvar** estando na última aba
- **THEN** os campos de **Conflito** e das demais abas também são gravados (RF013-FL004, RF013-CA009)

#### Scenario: Conteúdo restrito a Dados do Livro
- **GIVEN** o livro foi salvo com sinopses, tema e conflito preenchidos
- **WHEN** o escritor observa o card em Meus Livros e o **Painel do Livro**
- **THEN** esses textos não são exibidos fora das abas de **Dados do Livro** (RF013-RN007)

### Requirement: Personagens do livro
O sistema SHALL substituir a tela informativa da seção **Personagens** pela listagem dos personagens associados ao livro, em **cards** (padrão) ou **lista**, com o botão **Adicionar Personagens**, a modal de seleção múltipla com **busca por nome** e **grade paginada**, **Associar** e **Fechar**, a recusa de vínculo duplicado, o estado vazio e a exigência de livro salvo; os **cards** SHALL exibir no máximo cinco por tela, com rolagem horizontal para os demais, e a **lista** SHALL exibir cinco personagens por página, com **Anterior**, **Próxima** e a indicação da página atual; cada card e cada linha SHALL mostrar **Qtd Capítulos** e **Capítulos** com os números em ordem, e o card/linha do personagem selecionado SHALL ficar destacado (RF014-TL001 a RF014-TL003, RF014-FL001, RF014-FL002, RF014-FL005, RF014-RN001, RF014-RN005, RF014-RN008, RF014-RN009, RF014-RN012, RF014-RN014, RF014-CA001 a RF014-CA006, RF014-CA011, RF014-CA012, RF014-CA015, RF014-CA020, RF014-CA022, RF014-CA023).

#### Scenario: Seção Personagens com conteúdo
- **GIVEN** um livro salvo com personagens associados
- **WHEN** o escritor clica em **Personagens** no menu do livro
- **THEN** a seção lista o elenco do livro em cards, não a tela informativa de requisito posterior (RF014-TL001, RF014-CA001)

#### Scenario: Cards em faixa horizontal
- **GIVEN** o livro tem mais de cinco personagens associados
- **WHEN** o escritor observa a visualização em **Cards**
- **THEN** vê no máximo cinco cards por tela e uma barra de rolagem horizontal para os demais, com retrato, nome, **Papel** do vínculo, **Qtd Capítulos** e **Capítulos** (RF014-TL001, RF014-CA006, RF014-CA020, RF014-CA023)

#### Scenario: Lista paginada
- **GIVEN** o livro tem mais de cinco personagens associados
- **WHEN** o escritor alterna para **Lista**
- **THEN** vê cinco personagens na primeira página, a indicação **Página 1 de N** e os botões **Anterior** e **Próxima**, com as colunas **Personagem**, **Papel**, **Qtd Capítulos** e **Capítulos**; avançar mostra os próximos cinco e desabilita **Próxima** na última página (RF014-TL001, RF014-CA006, RF014-CA020, RF014-CA023)

#### Scenario: Capítulos por personagem
- **GIVEN** um personagem aparece nos capítulos 1 e 3 do livro
- **WHEN** o escritor observa o card e a linha desse personagem
- **THEN** vê **Qtd Capítulos: 2** e **Capítulos: 1,3**; sem capítulos, vê **0** e **—** (RF014-CA023)

#### Scenario: Destaque do selecionado
- **GIVEN** o escritor clica em um personagem
- **WHEN** o detalhe abre abaixo da grade/lista
- **THEN** o card ou a linha daquele personagem fica destacado e o destaque acompanha a troca de personagem ou o fechamento (RF014-CA022)

#### Scenario: Estado vazio do elenco
- **GIVEN** um livro salvo sem personagens associados
- **WHEN** o escritor abre a seção **Personagens**
- **THEN** vê o estado vazio, o botão **Adicionar Personagens** e a orientação para adicionar personagens (RF014-TL001, RF014-RN012, RF014-CA006)

#### Scenario: Abrir a modal de seleção
- **GIVEN** a seção **Personagens** está aberta com o livro salvo e a biblioteca global tem personagens
- **WHEN** o escritor clica em **Adicionar Personagens**
- **THEN** a modal mostra os personagens em uma grade paginada, com caixa de seleção, retrato, nome, o campo de busca por nome e os botões **Associar** e **Fechar** (RF014-TL003, RF014-RN014, RF014-CA003)

#### Scenario: Busca por nome na modal
- **GIVEN** a modal de seleção está aberta
- **WHEN** o escritor digita parte do nome no campo de busca
- **THEN** a grade mostra somente os personagens cujo nome contém o texto, sem diferenciar maiúsculas, e volta para a primeira página (RF014-TL003, RF014-RN014, RF014-CA003)

#### Scenario: Paginação da grade
- **GIVEN** a biblioteca global tem mais personagens do que cabem em uma página da grade
- **WHEN** o escritor avança para a próxima página
- **THEN** vê os personagens seguintes, com o número da página e o total, e as marcações feitas na página anterior continuam selecionadas (RF014-TL003, RF014-RN014, RF014-CA003)

#### Scenario: Personagem já associado
- **GIVEN** um personagem já está associado ao livro
- **WHEN** o escritor abre a modal de seleção
- **THEN** o personagem aparece com o selo **Já associado** e a caixa de seleção não pode ser marcada (RF014-TL003, RF014-RN005, RF014-CA003, RF014-CA005)

#### Scenario: Associar vários personagens
- **GIVEN** a modal de seleção está aberta com personagens ainda não associados
- **WHEN** o escritor marca dois ou mais personagens e clica em **Associar**
- **THEN** todos os vínculos são criados, a modal fecha e a lista do elenco é atualizada (RF014-FL001, RF014-CA004)

#### Scenario: Sem personagens selecionados
- **GIVEN** a modal de seleção está aberta sem nenhum personagem marcado
- **WHEN** o escritor clica em **Associar**
- **THEN** uma mensagem útil é exibida e nenhum vínculo é criado (RF014-TL003, RF014-CA012)

#### Scenario: Duplicidade recusada
- **GIVEN** um personagem já está associado ao livro
- **WHEN** a tentativa de associação chega ao domínio com esse personagem
- **THEN** nenhum segundo vínculo é criado, os personagens novos da mesma seleção são associados e uma mensagem informa quais já estavam no livro (RF014-FL002, RF014-RN005, RF014-CA005)

#### Scenario: Sem personagens globais
- **GIVEN** a biblioteca global não tem nenhum personagem
- **WHEN** o escritor clica em **Adicionar Personagens**
- **THEN** a modal mostra o estado vazio com orientação para cadastrar personagens na biblioteca global, e **Fechar** funciona (RF014-TL003, RF014-CA011)

#### Scenario: Busca sem resultado
- **GIVEN** a modal de seleção está aberta com personagens na biblioteca global
- **WHEN** o escritor busca um nome que não existe
- **THEN** a modal informa que nenhum personagem corresponde à busca, sem erro e sem apagar a seleção já marcada (RF014-TL003, RF014-RN014, RF014-CA003)

#### Scenario: Livro ainda não salvo
- **GIVEN** a página do livro está em modo de criação, sem registro no banco
- **WHEN** o escritor abre a seção **Personagens**
- **THEN** o botão **Adicionar Personagens** está desabilitado e uma mensagem orienta a salvar o livro antes (RF014-TL002, RF014-FL005, RF014-RN008, RF014-CA002)

#### Scenario: Sem ação de desvincular
- **GIVEN** a seção **Personagens** está aberta com o elenco do livro
- **WHEN** o escritor procura as ações de cada personagem
- **THEN** não encontra botão, ícone ou ação para desvincular o personagem do livro (RF014-RN009, RF014-CA015)

### Requirement: Capítulos do livro
O sistema SHALL substituir a tela informativa da seção **Capítulos** pelo quadro de planejamento do livro, com as quatro colunas de status **Esboço**, **Rascunho**, **Revisão** e **Finalizado**, cada uma com tamanho fixo, contador, rolagem interna, ordenação por **Número** ou **Data de Criação** (ascendente/descendente) e o botão **Adicionar Capítulo** no rodapé; **Novo Capítulo** no cabeçalho SHALL criar no **Esboço**, os rodapés SHALL criar no status da coluna, o clique em um capítulo SHALL abrir o painel de edição abaixo do quadro, organizado em quatro abas — **Dados do Capítulo**, com **Número**, **Título**, **Status**, **Tipo**, **Motivo do Tipo**, **Meta**, **Cenário Worldbuilding**, **Cenário Descritivo** e **Resumo**; **Dados Complementares**, com **Foreshadowing**, **Plot Twist**, **Cliffhanger**, **Punch** e **K.O**; **Personagens do Capítulo**, com cada personagem precedido de uma miniatura quadrada do retrato (ou um quadrado vazio do mesmo tamanho) e exibido como **Nome - Papel** a partir do **Papel** do vínculo do RF014 (ou **Não definido**), com **Evento**, **Tipo de Evento** e **Motivo do Evento** por personagem; e **Escrita**, com o editor de texto rico do RF023 (RF023-TL001) —, com **Salvar** no cabeçalho comum às quatro abas, o **Motivo do Tipo** e a **Meta** como textos de duas linhas, o **Cenário Descritivo** em duas linhas, o **K.O** ao lado do **Punch** e com a mesma altura dele, o **Cenário Worldbuilding** aceitando **um ou mais** cenários com a lista de selecionados e **Remover**, a ajuda do **Tipo** em linhas separadas para Ação, Suspensão, Direto e Indireto, as ajudas do **Evento** e do **Tipo de Evento** no padrão do **?** do Tipo e o arrastar SHALL mudar o status do capítulo (RF015-TL001 a RF015-TL008, RF015-FL001 a RF015-FL005, RF015-RN001 a RF015-RN018, RF015-CA001 a RF015-CA026).

#### Scenario: Quadro com os quatro status
- **GIVEN** um livro salvo sem capítulos
- **WHEN** o escritor abre **Capítulos**
- **THEN** vê as quatro colunas vazias, com contador, rolagem e **Adicionar Capítulo** no rodapé, não a tela informativa (RF015-TL001, RF015-TL002, RF015-CA001, RF015-CA002, RF015-CA015)

#### Scenario: Colunas de tamanho fixo
- **GIVEN** o quadro está aberto com capítulos nas colunas
- **WHEN** o escritor rola o corpo de uma coluna
- **THEN** o cabeçalho e o rodapé permanecem no lugar e os cards rolam dentro do tamanho fixo da coluna (RF015-TL002, RF015-CA002)

#### Scenario: Ordenação independente por coluna
- **GIVEN** uma coluna tem capítulos com números e datas de criação diferentes
- **WHEN** o escritor escolhe **Número** ou **Data de Criação** e a direção no cabeçalho daquela coluna
- **THEN** somente aquela coluna é reordenada, sem afetar as demais (RF015-TL003, RF015-FL005, RF015-CA003)

#### Scenario: Novo Capítulo cria no Esboço
- **GIVEN** a seção está aberta em um livro salvo
- **WHEN** o escritor clica em **Novo Capítulo**
- **THEN** o capítulo é criado no **Esboço**, com o próximo número, e o painel de edição abre para ele (RF015-TL004, RF015-FL001, RF015-CA004)

#### Scenario: Adicionar Capítulo no rodapé da coluna
- **GIVEN** o quadro está aberto
- **WHEN** o escritor clica em **Adicionar Capítulo** no rodapé de **Rascunho**, **Revisão** ou **Finalizado**
- **THEN** o capítulo é criado naquele status e o painel de edição abre para ele (RF015-TL002, RF015-FL002, RF015-CA005)

#### Scenario: Painel de edição com Salvar no cabeçalho
- **GIVEN** o quadro tem capítulos
- **WHEN** o escritor clica em um card
- **THEN** o painel abaixo mostra os dados do capítulo em edição, com **Salvar** no canto superior direito do cabeçalho e todos os campos do requisito (RF015-TL005, RF015-CA006)

#### Scenario: Painel em quatro abas
- **GIVEN** o painel de edição está aberto
- **WHEN** o escritor observa o painel
- **THEN** vê as abas **Dados do Capítulo**, **Dados Complementares**, **Personagens do Capítulo** e **Escrita**; a primeira mostra do **Número** ao **Resumo** sem os campos complementares, a segunda mostra **Foreshadowing**, **Plot Twist**, **Cliffhanger**, **Punch** e **K.O**, e a terceira mostra os personagens do arco, com o **Salvar** no cabeçalho nas quatro abas (RF015-TL005, RF015-TL008, RF015-RN014, RF015-CA020, RF015-CA025, RF023-TL001)

#### Scenario: Aba Dados Complementares
- **GIVEN** o painel de edição está aberto
- **WHEN** o escritor clica na aba **Dados Complementares**
- **THEN** vê os campos **Foreshadowing**, **Plot Twist**, **Cliffhanger**, **Punch** e **K.O**, com o **K.O** ao lado do **Punch** e a mesma altura dele, e nenhum campo estrutural do capítulo (RF015-TL008, RF015-RN018, RF015-CA025)

#### Scenario: Troca de aba preserva a edição pendente
- **GIVEN** o escritor digitou um valor em um campo da aba **Dados do Capítulo** ou **Dados Complementares**, ou alterou um personagem na aba **Personagens do Capítulo** sem salvar
- **WHEN** troca de aba e volta
- **THEN** o valor digitado continua no formulário e nada foi gravado antes do **Salvar** (RF015-RN014, RF015-CA020)

#### Scenario: Motivo do Tipo, Meta e Cenário Descritivo com duas linhas
- **GIVEN** o painel de edição está aberto na aba **Dados do Capítulo**
- **WHEN** o escritor observa os campos **Motivo do Tipo**, **Meta** e **Cenário Descritivo**
- **THEN** o **Motivo do Tipo** aparece logo abaixo do **Tipo** e os três campos usam textos de duas linhas, menores que a altura curta anterior, e **Salvar** e reabrir preserva o conteúdo digitado (RF015-TL005, RF015-RN013, RF015-CA018, RF015-CA019, RF015-CA021)

#### Scenario: K.O ao lado do Punch com a mesma altura
- **GIVEN** o painel de edição está aberto na aba **Dados Complementares**
- **WHEN** o escritor observa o formulário
- **THEN** o **K.O** aparece ao lado do **Punch**, com a mesma altura dele (RF015-TL005, RF015-TL008, RF015-CA018, RF015-CA025)

#### Scenario: Tipo com ajuda em linhas
- **GIVEN** o painel de edição está aberto
- **WHEN** o escritor abre o campo **Tipo**
- **THEN** vê **Não definido**, **Ação Direta**, **Ação Indireta**, **Suspensão Direta** e **Suspensão Indireta**, e o **?** explica Ação, Suspensão, Direto e Indireto em linhas separadas (RF015-TL006, RF015-RN004, RF015-CA007, RF015-CA018)

#### Scenario: Ajuda do Evento
- **GIVEN** o painel de edição está aberto na aba **Personagens do Capítulo** com um personagem adicionado
- **WHEN** o escritor passa o mouse ou foca o **?** do campo **Evento**
- **THEN** a ajuda explica **Ponto de Ligação** (acontecimento positivo de Ascensão ou negativo de Declínio que leva ao Ponto de Virada) e **Ponto de Virada** (**Apogeu** transforma positivamente, com exemplos, e **Queda** arrasa o personagem, com exemplos) (RF015-TL007, RF015-RN015, RF015-CA022)

#### Scenario: Ajuda do Tipo de Evento
- **GIVEN** o painel de edição está aberto na aba **Personagens do Capítulo** com um personagem adicionado
- **WHEN** o escritor passa o mouse ou foca o **?** do campo **Tipo de Evento**
- **THEN** a ajuda explica **Ascensão** e **Declínio** como os acontecimentos do Ponto de Ligação, **Apogeu** e **Queda** com os exemplos do Ponto de Virada e **Neutro** como sem alteração do arco, sem mudar o valor selecionado (RF015-TL007, RF015-RN015, RF015-CA022)

#### Scenario: Personagens do capítulo com evento e motivo
- **GIVEN** o livro tem personagens no elenco
- **WHEN** o escritor adiciona um personagem no capítulo na aba **Personagens do Capítulo**
- **THEN** escolhe **Evento** (Neutro, Ponto de Ligação ou Ponto de Virada), o **Tipo de Evento** compatível e preenche o **Motivo do Evento** abaixo do par, podendo remover o personagem do capítulo (RF015-RN005, RF015-CA008)

#### Scenario: Papel ao lado do nome
- **GIVEN** o livro tem um personagem com **Falso Antagonista** no vínculo e outro com **Não definido**
- **WHEN** o escritor adiciona os dois ao capítulo
- **THEN** a aba **Personagens do Capítulo** mostra **Nome - Falso Antagonista** e **Nome - Não definido**, com o papel somente leitura e sem alterar o vínculo do RF014 (RF015-TL005, RF015-RN016, RF015-CA023)

#### Scenario: Miniatura do retrato antes do nome
- **GIVEN** um personagem do capítulo tem retrato no cadastro global e outro não tem
- **WHEN** o escritor abre a aba **Personagens do Capítulo**
- **THEN** vê a miniatura quadrada do retrato antes do nome de quem tem imagem e, para quem não tem, um quadrado vazio do mesmo tamanho, sem iniciais e sem deslocar os nomes (RF015-TL005, RF015-RN017, RF015-CA024)

#### Scenario: Salvar e reabrir o capítulo
- **GIVEN** o escritor preencheu os campos e salvou
- **WHEN** reabre o mesmo capítulo
- **THEN** os valores continuam gravados, inclusive a **Meta**, o **Motivo do Tipo**, os campos complementares e o **Motivo do Evento** de cada personagem, o capítulo permanece no status escolhido e o card reflete título, tipo e personagens (RF015-FL003, RF015-RN005, RF015-RN007, RF015-CA009, RF015-CA018, RF015-CA019, RF015-CA021, RF015-CA025)

#### Scenario: Arrastar muda o status
- **GIVEN** um capítulo está em uma coluna
- **WHEN** o escritor o arrasta para outra coluna
- **THEN** o status é gravado como o da coluna de destino e o painel aberto acompanha (RF015-FL004, RF015-CA010)

#### Scenario: Livro ainda não salvo
- **GIVEN** a página do livro está em modo de criação
- **WHEN** o escritor abre **Capítulos**
- **THEN** o botão **Novo Capítulo** fica desabilitado e uma mensagem orienta a salvar o livro antes (RF015-RN001)

#### Scenario: Sem remoção
- **GIVEN** o quadro está aberto com capítulos
- **WHEN** o escritor procura ações de cada capítulo
- **THEN** não encontra botão, ícone ou ação para excluir o capítulo (RF015-RN010, RF015-CA014)

#### Scenario: Métricas de capítulos
- **GIVEN** existem capítulos em livros
- **WHEN** o escritor abre Meus Livros ou o Painel do Livro
- **THEN** **Capítulos planejados** reflete os capítulos reais (RF015-RN008, RF015-CA012)

### Requirement: Gráficos do livro
O sistema SHALL substituir a tela informativa da seção **Gráficos** por um **Tab Panel** com as abas **Curva de Progressão por Capítulo** e **Evolução de Personagem**; a primeira aba SHALL desenhar uma linha com todos os capítulos do livro no eixo X, ordenados por **Número**, começando em 0 e somando +1 por capítulo de **Ação** (Direta ou Indireta), mantendo-se horizontal em **Suspensão** e em **Não definido**, e SHALL identificar cada ponto com um tooltip que mostra o capítulo e o Tipo; a segunda aba SHALL empilhar um gráfico por personagem, com valor acumulado por **Evento** — Neutro 0 sem marcador, Ascensão +1 com bolinha azul pequena, Declínio -1 com bolinha vermelha pequena, Apogeu +2 com bolinha azul maior e Queda -2 com bolinha vermelha maior —, interrompendo a linha nos capítulos em que o personagem não aparece e trazendo o **Protagonista** primeiro (RF016-TL001 a RF016-TL005, RF016-FL001 a RF016-FL003, RF016-RN001 a RF016-RN010, RF016-CA001 a RF016-CA015).

#### Scenario: Seção com o Tab Panel
- **GIVEN** a página de um livro salvo está aberta
- **WHEN** o escritor clica em **Gráficos**
- **THEN** vê o Tab Panel com **Curva de Progressão por Capítulo** selecionada e **Evolução de Personagem** na segunda aba, não a tela informativa (RF016-TL001, RF016-TL004, RF016-CA001)

#### Scenario: Curva de progressão
- **GIVEN** o livro tem capítulos com tipos variados
- **WHEN** a primeira aba é aberta
- **THEN** o eixo X mostra os capítulos por Número e a linha sobe 1 a cada Ação, fica horizontal em Suspensão e em Não definido, com a legenda do comportamento (RF016-TL002, RF016-RN002, RF016-RN003, RF016-CA002, RF016-CA003)

#### Scenario: Tooltip do ponto
- **GIVEN** a Curva de Progressão está desenhada
- **WHEN** o escritor passa o mouse sobre um ponto de Ação ou de Suspensão
- **THEN** o tooltip mostra o número do capítulo e o Tipo correspondente (RF016-TL002, RF016-CA015)

#### Scenario: Evolução de cada personagem
- **GIVEN** o livro tem personagens com eventos em capítulos
- **WHEN** o escritor abre a segunda aba
- **THEN** vê um gráfico por personagem, um embaixo do outro, com nome, eixo X de capítulos e o valor acumulado no eixo Y (RF016-TL003, RF016-RN004, RF016-CA004)

#### Scenario: Marcadores dos eventos
- **GIVEN** um personagem tem Ascensão, Declínio, Apogeu e Queda em capítulos diferentes
- **WHEN** o gráfico dele é desenhado
- **THEN** Ascensão é uma bolinha azul pequena, Declínio uma vermelha pequena, Apogeu uma azul maior e Queda uma vermelha maior; Neutro não desenha marcador (RF016-RN004, RF016-RN007, RF016-CA005)

#### Scenario: Capítulo sem o personagem
- **GIVEN** um personagem aparece no capítulo 1 e no capítulo 3, mas não no 2
- **WHEN** o gráfico dele é desenhado
- **THEN** o eixo X continua com os três capítulos e a linha é interrompida no capítulo 2, recomeçando no 3 (RF016-RN005, RF016-CA006)

#### Scenario: Protagonista primeiro
- **GIVEN** o elenco tem um personagem com papel **Protagonista** que aparece depois de outro personagem
- **WHEN** a segunda aba é aberta
- **THEN** o gráfico do protagonista aparece no topo; sem protagonista, vale a primeira aparição e, no empate, a ordem alfabética (RF016-RN006, RF016-CA007)

#### Scenario: Todos os status entram
- **GIVEN** o livro tem capítulos em Esboço, Rascunho, Revisão e Finalizado
- **WHEN** os gráficos são abertos
- **THEN** todos aparecem no eixo X na ordem do Número, independentemente do status (RF016-RN002, RF016-CA008)

#### Scenario: Livro sem capítulos
- **GIVEN** o livro está salvo e não tem capítulos
- **WHEN** o escritor abre **Gráficos**
- **THEN** as duas abas mostram uma mensagem de estado vazio, sem linha, eixo quebrado ou dado fictício (RF016-TL005, RF016-RN009, RF016-CA009, RF016-CA013)

#### Scenario: Livro sem personagens com evento
- **GIVEN** o livro tem capítulos, mas nenhum personagem foi associado a eles
- **WHEN** o escritor abre **Evolução de Personagem**
- **THEN** a aba explica que ainda não há arco para desenhar, sem inventar gráficos (RF016-TL005, RF016-RN009, RF016-CA009)

#### Scenario: Livro ainda não salvo
- **GIVEN** a página do livro está em modo de criação
- **WHEN** o escritor abre **Gráficos**
- **THEN** a seção orienta a salvar o livro antes e não consulta dados inexistentes (RF016-RN001, RF016-CA009)

#### Scenario: Tema ativo
- **GIVEN** o escritor troca o tema do aplicativo
- **WHEN** volta à seção **Gráficos**
- **THEN** eixos, grade, linha e marcadores usam as cores do tema, mantendo azul para ascensão/apogeu e vermelho para declínio/queda (RF016-RN007, RF016-CA010)

#### Scenario: Somente leitura
- **GIVEN** o escritor abre e alterna as duas abas
- **WHEN** a seção termina de carregar
- **THEN** nenhum dado foi gravado e nenhuma migração foi criada; o esquema continua na v16 (RF016-RN001, RF016-RN008, RF016-CA011)

### Requirement: Detalhe do personagem no livro
O sistema SHALL abrir, ao clicar em um personagem do elenco, um detalhe **abaixo** da grade/lista, sem modal, organizado em quatro abas: **Dados Globais do Personagem**, com retrato, Nome, Idade, Raça, Personalidade, Força, Fraqueza, Interesses, Alcunha e Biografia em modo somente leitura; **Personagem no Livro**, com os campos editáveis **Papel**, **Resumo do Papel**, **Papel no mundo**, **Títulos/Outros Nomes** e **Resumo da atuação na história**, todos opcionais e com **Papel** em lista fechada de treze valores; **Gráfico de Evolução**, com o gráfico do personagem naquele livro ou o aviso **Ainda não existem dados**; e **Eventos**, com a tabela dos eventos do personagem no livro nas colunas **Capítulo**, **Tipo Evento** e **Motivo do evento**, somente **Ascensão**, **Declínio**, **Apogeu** e **Queda**, cinco linhas por página; **Salvar** SHALL gravar somente o vínculo e manter o detalhe aberto com a confirmação, o detalhe SHALL permanecer aberto até a seleção de outro personagem ou a saída da seção, e SHALL NOT exibir botão rotulado **Fechar** nem ícone X (RF014-TL004 a RF014-TL006, RF014-FL003, RF014-FL004, RF014-RN002 a RF014-RN004, RF014-RN007, RF014-RN017, RF014-RN018, RF014-CA007 a RF014-CA010, RF014-CA021, RF014-CA022, RF014-CA024, RF014-CA025).

#### Scenario: Abrir o detalhe abaixo da grade
- **GIVEN** o elenco do livro tem personagens associados
- **WHEN** o escritor clica no card ou na linha de um personagem
- **THEN** o detalhe abre abaixo da grade/lista, sem modal, com as abas **Dados Globais do Personagem**, **Personagem no Livro**, **Gráfico de Evolução** e **Eventos**, começando pela primeira, e o item selecionado fica destacado (RF014-TL004, RF014-CA007, RF014-CA021, RF014-CA022)

#### Scenario: Sem botão nem ícone de fechar
- **GIVEN** o detalhe está aberto em qualquer aba
- **WHEN** o escritor observa o cabeçalho e o rodapé
- **THEN** não há botão **Fechar** nem ícone X; o detalhe permanece aberto (RF014-TL004, RF014-RN018, RF014-CA007, RF014-CA025)

#### Scenario: Dados globais somente leitura
- **GIVEN** o detalhe está aberto na aba **Dados Globais do Personagem**
- **WHEN** o escritor observa os dados herdados
- **THEN** vê retrato, Nome, Idade, Raça, Personalidade, Força, Fraqueza, Interesses, Alcunha e Biografia sem poder editá-los, com os campos vazios indicados como não informados (RF014-TL004, RF014-RN002, RF014-CA007)

#### Scenario: Aba Personagem no Livro editável
- **GIVEN** o detalhe está aberto
- **WHEN** o escritor escolhe a aba **Personagem no Livro**
- **THEN** vê **Papel**, **Resumo do Papel**, **Papel no mundo**, **Títulos/Outros Nomes** e **Resumo da atuação na história** editáveis e o botão **Salvar** (RF014-TL004, RF014-TL005, RF014-CA007)

#### Scenario: Rótulo Títulos/Outros Nomes no vínculo
- **GIVEN** o detalhe está aberto na aba **Personagem no Livro**
- **WHEN** o escritor observa os campos do vínculo
- **THEN** o campo local antes chamado **Alcunha** aparece como **Títulos/Outros Nomes**, enquanto a **Alcunha** da ficha global continua com esse nome na aba somente leitura (RF014-TL004, RF014-RN003, RF014-CA007)

#### Scenario: Títulos/Outros Nomes do vínculo independentes
- **GIVEN** o personagem global tem **Alcunha** = `Nove`
- **WHEN** o escritor preenche **Títulos/Outros Nomes** do vínculo com `O Andarilho` e salva
- **THEN** o vínculo guarda `O Andarilho` e a **Alcunha** global continua `Nove` e somente leitura (RF014-RN003, RF014-CA009)

#### Scenario: Papel em lista fechada
- **GIVEN** o detalhe está aberto na aba **Personagem no Livro**
- **WHEN** o escritor abre o controle **Papel**
- **THEN** vê **Protagonista**, **Antagonista**, **Coadjuvante**, **Aliado**, **Falso Antagonista**, **Falso Protagonista**, **Oponente**, **Confidente**, **Figurante**, **Coprotagonista**, **Mentor**, **Herói**, **Vilão** e o valor vazio **Não definido** (RF014-TL005, RF014-RN004, RF014-CA008)

#### Scenario: Salvar e reabrir o vínculo
- **GIVEN** o escritor preencheu **Papel**, **Resumo do Papel**, **Papel no mundo**, **Títulos/Outros Nomes** e **Resumo da atuação na história**
- **WHEN** clica em **Salvar**
- **THEN** os cinco valores são gravados, o detalhe permanece aberto com a confirmação, o **Papel** atualiza a listagem e a ficha global permanece inalterada (RF014-FL003, RF014-TL006, RF014-RN007, RF014-CA009)

#### Scenario: Papel novo gravado
- **GIVEN** o detalhe está aberto na aba **Personagem no Livro**
- **WHEN** o escritor escolhe **Vilão** (ou outro papel acrescentado pelo ajuste) e clica em **Salvar**
- **THEN** o vínculo guarda o papel novo, a listagem o exibe e reabrir o detalhe mostra o mesmo valor (RF014-TL005, RF014-RN004, RF014-CA008, RF014-CA009)

#### Scenario: Trocar de personagem sem salvar
- **GIVEN** o detalhe está aberto com o vínculo preenchido e alterações pendentes
- **WHEN** o escritor seleciona outro personagem
- **THEN** o detalhe continua aberto para o novo personagem, as alterações pendentes do anterior são descartadas e o vínculo anterior continua gravado (RF014-TL006, RF014-FL004, RF014-RN018, RF014-CA010)

#### Scenario: Aba do gráfico de evolução
- **GIVEN** o personagem aparece em capítulos do livro com eventos
- **WHEN** o escritor escolhe a aba **Gráfico de Evolução**
- **THEN** vê o gráfico de evolução do personagem naquele livro, com os marcadores do RF016 (RF014-CA021, RF016-TL003, RF016-RN004, RF016-CA005)

#### Scenario: Gráfico sem dados
- **GIVEN** o personagem não aparece em nenhum capítulo do livro ou não tem eventos
- **WHEN** o escritor escolhe a aba do gráfico
- **THEN** vê **Ainda não existem dados** e a orientação para adicionar o personagem aos capítulos, sem gráfico quebrado (RF014-CA021)

#### Scenario: Aba Eventos com tabela paginada
- **GIVEN** o personagem tem seis eventos de Ascensão, Declínio, Apogeu ou Queda em capítulos do livro
- **WHEN** o escritor escolhe a aba **Eventos**
- **THEN** vê a tabela com **Capítulo**, **Tipo Evento** e **Motivo do evento**, cinco linhas na primeira página, **Página 1 de 2**, **Anterior** desabilitado e **Próxima** habilitado; avançar mostra a sexta linha e desabilita **Próxima** (RF014-RN017, RF014-CA024)

#### Scenario: Eventos Neutro fora da tabela
- **GIVEN** o personagem tem um evento **Neutro** em um capítulo
- **WHEN** o escritor abre a aba **Eventos**
- **THEN** a linha desse capítulo não aparece; a tabela lista somente Ascensão, Declínio, Apogeu e Queda, com motivo vazio exibido como **—** (RF014-RN017, RF014-CA024)

### Requirement: Worldbuilding do livro
O sistema SHALL substituir a tela informativa da seção **Worldbuilding** do livro por um **Tab Panel** com uma aba por mundo associado — na ordem de associação, com a primeira aba ativa ao entrar e o **Nome** do mundo como rótulo —, cada aba SHALL exibir o resumo do mundo em modo somente leitura (imagem ou espaço reservado, **Nome**, **Tipo de Mundo**, **Nível Tecnológico**, **Gêneros** e **Descrição**), as seis categorias de entradas (**Localidades**, **Raças e Povos**, **Artefatos**, **Armas**, **Eventos** e **Sistemas**) em tabela paginada com contador e **Nova entrada**, a aba **Mapas** depois de **Localidades** e a aba **Facções** depois de **Sistemas**, o cabeçalho SHALL oferecer **Associar mundos**, **Remover mundo** e **Abrir mundo** em livro salvo, e sem mundos associados a seção SHALL mostrar estado vazio com **Associar mundos** (RF017-TL001 a RF017-TL005, RF017-FL001 a RF017-FL006, RF017-RN001 a RF017-RN009, RF017-RN012, RF017-CA001 a RF017-CA011).

#### Scenario: Seção real com um mundo associado
- **GIVEN** um livro salvo tem o mundo **Kepler** associado
- **WHEN** o escritor clica em **Worldbuilding** no menu do livro
- **THEN** a seção abre o Tab Panel com a aba **Kepler** ativa, não a tela informativa, e mostra o resumo do mundo e as categorias de entradas (RF017-TL001, RF017-TL002, RF017-CA001, RF017-CA007, RF017-CA008)

#### Scenario: Abas na ordem de associação
- **GIVEN** o livro tem **Kepler** associado e depois **Ravória**
- **WHEN** o escritor abre **Worldbuilding**
- **THEN** as abas aparecem como **Kepler** e **Ravória**, nesta ordem, com **Kepler** ativa (RF017-TL001, RF017-RN002, RF017-CA002)

#### Scenario: Associar vários mundos
- **GIVEN** a modal **Associar mundos** está aberta em um livro salvo com dois mundos ainda não associados
- **WHEN** o escritor marca os dois e confirma
- **THEN** as duas associações são criadas e as abas correspondentes aparecem no fim do Tab Panel (RF017-TL003, RF017-FL001, RF017-CA003)

#### Scenario: Mundo já associado
- **GIVEN** o mundo **Kepler** já está associado ao livro
- **WHEN** o escritor abre **Associar mundos**
- **THEN** **Kepler** aparece com o selo **Já associado**, não pode ser marcado e nenhuma associação duplicada é criada (RF017-TL003, RF017-RN004, RF017-CA004)

#### Scenario: Busca e paginação da seleção
- **GIVEN** a biblioteca tem mais de doze mundos
- **WHEN** o escritor busca pelo nome, marca um mundo, muda de página e volta
- **THEN** a busca e a paginação de 12 em 12 funcionam e a marcação é mantida (RF017-TL003, RF017-FL001, RF017-CA005)

#### Scenario: Estado vazio e livro não salvo
- **GIVEN** um livro salvo ainda sem mundos associados
- **WHEN** o escritor abre **Worldbuilding**
- **THEN** vê o estado vazio com **Associar mundos**; em livro não salvo, o botão fica desabilitado e a seção orienta a salvar o livro (RF017-TL001, RF017-RN003, RF017-CA006)

#### Scenario: Aba somente leitura
- **GIVEN** a aba do mundo está aberta
- **WHEN** o escritor observa o resumo do mundo
- **THEN** os campos aparecem somente para leitura, sem edição dentro do livro (RF017-TL002, RF017-RN009, RF017-CA007)

#### Scenario: Nova entrada pela aba do livro
- **GIVEN** a aba do mundo **Kepler** está aberta na categoria **Localidades**
- **WHEN** o escritor clica em **Nova entrada**, preenche e salva
- **THEN** a entrada é gravada no mundo, a tabela recarrega e a entrada aparece também no nível raiz (RF017-TL005, RF017-FL005, RF017-RN008, RF017-CA009)

#### Scenario: Remover mundo e limpar cenários
- **GIVEN** o livro tem dois mundos associados e capítulos com cenário em localidades de **Kepler**
- **WHEN** o escritor remove **Kepler** e confirma
- **THEN** a aba **Kepler** desaparece, **Ravória** permanece, os capítulos ficam sem cenário e a tela informa quantos foram afetados (RF017-TL004, RF017-FL003, RF017-RN006, RF017-CA010, RF017-CA011)

#### Scenario: Remover o último mundo
- **GIVEN** o livro tem um único mundo associado
- **WHEN** o escritor remove esse mundo e confirma
- **THEN** a seção volta ao estado vazio com **Associar mundos** (RF017-TL004, RF017-FL003, RF017-CA010)

#### Scenario: Abrir mundo no nível raiz
- **GIVEN** a aba do mundo está aberta
- **WHEN** o escritor clica em **Abrir mundo**
- **THEN** o aplicativo abre a tela de detalhe daquele mundo no nível raiz, com os dados e as entradas intactos (RF017-TL002, RF017-FL004, RF017-RN005, RF017-CA017)

#### Scenario: Alternar abas sem gravar
- **GIVEN** o escritor está na categoria **Armas** da aba **Kepler**
- **WHEN** troca para a aba **Ravória** e volta
- **THEN** a navegação responde e nada é gravado no banco (RF017-FL006, RF017-RN005)

#### Scenario: Persistência das associações
- **GIVEN** o livro tem mundos associados e uma entrada criada pela aba
- **WHEN** o aplicativo é fechado e reaberto
- **THEN** as associações, a ordem das abas e a entrada continuam disponíveis (RF017-CA018)

### Requirement: Cenário Worldbuilding do capítulo com os mundos do livro
O sistema SHALL preencher o campo **Cenário Worldbuilding** do painel do capítulo com o botão **Adicionar cenários**, que SHALL abrir uma modal responsiva de seleção múltipla com busca por nome, caminho, tipo ou mundo, listando as **Localidades** de todos os mundos associados ao livro agrupadas por mundo, SHALL ordenar as opções de cada mundo em pré-ordem hierárquica — pai antes dos filhos, cada filho imediatamente após o pai — com os irmãos ordenados pela grandeza do tipo (**Mundo**, **Região**, **Cidade**, **Bairro**, **Prédio/Casa**, cômodos e demais) e depois pelo nome em ordem alfabética sem diferenciar caixa ou acentos, SHALL manter as localidades já adicionadas visíveis na modal com o selo **Já adicionado** e a caixa desabilitada, SHALL permitir marcar **uma ou mais** localidades e adicioná-las ao capítulo na ordem em que foram marcadas, SHALL gravar a lista escolhida na ordem de inclusão, SHALL manter o botão desabilitado com o aviso **Nenhum mundo associado a este livro** quando o livro não tiver mundo, e SHALL recusar no domínio qualquer localidade que não pertença a um mundo associado ao livro (RF017-TL009, RF017-FL007, RF017-RN007, RF017-RN015, RF017-CA012, RF017-CA013, RF017-CA023).

#### Scenario: Localidades agrupadas por mundo na modal
- **GIVEN** o livro tem os mundos **Kepler** e **Ravória** associados, ambos com localidades
- **WHEN** o escritor abre **Adicionar cenários** no painel do capítulo
- **THEN** a modal responsiva lista as localidades agrupadas por mundo, com busca e caixas de marcação para selecionar uma ou mais (RF017-TL009, RF017-CA012)

#### Scenario: Ordem por grandeza e hierarquia na modal de cenário
- **GIVEN** o mundo tem a Região **Zeta**, a Cidade **Alfa** e a Cidade **Beta** dentro de Zeta, com o Bairro **Centro** e a Casa **Solar** dentro dela
- **WHEN** o escritor abre a modal de cenário do capítulo
- **THEN** as localidades aparecem como **Zeta**, **Zeta › Beta**, **Zeta › Beta › Centro**, **Zeta › Beta › Centro › Solar** e só depois **Alfa**, com irmãos de mesma faixa em ordem alfabética (RF017-TL009, RF017-CA012)

#### Scenario: Busca e seleção múltipla de cenários
- **GIVEN** a modal de cenário está aberta com localidades de mais de um mundo
- **WHEN** o escritor filtra por um termo, marca duas localidades, limpa a busca e confirma **Adicionar**
- **THEN** as marcações são mantidas durante o filtro e as duas entram no capítulo na ordem em que foram marcadas (RF017-TL009, RF017-RN015)

#### Scenario: Localidade já adicionada continua visível
- **GIVEN** a localidade **Escola Orkaniana** já está nos cenários do capítulo e tem cômodos filhos
- **WHEN** o escritor abre **Adicionar cenários** e localiza Dalméria
- **THEN** **Escola Orkaniana** aparece na hierarquia com o selo **Já adicionado** e a caixa desabilitada, enquanto seus cômodos continuam disponíveis (RF017-TL009, RF017-CA012)

#### Scenario: Vários cenários no capítulo
- **GIVEN** o livro tem localidades em mais de um mundo associado
- **WHEN** o escritor adiciona dois cenários pela modal, salva e reabre o capítulo
- **THEN** os dois cenários continuam gravados, na ordem em que foram adicionados, e podem ser removidos individualmente (RF017-FL007, RF017-RN015, RF017-CA023)

#### Scenario: Cenário gravado e reaberto
- **GIVEN** o escritor escolheu uma localidade de **Ravória** e salvou o capítulo
- **WHEN** reabre o capítulo
- **THEN** o cenário aparece gravado na lista de cenários do capítulo (RF017-FL007, RF017-RN007)

#### Scenario: Sem mundo associado
- **GIVEN** o livro não tem nenhum mundo associado
- **WHEN** o escritor abre o painel do capítulo
- **THEN** o campo continua desabilitado com **Nenhum mundo associado a este livro** (RF017-TL009, RF017-CA012)

#### Scenario: Localidade de mundo não associado
- **GIVEN** o escritor tenta gravar um capítulo com a localidade de um mundo que não está associado ao livro
- **WHEN** a operação chega ao domínio
- **THEN** a gravação é recusada com erro de cenário inválido (RF017-RN007, RF017-CA013)

### Requirement: Localidades em árvore na seção Worldbuilding do livro
A categoria **Localidades** da seção **Worldbuilding** do livro SHALL exibir a mesma **árvore** do RF018, com a raiz do mundo fixa no topo e sem ação **Editar**, em modo de consulta, com **Nova Localidade** gravando no mundo da aba ativa e a árvore recarregando depois de salvar; a paginação SHALL manter a raiz fixa e paginar os filhos de 20 em 20, e as demais categorias SHALL continuar na tabela paginada (RF018-TL005, RF018-CA013, RF018-CA019, RF018-CA020).

#### Scenario: Árvore em consulta no livro
- **GIVEN** o mundo da aba tem a Cidade **Porto** com o Bairro **Centro**
- **WHEN** o escritor abre **Worldbuilding** no livro e a categoria **Localidades**
- **THEN** vê a raiz do mundo no topo, a árvore com os dois níveis abaixo e nenhuma ação **Editar** (RF018-TL005, RF018-CA013, RF018-CA020)

#### Scenario: Criar localidade pelo livro
- **GIVEN** a categoria **Localidades** está aberta na aba do mundo
- **WHEN** o escritor clica em **Nova Localidade**, preenche e salva
- **THEN** a localidade é gravada no mundo, aparece na árvore e o pai padrão é a raiz (RF018-TL005, RF018-FL001, RF018-CA013, RF018-CA020)

### Requirement: Caminho da localidade no cenário do capítulo
O campo **Cenário Worldbuilding** do capítulo SHALL exibir cada localidade pelo **caminho completo** dentro da hierarquia, começando pelo mundo (por exemplo, `Kepler › Porto › Centro › Solar`), tanto nas opções de adicionar quanto na lista de cenários selecionados, mantendo o agrupamento por mundo, ocultando a raiz como opção isolada e gravando o identificador de cada localidade (RF018-TL004, RF018-FL006, RF018-CA012, RF018-CA020, RF017-CA023).

#### Scenario: Caminho na opção do cenário
- **GIVEN** o livro tem um mundo associado com a Casa **Solar** dentro do Bairro **Centro** dentro da Cidade **Porto**
- **WHEN** o escritor abre a aba **Dados do Capítulo**
- **THEN** a opção mostra **Kepler › Porto › Centro › Solar** e, ao adicionar e salvar, o capítulo guarda essa localidade na lista de cenários (RF018-TL004, RF018-CA012, RF018-CA020)

#### Scenario: Reabrir o capítulo
- **GIVEN** o capítulo foi salvo com uma localidade aninhada
- **WHEN** o escritor reabre o capítulo
- **THEN** a lista de cenários mostra o mesmo caminho selecionado (RF018-FL006, RF018-CA012)

### Requirement: Mapas no Worldbuilding do livro
A seção **Worldbuilding** do livro SHALL exibir a aba **Mapas** depois de **Localidades** com a mesma gestão de mapas do mundo isolado: todos os mapas do mundo da aba em cards, **Novo mapa**, abertura do editor, edição de metadados e exclusão, SHALL desenhar os cômodos com o nome central e as portas nos mapas de **Prédio/Casa**, SHALL desenhar o fundo estelar e os corpos celestes nos mapas de **Sistema Planetário**, SHALL mostrar estado vazio quando o mundo não tiver mapas e SHALL proteger mapas com alterações pendentes ao trocar de categoria ou de mundo (RF019-TL001, RF019-TL008, RF019-TL012, RF019-FL001, RF019-FL010, RF019-RN013, RF019-CA016, RF019-CA028, RF025-TL008, RF025-RN011, RF025-CA008).

#### Scenario: Aba Mapas no livro
- **GIVEN** o mundo da aba tem dois mapas
- **WHEN** o escritor abre **Worldbuilding** no livro e a aba **Mapas**
- **THEN** vê os dois mapas em cards e o botão **Novo mapa** (RF019-TL008, RF019-TL001, RF019-CA016)

#### Scenario: Criar mapa pelo livro
- **GIVEN** a aba **Mapas** do livro está aberta em um mundo salvo
- **WHEN** o escritor clica em **Novo mapa**, preenche os metadados e salva
- **THEN** o mapa é criado no mundo da aba, o editor abre e o card aparece na lista (RF019-FL001, RF019-TL001)

#### Scenario: Cômodos e portas no livro
- **GIVEN** o mapa de **Prédio/Casa** tem cômodos e portas
- **WHEN** ele é aberto na aba **Mapas** do livro
- **THEN** o editor desenha os retângulos com nome, as portas e o fundo de grade (RF019-TL012, RF019-RN018, RF019-CA028)

#### Scenario: Sistema Planetário no livro
- **GIVEN** o mundo tem um mapa de **Sistema Planetário** com corpos celestes
- **WHEN** ele é aberto na aba **Mapas** do livro
- **THEN** o fundo estelar, as órbitas e os desenhos dos corpos aparecem no editor (RF025-TL008, RF025-RN011, RF025-CA008)

#### Scenario: Mundo sem mapas
- **GIVEN** o mundo da aba não tem mapas
- **WHEN** o escritor abre a aba **Mapas**
- **THEN** a aba informa que ainda não existem mapas e mantém **Novo mapa** disponível (RF019-TL008, RF019-RN015, RF019-CA021)

### Requirement: Facções no Worldbuilding do livro
A seção **Worldbuilding** do livro SHALL exibir a aba **Facções** depois de **Sistemas**, com a listagem paginada das facções do mundo da aba, **Nova Facção** e **Editar** usando o mesmo domínio do mundo isolado, SHALL gravar as inclusões e alterações no mundo da aba e SHALL mostrar estado vazio quando não houver facções (RF009-CA001, RF009-CA002, RF017-CA008, RF017-CA009).

#### Scenario: Aba Facções no livro
- **GIVEN** o mundo da aba tem uma facção cadastrada
- **WHEN** o escritor abre **Worldbuilding** no livro e a aba **Facções**
- **THEN** vê a facção na tabela, com **Nova Facção** e **Editar** (RF009-CA001, RF017-CA008)

#### Scenario: Criar facção pelo livro
- **GIVEN** a aba **Facções** está aberta na aba do mundo
- **WHEN** o escritor clica em **Nova Facção**, informa o Nome e salva
- **THEN** a facção é gravada no mundo da aba, a tabela recarrega e ela aparece também no mundo isolado (RF009-FL001, RF017-CA009)

