## 1. Título

- [x] 1.1 Montar o título com `Nova/Editar + tipo`.
- [x] 1.2 Atualizar o `aria-label` e cobrir corpo, sistema e Localidade comum.

## 2. Descrição

- [x] 2.1 Transportar `descricao` em `LocalidadeNoMapa` e `LocalidadeArvore`.
- [x] 2.2 Manter a descrição ao adicionar/editar Localidade pelo mapa.
- [x] 2.3 Criar o quadro abaixo de Propriedades com placeholder e rolagem.
- [x] 2.4 Ajustar o layout do painel direito.

## 3. Auto-save

- [x] 3.1 Criar o intervalo de 10 s e a checagem de pendência.
- [x] 3.2 Evitar concorrência com o Salvar manual.
- [x] 3.3 Não mostrar aviso nem recarregar a lista no auto-save.
- [x] 3.4 Limpar o timer ao sair do editor.

## 4. Verificação

- [x] 4.1 Teste Rust da descrição no `obter_mapa`.
- [x] 4.2 Atualizar `verificar-rf025` para título, descrição e auto-save.
- [x] 4.3 Atualizar `verificar-rf019` para a descrição em Prédio/Casa.
- [x] 4.4 Rodar `npm run verificar:rust`, `npm run build`, RF025, RF019, RF018 e
  RF020.
- [x] 4.5 Rodar `openspec validate --all` e arquivar o change.
