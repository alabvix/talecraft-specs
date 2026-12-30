# book-export Specification

## Purpose

Definir a exportação do livro em HTML, Markdown, DOCX e PDF nos conteúdos
Planejamento e Livro, incluindo a tela, o fluxo de salvamento, o conteúdo de
cada documento e os renderizadores.

## Requirements

### Requirement: Exportação do livro em HTML, Markdown, DOCX e PDF
A seção **Exportar** do livro SHALL oferecer a escolha do conteúdo **Planejamento** ou **Livro** e do formato **HTML**, **Markdown**, **Word (DOCX)** ou **PDF**, SHALL abrir o diálogo nativo de salvamento uma vez por exportação e SHALL informar o caminho do arquivo gerado, mantendo a exportação desabilitada com aviso quando o livro não estiver salvo (RF026-TL001, RF026-FL001, RF026-RN005, RF026-CA003).

#### Scenario: Escolher conteúdo e formato
- **GIVEN** um livro salvo aberto na seção **Exportar**
- **WHEN** o escritor observa a tela
- **THEN** vê **Planejamento** e **Livro** como conteúdos e **HTML**, **Markdown**, **Word (DOCX)** e **PDF** como formatos, com o botão **Exportar** habilitado (RF026-TL001, RF026-CA003)

#### Scenario: Livro não salvo
- **GIVEN** um livro ainda não gravado
- **WHEN** o escritor abre a seção **Exportar**
- **THEN** o botão **Exportar** fica desabilitado e a tela orienta a salvar o livro antes (RF026-TL001)

#### Scenario: Cancelar o diálogo
- **GIVEN** o diálogo nativo de salvamento foi aberto
- **WHEN** o escritor cancela
- **THEN** nenhum arquivo é gravado e a tela não muda (RF026-FL001)

### Requirement: Conteúdo Planejamento sem a escrita
O conteúdo **Planejamento** SHALL conter os **Dados do Livro** (dados gerais e abas narrativas) e um bloco por capítulo em ordem numérica com **Dados do Capítulo**, **Dados Complementares** e **Personagens do Capítulo**, SHALL omitir campos vazios e SHALL NOT incluir o texto da aba **Escrita** (RF026-FL002, RF026-RN002, RF026-RN004, RF026-CA001).

#### Scenario: Planejamento com capítulos escritos e não escritos
- **GIVEN** o livro tem dados preenchidos e dois capítulos, um com texto na aba **Escrita** e outro sem texto
- **WHEN** o escritor exporta **Planejamento** em HTML, Markdown, DOCX ou PDF
- **THEN** o arquivo contém os dados do livro, os dados de planejamento dos dois capítulos em ordem numérica e não contém o texto escrito (RF026-FL002, RF026-CA001)

### Requirement: Conteúdo Livro com a escrita dos capítulos
O conteúdo **Livro** SHALL conter o título do livro e os capítulos que possuem texto escrito, em ordem numérica, com a formatação básica da escrita, SHALL omitir capítulos sem texto e dados de planejamento e SHALL recusar no domínio a exportação quando nenhum capítulo tiver escrita (RF026-FL003, RF026-RN003, RF026-RN004, RF026-CA002, RF026-CA004).

#### Scenario: Livro com capítulos escritos e vazios
- **GIVEN** o livro tem um capítulo com texto formatado e outro sem escrita
- **WHEN** o escritor exporta **Livro** em HTML, Markdown, DOCX ou PDF
- **THEN** o arquivo contém o título e apenas o capítulo escrito, com títulos, parágrafos, formatação inline e listas, sem dados de planejamento nem o capítulo vazio (RF026-FL003, RF026-CA002)

#### Scenario: Livro sem escrita
- **GIVEN** nenhum capítulo do livro tem texto escrito
- **WHEN** o escritor tenta exportar **Livro**
- **THEN** a exportação é recusada com mensagem útil e nenhum arquivo é gravado (RF026-RN004, RF026-CA004)

### Requirement: Renderizadores a partir do mesmo documento
O back-end SHALL montar um documento intermediário único e gerar HTML, Markdown e DOCX a partir dele, com DOCX em Office Open XML real empacotado em ZIP; o PDF SHALL usar a janela oculta e o PrintToPdf do WebView2 no Windows, informando indisponibilidade nas demais plataformas sem afetar os outros formatos (RF026-RN001, RF026-RN006, RF026-RN007, RF026-CA001, RF026-CA002).

#### Scenario: DOCX válido
- **GIVEN** um documento de Planejamento ou Livro foi montado
- **WHEN** o escritor exporta em DOCX
- **THEN** o arquivo gerado é um pacote ZIP com `word/document.xml`, `word/styles.xml` e o conteúdo textual esperado (RF026-RN006, RF026-CA001)

#### Scenario: PDF no Windows
- **GIVEN** o aplicativo está no Windows e há um documento com conteúdo
- **WHEN** o escritor exporta em PDF
- **THEN** o arquivo gerado começa com `%PDF` e contém o documento renderizado (RF026-RN007, RF026-CA001)

#### Scenario: PDF em outra plataforma
- **GIVEN** o aplicativo está fora do Windows
- **WHEN** o escritor tenta exportar em PDF
- **THEN** a tela informa que o PDF está indisponível e HTML, Markdown e DOCX continuam funcionando (RF026-RN007)
