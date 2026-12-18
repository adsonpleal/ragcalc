# Changelog

Todas as mudanças relevantes do projeto estão registradas aqui. O formato é
baseado, de forma flexível, no [Keep a Changelog](https://keepachangelog.com/);
o versionamento é informal enquanto o projeto está pré-1.0. O texto voltado ao
usuário (e a fonte do anúncio automático no Discord após o deploy) fica em
`src/changelog.ts`.

## [0.3.12] — 2026-12-16

### Adicionado

- **Analytics e aviso de cookies.** As cinco páginas carregam o `lt.js` de
  `analytics.latam-tools.com.br`, o script compartilhado por todos os sites do
  latam-tools. Ele pergunta antes: sem o aceite não há cookie nem requisição. O
  rodapé ganhou o link para a página de privacidade, onde dá para mudar a
  resposta.

## [0.3.11] — 2026-11-24

### Removido

- **Trio do Festival da Colheita** do Conjunto de EXP: **[Visual] Batata
  Quente** (31975), **[Visual] Chapéu do Festival da Colheita** (31368) e
  **[Visual] Espetinhos** (31580). O evento encerrou na manutenção de 23/11 e o
  Festival da Neve ocupou o lugar dele a partir de 24/11, conforme a
  [Manutenção Programada de 23.11](https://ro.gnjoyamericas.com/pt/news/notice/457);
  os bônus valiam só durante o evento (29/10 ~ 23/11), como a própria
  `caveats` de cada peça registrava. Saíram com elas os dois conjuntos de +5%
  que a Batata Quente formava. Os espaços de **Visual (Meio)** e **Visual
  (Baixo)** ficam ocultos por não terem mais itens, como já acontecia com
  Visual (Capa); links antigos ignoram os ids removidos.

### Corrigido

- **Tabelas regeradas** contra o
  [ragassets publicado em 24/11](https://assets.latam-tools.com.br/raw/items.json)
  (`Last-Modified: 2026-11-24 04:54 UTC`, a primeira publicação depois da
  manutenção). `classes.json` voltou **byte a byte idêntico** (85 classes):
  nenhuma classe nova, renomeada ou removida. `exp-descriptions.json` passou de
  181 para 178 descrições — exatamente as três dos itens removidos — e seguem os
  mesmos seis ids sem texto no cliente.
- **Descrições da Manopla Sombria de EXP** (24770) e do **Motor Desbravador**
  (480956) atualizadas com o texto novo do cliente. **Nenhum valor de EXP
  mudou**: a Manopla passou a descrever o bônus como +20% com **-10% a partir do
  nv.175**, em vez das duas faixas anteriores (+20% até o nv.174 / +10% no 175 e
  acima), o que dá o mesmo resultado nos dois níveis; no Motor só o peso foi
  corrigido de 0 para 50.

### Notas

- **Nenhum item novo de EXP nesta atualização.** Nem o Festival da Neve
  (24/11 ~ 21/12), nem os 15 novos Visuais de Malangdo, nem o [Visual] Cofrinho
  de Porco (missão do Profeta K) ou o [Visual] Magnus Dominus (Tesouro Diário)
  trazem bônus de EXP: a varredura das 18.304 linhas de `/raw/items.json` não
  achou menção a EXP em nenhum deles.
- O **Passe de Batalha** não tem item nesta lista, então o fim da temporada 2
  em 23/11 não muda nada aqui.
- Continuam fora da lista, pelos mesmos motivos registrados nas versões
  anteriores: as cartas **Baby Shark** (300834) e **Família Tubarão** (300835),
  a **[Visual] Cabeça do Baby Shark** (401367), o **[Visual] Jaow Pirun**
  (401213) e o **[Visual] Olho do Necromante** (410576).

## [0.3.10] — 2026-11-10

### Adicionado

- **Trio do Festival da Colheita** no Conjunto de EXP, com o evento ativo
  (29/10 ~ 23/11, conforme os
  [Patch Notes de 09/11](https://ro.gnjoyamericas.com/pt/news/notice/453)):
  **[Visual] Batata Quente** (31975, +5%), **[Visual] Chapéu do Festival da
  Colheita** (31368) e **[Visual] Espetinhos** (31580), os dois últimos sem EXP
  próprio. Os conjuntos com a Batata Quente somam +5% cada e acumulam: +15% com
  as três peças. A 0.3.9 tinha deixado a Batata Quente de fora justamente por o
  Festival não estar entre os eventos ativos; agora está, e as três peças saem
  do evento (missão do Pedido de Louise e presentes, conforme a
  [manutenção de 28/10](https://ro.gnjoyamericas.com/pt/news/notice/444)).
- **Espaço de Visual (Baixo)** na montagem do conjunto — o pool não existia, e
  sem ele a Batata Quente não teria onde ser equipada. O boneco passa a preferir
  o visual de Baixo ao equipamento de Baixo, como já fazia em Topo, Meio e Capa.
- **Motor Desbravador** (480956) na lista de Capa: +10% de EXP com refino +7 ou
  mais. É o único item de EXP permanente que faltava na lista — o bônus não
  depende de evento.

### Corrigido

- **Tabelas regeradas** contra o
  [ragassets publicado em 10/11](https://assets.latam-tools.com.br/raw/items.json)
  (`Last-Modified: 2026-11-10 01:34 UTC`). `classes.json` (85 classes) e as
  descrições dos 183 itens que já estavam na lista voltaram **byte a byte
  idênticas**: nenhum nome, valor de EXP ou classe mudou nesta atualização do
  cliente. `exp-descriptions.json` passou de 177 para 181 descrições por causa
  dos quatro itens novos; seguem os mesmos seis ids sem texto no cliente.

### Notas

- **Nada foi removido**: nenhum item da lista sumiu do cliente, perdeu a linha
  de EXP ou teve o bônus condicionado a um evento encerrado. Os 23 itens cujo
  valor curado não bate com o texto do cliente são todos os de refino
  progressivo, e cada um já explica a conta em `caveats`.
- **[Visual] Jaow Pirun** (401213) ficou **fora** da lista: o bônus é
  `[Durante o Evento]` e nenhuma nota oficial associa o item a um evento ativo.
  Além disso, os
  [Patch Notes de 28/10](https://ro.gnjoyamericas.com/pt/news/notice/448)
  avisam que a descrição do cliente está **errada** — o efeito correto seria
  EXP +10% (o cliente mostra +5%), e a correção ainda não saiu.
- **[Visual] Olho do Necromante** (410576) também ficou de fora, pelo mesmo
  motivo: bônus `[Durante o Evento]` sem evento ativo correspondente nas notas.
- As cartas **Baby Shark** (300834), **Família Tubarão** (300835) e a
  **[Visual] Cabeça do Baby Shark** (401367) continuam fora, como na 0.3.9: o
  evento encerrou em 12/10 e o slot de Carta (Capa) segue oculto.

## [0.3.9] — 2026-10-15

### Removido

- **Carta Baby Shark** (300834), **Carta Família Tubarão** (300835) e
  **[Visual] Cabeça do Baby Shark** (401367): os bônus de EXP são exclusivos
  do evento, encerrado na manutenção de 14/10 conforme as
  [notas oficiais](https://ro.gnjoyamericas.com/en/news/notice/440).
  A **Bolsa do Baby Shark** (480824) permanece com +10%: sua descrição não
  condiciona o bônus ao evento. O slot Carta (Capa) fica oculto por não ter
  mais itens; links antigos ignoram os ids removidos. A grade principal agora
  filtra slots vazios antes de renderizar, evitando erro ao abrir a calculadora
  sem o pool de cartas de capa.

### Corrigido

- **Nove pares de Sombrios de raça** conferidos contra
  [/raw/items.json do ragassets](https://assets.latam-tools.com.br/raw/items.json),
  publicado em 15/10. Os Escudos do Açougueiro, Carniceiro, Inseticida,
  Pescador, Matador, Satanista, Colecionador, Exorcista e Jardineiro contavam
  +3% sozinhos; agora o bônus fica em `sets` e exige a Greva correspondente.
  Adicionadas as nove Grevas (24062, 24064–24071), sem EXP próprio, com links,
  notas de conjunto e descrições do cliente.
- `exp-descriptions.json` regerado: 177 descrições para 183 itens (os mesmos
  seis ids sem texto no cliente). As classes e as descrições dos itens que
  permaneceram já coincidiam com a fonte; nenhum nome ou valor foi alterado
  sem evidência. A Batata-doce na Boca (31975) continua fora da lista: seu
  bônus depende do Festival da Colheita, ausente dos eventos ativos nas notas
  oficiais de 14/10.

## [0.3.8] — 2026-09-30

### Corrigido

- **Descrições de 10 itens do Conjunto de EXP** sincronizadas com o texto mais
  recente do cliente via ragassets. A Bolsa do Baby Shark agora descreve
  corretamente HP máx. +20, SP máx. +2 por nível de base e a conversão de dano
  físico em SP. Os bônus de EXP e a lista de classes não mudaram.

## [0.3.7] — 2026-09-15

### Alterado

- **Slots de encantamento só abrem com um item-base que aceita o encantamento.**
  Sem ele o slot fica esmaecido, não abre o seletor e diz o que falta ("Requer
  Chapéu de Oficial-LT", "Requer um Balão Poring"); as linhas do encantamento
  nas tabelas também ficam desabilitadas. Tirar ou trocar o item-base por um que
  não aceita remove o encantamento e o grau dele, e um link compartilhado com
  encantamento órfão é limpo ao abrir. Com isso some a exibição de encantamento
  "inativo" (+0% com aviso) da 0.3.6, que deixou de ser alcançável;
  `computeBreakdown` continua zerando um encantamento sem base.

## [0.3.6] — 2026-09-15

### Adicionado

- **Descrição do item ao passar o mouse**, no molde do popover do
  latam-ro-calc: cartão branco (as cores `^RRGGBB` do cliente são pensadas para
  fundo claro), largura de leitura (`min(90vw, 34rem)`), rolagem própria acima
  de 85vh e continua aberto com o ponteiro em cima, para rolar e copiar.
  Aparece ao lado do alvo (direita, senão esquerda, senão abaixo) e sempre dentro
  da janela; 350 ms para abrir, 150 ms de folga para atravessar até ele, Esc
  fecha. Desligado em telas sem hover. Gatilho é qualquer `[data-desc-id]`
  (slot preenchido, linha do seletor, Lista de Equipamentos, tabelas), por
  delegação no root, porque a tela re-renderiza com `innerHTML`.
  - `src/components/item-tooltip.ts` (popover), `src/lib/item-desc.ts`
    (`formatItemDescription`: cores, `<NAVI>` sem coordenadas, escape de HTML).
  - `src/lib/exp-descriptions.json`, gerado por
    **`tools/sync-item-descriptions.mjs`** a partir de `/raw/items.json` do
    ragassets, só com os ids de `exp-items.json`. Carregado por `import()`:
    vira um chunk próprio (94 kB, 12 kB gzip) que só baixa no primeiro hover.
  - 171 de 177 itens têm texto; os 6 sem descrição no cliente mostram um aviso.
  - A skill `sync-with-ragassets` passa a cobrir esse arquivo.
- **Itens da colaboração Baby Shark** no Conjunto de EXP, que chegaram na
  atualização do cliente de 2026-09-14: Bolsa do Baby Shark (480824, capa, 10%),
  [Visual] Cabeça do Baby Shark (401367, 5%), Carta Baby Shark (300834) e Carta
  Família Tubarão (300835), 15% cada. Os três últimos trazem o bônus sob
  `[Durante o Evento]` no cliente, então saem quando o evento acabar, como os do
  Kumamon e das Pipocas.
- **Pool `cartaCapa`** (slot "Carta (Capa)"), sob a Capa na grade principal.
  Permalinks são por id, então links antigos não mudam.
- **Ventilador Portátil-LT** (490374) e **Ventilador Quebrado-LT** (490375):
  10% até o nv. 174, 5% no 175+, nível necessário 100 (então 0 na faixa ≤99).
  Os ids já existiam, mas até esta atualização a descrição do cliente era só o
  texto de ambientação, sem efeitos.

- **Encantamentos que dependem do item-base.** Campo opcional `requires` em
  `ExpItem` (ids aceitos como base); `computeBreakdown` zera o item e marca
  `inactive` quando nenhum deles está equipado, e a tela mostra +0% com o
  motivo. Dois pools novos, como sub-slots na grade principal:
  - `encantoBaixo` — 3º slot dos 10 Balões Poring (19143, 19146–19154; não os
    Balões da Família Poring): Mestre dos Mestres (311004, +5%) e Mestre
    <raça> (310994–311003, +5% contra a raça).
  - `encantoTopo` — 4º slot do **Chapéu de Oficial-LT** (400445, adicionado ao
    Topo com 0% próprio): Medalha de Experiência (312406, 10% até o nv. 174 / 4%
    no 175+) e Medalha de <raça> (312407–312416, 15% / 7%). Nv. necessário 100,
    então 0 na faixa ≤99.

  Tabelas de encanto e chances vêm das predefinições `Balões_Poring` e
  `Chapeu_Oficial` do bROWiki; os valores, das descrições do cliente.
- **Seletor de grau** no slot de encanto cujo item tem `gradeBonus` (hoje, as
  Medalhas do Chapéu de Oficial-LT). `exp` guarda o valor sem grau e
  `gradeBonus` os adicionais de "Grau X ou mais", que se somam: Medalha de
  Experiência +1/+2/+3 (16% no Grau B até o nv. 174), Medalhas de raça +1/+3/+5
  (24%). Grau A recebe o mesmo que B, porque o cliente não tem faixa própria
  para ele. O grau não soma numa faixa em que o item vale 0 (≤99, o chapéu
  exige nv. 100). `itemExp()` em `exp-math.ts` faz a conta; `computeBreakdown`
  e `totalExp` recebem os graus por id de item. O grau vai no permalink como
  `gd=encantoTopo.B`, por slot, então trocar de Medalha mantém o grau do chapéu.

### Removido

- **Amigo Cinnamoroll** (480245, capa, 10%). O item ainda não existe no LATAM: o
  cliente não tem nome nem descrição para ele (`name: null` em `/raw/items.json`)
  e o mercado nunca o viu. Não fazia parte de nenhum conjunto. Volta quando o
  cliente trouxer o item.

### Corrigido

- **Setas de girar o personagem invertidas.** `bodyDir` sobe no sentido oposto
  ao que as setas mostravam; os passos de ← e → foram trocados (`data-rot`).

Achados conferindo os 149 itens contra `/raw/items.json` do ragassets:

- **Carta Am Mut** (4245) estava em `cartaArmadura`; o cliente diz "Equipa em:
  Calçado".
- **Escudo/Greva Sombria do Novato** (24213/24212): +1% a cada **2** refinos,
  não por refino — 5% no +10, não 10%.
- **Escudo/Greva Sombria Avançada** (24215/24214): +1% a cada **3** refinos (3%
  no +10) e nível 100–149, então a faixa ≤99 passa a 0, e o conjunto também
  deixa de valer nela.
- **Grevas do Iniciante, do Novato e Avançada** estavam com 0% ("sem EXP
  próprio"); cada uma tem o mesmo bônus por refino do escudo do par.
- `view` preenchido onde o cliente tem sprite e o arquivo tinha `null`:
  Protetor das Marés e Protetor de Preamar (870), Lápis Vermelho (931), Asas de
  Anjo (38), Coroa do Líder (93). Os parceiros de conjunto passam a aparecer na
  prévia do personagem.
- Ressalvas do Elmo do Dragão e do Protetor de Preamar reescritas com o texto do
  cliente (a posição "a confirmar" é Topo).

## [0.3.5] — 2026-08-18

### Adicionado

- **Espírito da Chung E com slot** (id 19136) na lista de Topo do Conjunto de
  EXP. É o mesmo chapéu do 19135 já listado, na versão com slot de carta vendida
  pelo NPC do item mall (`Spirit_Of_Chung_E_`, `slots: 1`), com o mesmo bônus de
  EXP. Segue a convenção dos outros pares de mesmo nome (13001/13030,
  19117/19118): nome idêntico, diferença explicada em `caveats`.

### Corrigido

- **Espírito da Chung E** (id 19135) valia 1% em todas as faixas, sem ressalva.
  O bônus é de +1% **a cada 2 refinos**, então o valor certo pela convenção do
  arquivo — que registra o item no refino máximo praticável — é 5% no +10, como
  já era feito nas dez Mochilas de Amistr, que têm exatamente a mesma mecânica.
  O item estava assim desde o commit que criou a calculadora.

### Sincronizado

- `src/lib/classes.json` regerado do ragassets após a atualização do cliente de
  2026-08-18: **sem mudanças** (85 classes). A atualização trouxe só 19 sprites
  novos, todos de monstro (`geffen_mage_1..12`, `fei_kanabian`, `golem`,
  `fenrir`, `md_airboat_boss`, `giant_honet`), nenhum equipamento.

### Corrigido (interno)

- `tools/sync-classes.mjs` perdeu o shebang `#!/usr/bin/env node`. O Node ignora
  shebang, mas o transform do vite-node não, então
  `tools/sync-classes.test.mjs` quebrava na coleta com
  `SyntaxError: Invalid or unexpected token` e **nunca chegou a rodar** desde que
  foi escrito. Com isso, os 9 testes do arquivo passaram a rodar de fato — entre
  eles o que garante que `src/lib/classes.json` é exatamente a saída do script.
  O script sempre foi chamado como `node tools/sync-classes.mjs`, então nada
  dependia do shebang.

## [0.3.4] — 2026-08-16

### Adicionado

- Links de **"Reportar um problema"** e **"Acompanhar os reportes"** no rodapé,
  apontando para o rastreador unificado das ferramentas do RO LATAM
  (`https://issues.latam-tools.com.br`, filtrado por `?projeto=calc`). Até agora
  o projeto não tinha nenhum caminho de report: só o Discord, que continua no
  rodapé — isto é adição, não substituição.
- **`src/lib/site-footer.ts`**, exportando `footerHtml(version)`.

### Alterado

- `src/home.ts`, `src/components/calculator-view.ts`,
  `src/components/exp-view.ts` e `src/components/martelo-view.ts` passam a
  chamar `footerHtml(APP_VERSION)`. A marcação do rodapé estava copiada
  literalmente nos quatro arquivos, então mexer em um só deixava três telas
  para trás — foi exatamente esse risco que motivou a extração.

## [0.3.3] — 2026-08-11

### Adicionado

- **`tools/sync-classes.mjs`** — gera `src/lib/classes.json` a partir de
  `https://assets.latam-tools.com.br/raw/classes.json` (projeto irmão ragassets,
  que extrai a tabela do GRF do cliente LATAM). Aceita `--input` para ler um
  arquivo local, além de `--url` e `--out`. Substitui a cópia manual vinda do
  `public/db/classes.json` do latamvisuais, que era como o arquivo ficava
  desatualizado sem ninguém perceber. Documentado em
  `.claude/skills/sync-with-ragassets/SKILL.md`.
- **Druida** (id 4308), a quarta classe dos Dorams, que faltava na lista.
- Testes: `tools/sync-classes.test.mjs` (transformação, sobre uma fatia real da
  tabela de origem em `tools/fixtures/classes-raw.json`, sem rede) e
  `src/lib/classes.test.ts` (saída de `CLASSES` fixada por classe).

### Alterado

- `src/lib/classes.json` passa a conter só o que o app consome
  (`{id, jt, name, group, genders}`): 22.8 kB → 8.1 kB. As paletas de cor de
  roupa eram herança da cópia do latamvisuais e nunca foram lidas aqui — o que
  o app usa delas (existe sprite masculino/feminino?) virou `genders`, calculado
  na geração em vez de a cada carga da página.
- `group` é classificação nossa (não existe na origem) e agora mora em `GROUPS`,
  em `tools/sync-classes.mjs`, que também fixa a ordem da lista. Uma classe nova
  na origem sem grupo faz o script falhar em vez de escrever a tabela.
- Nomes corrigidos para os rótulos do próprio cliente LATAM: Arquimágico
  (era `Magus`), Poeta (`Maestro`), Assassino (`Executor`), Hiperaprendiz
  (`Hyper Novice`), Mestre Celestial (`Sky Emperor`), Asceta (`Soul Ascetic`) e
  Guerrilheiro (`Night Watch`).

### Removido

- `JOB_ICON_FALLBACK` em `src/lib/classes.ts`. Ele existia porque a cópia manual
  não trazia o `renderId` e o ragassets não servia `/icons/job/<id>.png` para as
  quartas classes expandidas; hoje serve para 4302–4308, e o id do arquivo já é
  o `renderId`. As classes que caíam no fallback voltam ao emblema de classe em
  vez do render de sprite.

## [0.3.2] — 2026-07-25

### Removido

- **Itens dos eventos do Kumamon e das Pipocas** na Calculadora de Conjunto de
  EXP — os eventos acabaram e os efeitos foram deletados: `[Visual] Pipocas
  Saltitantes` (31518), `[Visual] Peruca de Pipoca` (31736), `[Visual] Capuz de
  Kumamon` (400799), `[Visual] Pipoquinho` (410069) e `[Visual] Mochila de
  Kumamon` (480559), além do bônus de conjunto Capuz + Mochila de Kumamon (+5%).

### Alterado

- Os espaços cujo conjunto de itens ficou vazio deixam de ser exibidos na grade
  e nas tabelas por espaço (`SLOTS` agora filtra os pools sem itens em
  `src/lib/exp-data.ts`). Na prática, somem Visual (Meio) e Visual (Capa).
  Links compartilhados antigos continuam funcionando: ids desconhecidos já eram
  ignorados na leitura do permalink.

## [0.3.1] — 2026-07-23

### Adicionado

- **[Aluguel] Snorkel** (item 19275) na Calculadora de Conjunto de EXP —
  chapéu de espaço médio que dá EXP +5% contra a raça Peixe. Detectado na
  atualização do cliente (GRF) extraindo os itens com bônus de EXP do
  `iteminfo_new.lub`.

## [0.3.0] — 2026-07-09

### Adicionado

- **Calculadora de Conjunto de EXP** (`calc/exp`). Monta um conjunto de
  equipamentos que maximiza o "+% de EXP ao derrotar monstros": grade de espaços
  de equipamento, tabelas de itens por espaço, regras de bônus de conjunto,
  totais por faixa de nível, link compartilhável e uma prévia do personagem via
  ragassets com seletores de classe, gênero, ação e rotação.
- **Anúncio de novidades no Discord após o deploy.** O `tools/post-novidades.mjs`
  publica a entrada mais recente de `src/changelog.ts` como um embed no canal
  #novidades após um deploy bem-sucedido. Integrado ao
  `.github/workflows/deploy.yml`, disparado apenas quando a versão no topo do
  changelog muda. Requer o segredo de repositório `DISCORD_BOT_TOKEN`.

## [0.2.0] — 2026-05-08

### Adicionado

- **Calculadora do Martelo de Refino Sombrio** (`calc/martelo`).

## [0.1.0] — 2026-05-07

### Adicionado

- Lançamento inicial com as calculadoras de encantamento de insígnia do Chapéu
  Memorável e da Diadema Temporal.
