## 1. Modal

- [x] 1.1 Remover a grade de seleção de Tipo do corpo celeste.
- [x] 1.2 Abrir com o tipo definido pela paleta/corpo e manter o contexto
  somente leitura.
- [x] 1.3 Manter apenas a grade de variantes em imagem.
- [x] 1.4 Remover os estilos da grade de tipos.

## 2. Salvamento no mapa

- [x] 2.1 Passar a entrada salva da modal para o editor.
- [x] 2.2 Inserir o corpo no mapa imediatamente, sem esperar a recarga.
- [x] 2.3 Atualizar a variante no item do mapa ao editar.
- [x] 2.4 Usar `docRef.current` no Salvar do mapa.
- [x] 2.5 Verificar que selecionar corpo/variante não abre o diálogo de
  pendências.

## 3. Verificação

- [x] 3.1 Atualizar `verificar-rf025.mjs` para tipo fixo, variantes em imagem e
  persistência da variante.
- [x] 3.2 Rodar `npm run build`, `verificar-rf025`, RF019 e RF018.
- [x] 3.3 Rodar `npm run verificar:rust` e `openspec validate --all`.
