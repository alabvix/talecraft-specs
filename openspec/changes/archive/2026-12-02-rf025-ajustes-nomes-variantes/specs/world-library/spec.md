## MODIFIED Requirements

### Requirement: Sistema Planetário
A escala **Sistema Planetário** SHALL desenhar um fundo estelar fixo e escuro com campo de estrelas e **círculos concêntricos** em verde-limão/branco, centralizados na primeira **Estrela** do mapa ou no centro do plano quando não houver estrela, SHALL oferecer uma paleta com os dez tipos internos — **Estrela**, **Planeta Habitável**, **Planeta Inóspito**, **Lua**, **Asteroide**, **Agrupamento de Asteroides**, **Estação Espacial**, **Anomalia Cósmica**, **Buraco Negro** e **Nuvem de Poeira** —, SHALL desenhar cada tipo com **quatro variantes fixas** de SVG, SHALL permitir criar pela paleta com Nome, Tipo, Variante e Tamanho, SHALL mostrar o nome completo de cada localidade no mapa — quebrando em linhas e reduzindo a fonte quando necessário, sem reticências —, SHALL permitir mover e redimensionar proporcionalmente o desenho entre 40 e 400 unidades, inteiro no plano, e SHALL manter as ferramentas de Polígono, Ligação, apagar, desfazer/refazer, pan/zoom e **Salvar** (RF025-TL001 a RF025-TL009, RF025-FL001 a RF025-FL004, RF025-RN001 a RF025-RN015, RF025-CA001 a RF025-CA014).

#### Scenario: Fundo estelar
- **GIVEN** um mapa de **Sistema Planetário** aberto
- **WHEN** o canvas é desenhado
- **THEN** mostra o fundo escuro, as estrelas e as órbitas concêntricas, sem o seletor de **Fundo** (RF025-TL002, RF025-RN004, RF025-CA002)

#### Scenario: Paleta de corpos
- **GIVEN** o editor de um mapa de **Sistema Planetário**
- **WHEN** o escritor observa o painel esquerdo
- **THEN** vê os dez tipos, cada um com quatro variantes fixas disponíveis na modal (RF025-TL003, RF025-TL009, RF025-RN005, RF025-RN014, RF025-CA003, RF025-CA013)

#### Scenario: Criar e redimensionar
- **GIVEN** a paleta está visível
- **WHEN** o escritor escolhe **Lua**, informa Nome, Variante e Tamanho e salva, depois arrasta uma alça de canto
- **THEN** o corpo aparece no centro da visão, com o nome completo abaixo, e o novo tamanho é quadrado e proporcional (RF025-TL004, RF025-TL005, RF025-FL001, RF025-FL002, RF025-RN006, RF025-CA004, RF025-CA005)

#### Scenario: Editar pelo duplo clique
- **GIVEN** um corpo celeste está no mapa
- **WHEN** o escritor dá duplo clique nele
- **THEN** a modal reabre com Nome, Tipo, Variante e Tamanho (RF025-FL003, RF025-CA006)

#### Scenario: Nome grande
- **GIVEN** uma localidade tem um nome maior que a largura do marcador
- **WHEN** o mapa é desenhado
- **THEN** o nome aparece inteiro, em mais de uma linha se preciso, com fonte reduzida e sem reticências (RF025-RN013, RF025-CA012)

#### Scenario: Variantes do tipo
- **GIVEN** um corpo do tipo **Planeta Habitável**
- **WHEN** o escritor abre a modal
- **THEN** vê **Oceânico**, **Terroso**, **Com Anéis** e **Gélido**, escolhe **Com Anéis** e salva
- **THEN** o mapa, a árvore e o PDF passam a usar o desenho com anéis (RF025-RN014, RF025-CA013)

#### Scenario: Troca de tipo
- **GIVEN** um corpo do tipo **Lua** com a variante **Gelada**
- **WHEN** o escritor muda o tipo para **Estrela**
- **THEN** a variante volta para a primeira opção do novo tipo (RF025-RN015, RF025-CA014)

#### Scenario: Tamanho inválido
- **GIVEN** um corpo celeste fora dos limites ou não quadrado
- **WHEN** o escritor tenta salvar
- **THEN** o domínio recusa com erro e nada é gravado (RF025-RN006, RF025-CA009)

#### Scenario: Órbitas acompanham a estrela
- **GIVEN** o mapa tem uma **Estrela**
- **WHEN** o escritor a move
- **THEN** o centro das órbitas acompanha a nova posição (RF025-TL002, RF025-CA002)
