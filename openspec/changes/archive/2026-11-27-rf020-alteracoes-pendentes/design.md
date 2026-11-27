## Context

A navegação do app é feita por estado React (`App` decide a casca raiz ou do
livro; `TelaLivro` decide a seção). Não há router com evento global de saída, e
os editores vivem em componentes independentes. A detecção de pendência já
existia em dois lugares para exportar PDF (`TelaPersonagem` e `TelaMundo`) e no
editor de mapa (`MapaEditor`), mas não era compartilhada.

## Goals / Non-Goals

**Goals**

- Uma única guarda para todas as páginas editáveis, sem duplicar a modal em cada
  tela.
- Detectar pendência também em registros novos e em modais.
- Interceptar navegação, seleções internas, recarga e fechamento da janela.
- Manter o selo visível e acessível em qualquer página.
- Ser tolerante a diferenças de ordem/formato para não gerar falso positivo.

**Non-Goals**

- Salvar automaticamente.
- Criar editor de rascunho persistente.
- Alterar regras de domínio, banco ou validações existentes.
- Guardar busca, filtros, tema ou aba ativa como pendência.

## Decisions

### D1 — Contexto com registro por fonte

`ProvedorAlteracoesPendentes` mantém um `Map` de fontes em `useRef`, e a lista de
pendentes em estado para renderizar o selo. Cada formulário chama
`useAlteracoesPendentes(pendente, { rotulo, grupo })`; o hook usa `useId()` e
registra/limpa a fonte em `useEffect`.

O valor do contexto contém apenas funções estáveis (`registrar`, `remover`,
`solicitarSaida`, `temPendencia`). Incluir a lista de fontes no valor faria cada
registro disparar o efeito de todas as fontes e criar um laço.

### D2 — Ação guardada com grupos

`solicitarSaida(acao, { grupos })` executa a ação direto quando o grupo está
limpo; caso contrário, guarda a ação e abre a modal. Os grupos são:

- `pagina`: Dados do Livro, Personagem e Mundo;
- `capitulo`: painel do capítulo;
- `vinculo`: detalhe do personagem no livro;
- `mapa`: editor de mapa;
- `modal`: qualquer modal de cadastro/seleção.

Navegação entre páginas consulta todos os grupos. Ações internas consultam só o
grupo que será desmontado, para não avisar quando o formulário continua montado.

### D3 — Comparação normalizada

`src/comparacao.js` faz igualdade profunda. Listas sem ordem (subgêneros e
humor) passam por `listaOrdenada`; o capítulo normaliza `numero` para string e
ordena os personagens por `personagemId`; os cenários mantêm a ordem. Registros
novos comparam com o objeto vazio, não com `null`.

### D4 — Fechamento da janela

`beforeunload` cobre reload/navegação do WebView. No Tauri,
`getCurrentWindow().onCloseRequested` chama `preventDefault()` e abre a mesma
modal; a confirmação usa `destroy()` com uma flag `ignorarFechamento` para não
reabrir o aviso. A capability ganha `core:window:allow-close` e
`core:window:allow-destroy`.

### D5 — Modal e selo no design system

A modal reutiliza `.modal`, com `z-index: 120` para ficar acima dos modais
comuns. O selo é fixo no canto inferior direito, usa `--warn`/`--bg-raised` e
não intercepta cliques (`pointer-events: none`). As janelas ocultas de documento
não têm fontes pendentes, portanto não exibem selo.

## Risks / Trade-offs

- **Falso positivo em comparação** → normalização por formulário e teste E2E
  cobrindo salvar/continuar.
- **Bloqueio de verificadores que navegam com formulário sujo** → scripts
  passaram a confirmar **Sair sem salvar** antes de `Page.navigate`/troca de
  tela.
- **Fechamento em laço** → flag `ignorarFechamento` antes de `destroy()`.
- **Selo sobre modais** → modal acima do selo; o selo fica no rodapé e não
  recebe ponteiro.

## Migration Plan

Sem migração. As permissões entram em `default.json` e exigem recompilar o
binário Tauri. Rollback é remover o provedor do `main.jsx` e as chamadas de
guarda; nenhum dado é alterado.

## Open Questions

Nenhuma no fechamento.
