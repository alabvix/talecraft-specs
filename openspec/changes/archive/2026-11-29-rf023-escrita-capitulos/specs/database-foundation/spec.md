## ADDED Requirements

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
