## ADDED Requirements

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
