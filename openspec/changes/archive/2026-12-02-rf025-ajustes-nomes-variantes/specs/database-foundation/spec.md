## ADDED Requirements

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
