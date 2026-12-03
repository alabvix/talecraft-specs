## ADDED Requirements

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
