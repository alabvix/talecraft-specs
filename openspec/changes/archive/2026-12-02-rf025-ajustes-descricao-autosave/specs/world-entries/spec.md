## ADDED Requirements

### Requirement: Título da modal com o tipo
A modal de Localidade SHALL exibir no título **Nova/Editar + Tipo** quando o tipo estiver definido — **Nova Lua**, **Editar Lua**, **Editar Planeta Habitável**, **Editar Sistema Estelar**, **Nova Cidade** —, SHALL manter o mesmo texto no `aria-label` e SHALL cair para **Localidade** quando o tipo for **Não definido**; as demais entidades continuam usando o singular do cadastro (RF025-TL011, RF025-CA018).

#### Scenario: Corpo celeste novo
- **GIVEN** o escritor clica no desenho **Lua** da paleta
- **WHEN** a modal abre
- **THEN** o título é **Nova Lua** (RF025-TL011, RF025-CA018)

#### Scenario: Corpo celeste existente
- **GIVEN** existe um corpo **Planeta Habitável**
- **WHEN** o escritor o edita
- **THEN** o título é **Editar Planeta Habitável** (RF025-TL011, RF025-CA018)

#### Scenario: Localidade comum
- **GIVEN** a modal de Localidade comum está aberta com o tipo **Cidade**
- **WHEN** o escritor observa o título
- **THEN** vê **Nova Cidade** ou **Editar Cidade**; em **Não definido**, vê **Localidade** (RF025-TL011, RF025-CA018)
