## MODIFIED Requirements

### Requirement: Mapas do Mundo
O detalhe do Mundo SHALL exibir, depois de **Localidades**, a aba **Mapas** com a lista de mapas em cards — Nome, escala, âncora, quantidade de localidades e **Abrir** — e o botão **Novo mapa**; a modal SHALL ter **Nome** obrigatório, **Tipo** em lista fechada (**Mundo**, **Sistema Planetário**, **Região**, **Cidade**, **Bairro** e **Prédio/Casa**), **Âncora** opcional limitada às localidades do mesmo mundo e **Fundo** em lista fechada (**Papel**, **Grade**, **Hex**, **Blueprint** e **Topográfico**), oculto na escala **Sistema Planetário** porque o fundo é fixo, e SHALL permitir editar os metadados e **Excluir mapa** com confirmação, sem apagar localidades (RF019-TL001, RF019-TL002, RF019-FL001, RF019-FL009, RF019-RN001 a RF019-RN004, RF019-RN010, RF019-CA001 a RF019-CA004, RF019-CA013, RF025-TL001, RF025-RN001, RF025-RN004, RF025-CA001).

#### Scenario: Criar mapa
- **GIVEN** o mundo está salvo e a aba **Mapas** está aberta
- **WHEN** o escritor clica em **Novo mapa**, informa Nome, Tipo, Âncora e Fundo e salva
- **THEN** o card aparece com tipo, âncora e contagem e o mapa abre no editor (RF019-FL001, RF019-CA002)

#### Scenario: Escalas fechadas
- **GIVEN** a modal de mapa está aberta
- **WHEN** o escritor abre o campo **Tipo**
- **THEN** vê exatamente **Mundo**, **Sistema Planetário**, **Região**, **Cidade**, **Bairro** e **Prédio/Casa** (RF019-RN002, RF019-CA003, RF025-RN001, RF025-CA001)

#### Scenario: Âncora de outro mundo
- **GIVEN** existem dois mundos com localidades
- **WHEN** o escritor tenta usar como âncora uma localidade de outro mundo
- **THEN** o domínio recusa e nada é gravado (RF019-RN003, RF019-CA004)

#### Scenario: Excluir mapa
- **GIVEN** um mapa com marcadores e formas
- **WHEN** o escritor confirma **Excluir mapa**
- **THEN** o mapa e os seus elementos saem, e as localidades continuam na aba Localidades (RF019-RN010, RF019-CA013)

#### Scenario: Sistema Planetário sem seletor de Fundo
- **GIVEN** a modal de mapa está aberta com o Tipo **Sistema Planetário**
- **WHEN** o escritor observa os campos
- **THEN** o campo **Fundo** não aparece e a modal informa que o fundo é fixo (RF025-RN004, RF025-CA001)

### Requirement: Tipos de localidade por escala
**Mundo** SHALL aceitar os tipos macro/geográficos e assentamentos do RF019-RN019; **Região** SHALL aceitar os 49 tipos, exceto **Cômodo**, **Quarto**, **Sala** e **Salão**; **Cidade**, **Bairro** e **Prédio/Casa** SHALL aceitar apenas as suas listas do RF019-RN019; **Sistema Planetário** SHALL aceitar somente os dez tipos internos do RF025; todas as escalas SHALL filtrar o painel e o **Nova localidade**, `salvar_mapa` SHALL recusar com erro de domínio qualquer marcador fora da escala, inclusive **Não definido**, sem gravar o documento, e a localidade raiz do tipo **Mundo** SHALL ficar fora do painel de localidades dos mapas (RF019-TL011, RF019-RN002, RF019-RN019, RF019-CA025, RF019-CA029, RF025-RN003, RF025-CA009).

#### Scenario: Painel filtrado
- **GIVEN** um mapa de **Cidade**
- **WHEN** o escritor abre o painel de localidades
- **THEN** vê apenas os tipos urbanos; **Floresta** e **Porto** (tipo Cidade) não aparecem (RF019-TL011, RF019-RN019, RF019-CA025)

#### Scenario: Salvar com tipo fora da escala
- **GIVEN** o mapa de **Cidade** tem uma **Floresta** posicionada
- **WHEN** o escritor clica em **Salvar**
- **THEN** o domínio recusa, informa o marcador e nada é gravado (RF019-RN019, RF019-CA025)

#### Scenario: Prédio/Casa
- **GIVEN** um mapa de **Prédio/Casa**
- **WHEN** o escritor abre o painel
- **THEN** vê apenas **Cômodo**, **Quarto**, **Sala** e **Salão** (RF019-RN019, RF019-CA025)

#### Scenario: Mundo macro
- **GIVEN** um mapa de **Mundo**
- **WHEN** o escritor abre o painel ou tenta salvar uma **Casa** ou um **Bairro**
- **THEN** o tipo não aparece e o domínio recusa o marcador (RF019-RN019, RF019-CA025, RF019-CA029)

#### Scenario: Região sem cômodos
- **GIVEN** um mapa de **Região**
- **WHEN** o escritor abre o painel ou tenta salvar um **Quarto**
- **THEN** o cômodo não aparece e o domínio recusa o marcador; Casa, Praça e Bairro são aceitos (RF019-RN019, RF019-CA025, RF019-CA029)

#### Scenario: Raiz fora do mapa
- **GIVEN** o mundo tem a localidade raiz do tipo **Mundo**
- **WHEN** o escritor abre o painel de qualquer mapa
- **THEN** a raiz não aparece como localidade posicionável (RF019-TL011, RF019-CA029)

#### Scenario: Sistema Planetário
- **GIVEN** um mapa de **Sistema Planetário**
- **WHEN** o escritor abre o painel ou tenta salvar uma **Cidade**
- **THEN** vê somente os dez tipos internos e o domínio recusa o tipo público (RF025-RN003, RF025-CA009)

## ADDED Requirements

### Requirement: Sistema Planetário
A escala **Sistema Planetário** SHALL desenhar um fundo estelar fixo e escuro com campo de estrelas e **círculos concêntricos** em verde-limão/branco, centralizados na primeira **Estrela** do mapa ou no centro do plano quando não houver estrela, SHALL oferecer uma paleta com os dez tipos internos — **Estrela**, **Planeta Habitável**, **Planeta Inóspito**, **Lua**, **Asteroide**, **Agrupamento de Asteroides**, **Estação Espacial**, **Anomalia Cósmica**, **Buraco Negro** e **Nuvem de Poeira** —, SHALL desenhar cada tipo com SVG próprio, SHALL permitir criar pela paleta com Nome, Tipo e Tamanho, SHALL permitir mover e redimensionar proporcionalmente o desenho entre 40 e 400 unidades, inteiro no plano, e SHALL manter as ferramentas de Polígono, Ligação, apagar, desfazer/refazer, pan/zoom e **Salvar** (RF025-TL001 a RF025-TL006, RF025-FL001 a RF025-FL004, RF025-RN001 a RF025-RN010, RF025-CA001 a RF025-CA006).

#### Scenario: Fundo estelar
- **GIVEN** um mapa de **Sistema Planetário** aberto
- **WHEN** o canvas é desenhado
- **THEN** mostra o fundo escuro, as estrelas e as órbitas concêntricas, sem o seletor de **Fundo** (RF025-TL002, RF025-RN004, RF025-CA002)

#### Scenario: Paleta de corpos
- **GIVEN** o editor de um mapa de **Sistema Planetário**
- **WHEN** o escritor observa o painel esquerdo
- **THEN** vê os dez desenhos, cada um com o seu tipo (RF025-TL003, RF025-RN005, RF025-CA003)

#### Scenario: Criar e redimensionar
- **GIVEN** a paleta está visível
- **WHEN** o escritor escolhe **Lua**, informa Nome e Tamanho e salva, depois arrasta uma alça de canto
- **THEN** o corpo aparece no centro da visão, com o nome abaixo, e o novo tamanho é quadrado e proporcional (RF025-TL004, RF025-TL005, RF025-FL001, RF025-FL002, RF025-RN006, RF025-CA004, RF025-CA005)

#### Scenario: Editar pelo duplo clique
- **GIVEN** um corpo celeste está no mapa
- **WHEN** o escritor dá duplo clique nele
- **THEN** a modal reabre com Nome, Tipo e Tamanho (RF025-FL003, RF025-CA006)

#### Scenario: Tamanho inválido
- **GIVEN** um corpo celeste fora dos limites ou não quadrado
- **WHEN** o escritor tenta salvar
- **THEN** o domínio recusa com erro e nada é gravado (RF025-RN006, RF025-CA009)

#### Scenario: Órbitas acompanham a estrela
- **GIVEN** o mapa tem uma **Estrela**
- **WHEN** o escritor a move
- **THEN** o centro das órbitas acompanha a nova posição (RF025-TL002, RF025-CA002)
