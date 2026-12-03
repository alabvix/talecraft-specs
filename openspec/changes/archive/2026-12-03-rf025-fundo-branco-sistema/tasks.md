## 1. Domínio e banco

- [x] 1.1 Criar `FUNDOS_SISTEMA_PLANETARIO` e `fundos_sistema` em `ListasMapa`.
- [x] 1.2 Validar o fundo pela escala em `salvar`.
- [x] 1.3 Criar a migração **v30**, ampliar o `CHECK` e normalizar o Sistema
  Planetário para `negro`.
- [x] 1.4 Testes Rust: migração, fundos válidos/inválidos por escala e listas.

## 2. Modal e editor

- [x] 2.1 Mostrar **Negro**/**Branco** na modal para Sistema Planetário.
- [x] 2.2 Normalizar o fundo ao trocar o tipo.
- [x] 2.3 Trocar o selo **Órbitas** pelo seletor de Fundo no cabeçalho.
- [x] 2.4 Garantir desfazer/refazer e auto-save para a escolha.

## 3. Renderização

- [x] 3.1 Calcular `sistemaClaro` e pintar `#ffffff`.
- [x] 3.2 Passar `claro` ao `FundoSistemaPlanetario`.
- [x] 3.3 Adaptar órbitas, estrelas, nomes, seleção, alças e contorno dos
  desenhos no CSS claro.

## 4. Verificação

- [x] 4.1 Atualizar `verificar-rf025` para fundo padrão, troca, contraste,
  persistência e PDF.
- [x] 4.2 Atualizar `verificar-rf019` para `fundosSistema` e regressão dos cinco
  fundos.
- [x] 4.3 Rodar `npm run verificar:rust`, `npm run build`, RF025, RF019, RF020 e
  `openspec validate --all`.
- [x] 4.4 Atualizar `documents/talecraft.md` e arquivar o change.
