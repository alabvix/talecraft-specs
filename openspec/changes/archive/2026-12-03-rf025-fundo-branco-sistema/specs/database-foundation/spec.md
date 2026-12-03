## ADDED Requirements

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
