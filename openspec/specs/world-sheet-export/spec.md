# world-sheet-export Specification

## Purpose
TBD - created by archiving change rf007-dados-basicos-worldbuilding. Update Purpose after archive.
## Requirements
### Requirement: Exportação do mundo em PDF
O sistema SHALL gerar o **Documento do Mundo** em PDF a partir dos dados básicos, da imagem do mundo, de **todas as entradas do mundo** e de **todas as facções**, abrindo o **diálogo nativo** para o escritor escolher onde salvar. A exportação SHALL exigir o mundo salvo e SHALL sugerir o nome do mundo com extensão `.pdf`, trocando caracteres inválidos para nome de arquivo (RF007-TL003, RF007-FL006, RF007-RN015, RF007-RN018, RF007-CA025, RF007-CA026, RF007-CA027).

#### Scenario: Exportar o mundo
- **GIVEN** a tela de detalhe de um mundo salvo está aberta, com ou sem entradas e facções cadastradas
- **WHEN** o escritor aciona Exportar Mundo e confirma um destino no diálogo
- **THEN** um arquivo PDF é gerado naquele destino com os dados básicos, a imagem, as entradas e as facções do mundo (RF007-CA026)

#### Scenario: Exportar exige mundo salvo
- **GIVEN** a tela de detalhe está aberta para um mundo ainda não salvo
- **WHEN** o escritor observa o botão Exportar Mundo
- **THEN** o botão está desabilitado, pois não há registro para exportar
  (RF007-RN015, RF007-CA025)

#### Scenario: Cancelar a exportação
- **GIVEN** o diálogo de salvamento está aberto
- **WHEN** o escritor cancela o diálogo
- **THEN** nenhum arquivo é gravado e a tela permanece inalterada
  (RF007-RN018, RF007-CA027)

#### Scenario: Nome sugerido do arquivo
- **GIVEN** o escritor aciona Exportar Mundo de um mundo chamado "Kepler"
- **WHEN** o diálogo de salvamento abre
- **THEN** o nome sugerido é "Kepler.pdf" (RF007-RN018)

### Requirement: Conteúdo do documento do mundo
O documento SHALL conter os dados básicos do mundo — **Nome, Tipo de Mundo, Nível Tecnológico (com o rótulo por extenso), Gêneros e Descrição** —, a **imagem**, quando houver, **todas as entradas do mundo** com todos os campos e as regras dos Sistemas, e **todas as facções** com todos os campos e os personagens associados com papel **Líder** ou **Membro**. O documento SHALL omitir os campos vazios e as categorias sem entradas, e SHALL NOT conter os livros vinculados, pois a associação entre mundo e livro pertence a requisito posterior (RF007-RN017, RF007-CA026, RF008, RF009).

#### Scenario: Dados básicos no documento
- **GIVEN** um mundo com Nome, Tipo de Mundo, Nível Tecnológico, Gêneros e Descrição preenchidos
- **WHEN** o mundo é exportado
- **THEN** todos esses campos aparecem no documento (RF007-CA026)

#### Scenario: Nível Tecnológico por extenso
- **GIVEN** um mundo com Nível Tecnológico "Tipo-2 Estelar"
- **WHEN** o mundo é exportado
- **THEN** o documento mostra "Tipo-2 Estelar", e não apenas o número do nível (RF007-RN017, RF007-CA026)

#### Scenario: Campos vazios são omitidos
- **GIVEN** um mundo tem apenas o Nome preenchido e nenhuma entrada ou facção
- **WHEN** o mundo é exportado
- **THEN** o documento mostra apenas o Nome, sem linhas em branco nem seções vazias (RF007-RN017, RF007-CA026)

#### Scenario: Mundo com imagem
- **GIVEN** um mundo tem uma imagem associada
- **WHEN** o mundo é exportado
- **THEN** a imagem do mundo aparece no documento (RF007-CA026)

#### Scenario: Mundo sem imagem
- **GIVEN** um mundo não tem imagem associada
- **WHEN** o mundo é exportado
- **THEN** o documento é gerado sem imagem e sem erro (RF007-RN017, RF007-CA026)

#### Scenario: Entradas do mundo no documento
- **GIVEN** o mundo tem Localidades, Raças e Povos, Artefatos, Armas, Eventos e Sistemas cadastrados
- **WHEN** o mundo é exportado
- **THEN** o documento traz cada categoria com os nomes e todos os campos preenchidos das entradas (RF008)

#### Scenario: Regras dos Sistemas no documento
- **GIVEN** um Sistema tem regras cadastradas
- **WHEN** o mundo é exportado
- **THEN** o documento traz as regras na ordem cadastrada (RF008)

#### Scenario: Facções e personagens no documento
- **GIVEN** o mundo tem facções com personagens associados em papéis Líder ou Membro
- **WHEN** o mundo é exportado
- **THEN** o documento traz todos os campos das facções e os nomes dos personagens com o papel de cada um (RF009)

#### Scenario: Sem livros vinculados
- **GIVEN** o documento de um mundo é exportado
- **WHEN** o escritor observa o conteúdo
- **THEN** não há seção de livros vinculados, pois a associação entre mundo e livro pertence a requisito posterior (RF007-RN022)

### Requirement: Exportação do que está na tela
Antes de gerar o PDF, o aplicativo SHALL gravar as alterações ainda **não
salvas** do formulário, de modo que o documento contenha exatamente os dados que
o escritor está vendo (RF007-RN016, RF007-CA028).

#### Scenario: Alterações pendentes entram no PDF
- **GIVEN** a tela de detalhe de um mundo salvo está aberta e o escritor altera
  a Descrição sem salvar
- **WHEN** ele aciona Exportar Mundo
- **THEN** a alteração é gravada antes de gerar o PDF, e o documento contém a
  Descrição atualizada (RF007-RN016, RF007-CA028)

#### Scenario: Falha ao salvar bloqueia a exportação
- **GIVEN** a tela de detalhe está aberta com alterações inválidas (por
  exemplo, Nome vazio)
- **WHEN** o escritor aciona Exportar Mundo
- **THEN** a exportação é cancelada com mensagem útil e nenhum PDF é gravado
  (RF007-RN016, RF007-CA028)

### Requirement: Exportação sem biblioteca de PDF
A geração do documento SHALL usar o recurso de **impressão em PDF do próprio
WebView** do aplicativo, reusando o design system existente, e SHALL NOT
acrescentar biblioteca de geração de PDF ao projeto (RF007-RN019).

#### Scenario: Sem dependência nova de PDF
- **GIVEN** o projeto tem as dependências declaradas no `package.json` e no
  `Cargo.toml`
- **WHEN** o escritor observa as dependências após este requisito
- **THEN** nenhuma biblioteca de geração de PDF foi acrescentada
  (RF007-RN019)

### Requirement: Seção Mapas no Documento do Mundo
O **Documento do Mundo** SHALL incluir, ao final, a seção **Mapas** com todos os mapas do mundo que tiverem pelo menos uma localidade ou uma forma, na ordem de criação, cada um com nome, escala, âncora e o desenho; mapas de **Prédio/Casa** SHALL desenhar os cômodos retangulares com o nome central e as portas, mapas de **Sistema Planetário** SHALL desenhar o fundo escolhido — **Negro** ou **Branco** —, as órbitas e os corpos celestes, mapas vazios SHALL ser omitidos e a seção SHALL usar a paleta fixa de impressão, independente do tema (RF019-TL009, RF019-TL012, RF019-RN014, RF019-CA017, RF019-CA028, RF025-TL008, RF025-RN005, RF025-RN020, RF025-CA008, RF025-CA019).

#### Scenario: Mapas com conteúdo no PDF
- **GIVEN** o mundo tem um mapa com localidades e outro sem conteúdo
- **WHEN** o escritor exporta o **Documento do Mundo**
- **THEN** a seção **Mapas** traz só o mapa com conteúdo, com nome, tipo, âncora e o desenho (RF019-TL009, RF019-CA017)

#### Scenario: Paleta de impressão
- **GIVEN** o tema ativo é escuro
- **WHEN** o mapa é renderizado no PDF
- **THEN** o desenho usa a paleta fixa de papel e tinta, legível na impressão (RF019-RN014)

#### Scenario: Cômodos e portas no PDF
- **GIVEN** o mapa de **Prédio/Casa** tem cômodos e portas
- **WHEN** o PDF é gerado
- **THEN** os retângulos com nome e as portas aparecem com o vão branco e a folha/arco na paleta fixa (RF019-TL012, RF019-RN014, RF019-CA028)

#### Scenario: Sistema Planetário no PDF
- **GIVEN** o mundo tem um mapa de **Sistema Planetário** com corpos celestes
- **WHEN** o PDF é gerado
- **THEN** a seção **Mapas** mostra o fundo escolhido, as órbitas e os desenhos próprios dos corpos (RF025-TL008, RF025-RN005, RF025-RN020, RF025-CA008, RF025-CA019)

#### Scenario: Sistema Planetário com fundo branco no PDF
- **GIVEN** o mapa de **Sistema Planetário** está salvo com o fundo **Branco**
- **WHEN** o PDF é gerado
- **THEN** o plano sai branco, com órbitas e nomes em contraste escuro (RF025-RN020, RF025-CA019)

#### Scenario: Ordem de criação
- **GIVEN** o mundo tem três mapas com conteúdo
- **WHEN** o PDF é gerado
- **THEN** os mapas aparecem na ordem em que foram criados (RF019-TL009, RF019-RN014)

### Requirement: Raiz do mundo fora das entradas do PDF
O **Documento do Mundo** SHALL omitir a localidade raiz do tipo **Mundo** da seção de entradas e das contagens de localidades, porque ela representa o próprio mundo e não uma entrada cadastrada pelo escritor (RF018-CA020, RF018-RN010).

#### Scenario: PDF sem a raiz
- **GIVEN** o mundo tem a raiz **Kepler** e três localidades filhas
- **WHEN** o escritor exporta o **Documento do Mundo**
- **THEN** a raiz não aparece como entrada e as localidades filhas continuam no documento (RF018-CA020, RF018-RN010)

