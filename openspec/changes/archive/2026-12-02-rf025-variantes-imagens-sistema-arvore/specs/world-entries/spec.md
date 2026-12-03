## ADDED Requirements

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
