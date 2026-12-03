## ADDED Requirements

### Requirement: Descrição da localidade no editor de mapas
O editor de mapas SHALL exibir, abaixo do painel **Propriedades** e em todas as escalas, um quadro **Descrição** somente leitura com a `descricao` da Localidade selecionada, SHALL ocupar a área vertical restante da coluna, SHALL preservar quebras de linha, SHALL ter rolagem interna quando o texto for grande e SHALL mostrar **`[descrição]`** quando não houver texto, nenhuma Localidade selecionada ou a seleção for forma, porta ou ligação (RF019-TL014, RF019-RN025, RF019-CA031, RF025-TL012, RF025-RN019).

#### Scenario: Localidade com descrição
- **GIVEN** a Localidade **Porto** tem a descrição "Porto marítimo."
- **WHEN** o escritor clica no marcador de Porto
- **THEN** o quadro abaixo de **Propriedades** mostra "Porto marítimo." sem campo de edição (RF019-TL014, RF019-CA031)

#### Scenario: Localidade sem descrição
- **GIVEN** a Localidade selecionada não tem descrição
- **WHEN** o painel é desenhado
- **THEN** o quadro permanece visível e mostra **`[descrição]`** (RF019-TL014, RF019-RN025, RF019-CA031)

#### Scenario: Texto grande
- **GIVEN** a descrição é maior que a altura disponível
- **WHEN** o escritor usa a rolagem dentro do quadro
- **THEN** o restante do editor não se desloca e o texto continua legível (RF019-TL014, RF019-CA031)

#### Scenario: Seleção sem Localidade
- **GIVEN** uma forma, porta ou ligação está selecionada
- **WHEN** o painel é desenhado
- **THEN** o quadro de Descrição mostra **`[descrição]`** (RF019-TL014, RF019-CA031)

### Requirement: Salvamento automático dos mapas
O editor de mapas SHALL gravar automaticamente o documento a cada **10 segundos** quando houver alterações pendentes, SHALL usar o documento mais recente, SHALL NOT gravar em paralelo com o **Salvar** manual, SHALL NOT exibir o aviso “Mapa salvo.” nem recarregar a lista no ciclo automático e SHALL limpar o intervalo ao sair do editor; falhas SHALL manter a pendência para a próxima tentativa (RF019-TL015, RF019-RN026, RF019-CA032).

#### Scenario: Alteração salva em 10 s
- **GIVEN** o editor de mapa está aberto e sem pendências
- **WHEN** o escritor move um marcador e espera 10 segundos sem clicar em **Salvar**
- **THEN** a nova posição está gravada e o selo **Alterações não salvas** desaparece (RF019-TL015, RF019-RN026, RF019-CA032)

#### Scenario: Salvar manual
- **GIVEN** há alterações pendentes
- **WHEN** o escritor clica em **Salvar** antes do ciclo automático
- **THEN** o salvamento manual acontece normalmente, mostra o aviso e o timer não dispara outro salvamento em paralelo (RF019-RN026, RF019-CA032)

#### Scenario: Erro no auto-save
- **GIVEN** o salvamento automático falha
- **WHEN** o ciclo termina
- **THEN** a pendência continua e o próximo ciclo tenta de novo (RF019-RN026)
