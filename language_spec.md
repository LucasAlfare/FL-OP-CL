# DSL One Piece TCG 1.11

## 0. Objetivo e pipeline

A DSL é o contrato entre o texto de uma carta e a engine. Ela representa, em JSON, os dados impressos, as habilidades, os custos, as condições, os alvos, as permissões e os efeitos de cada carta.

Pipeline:

1. Obter os dados brutos da carta.
2. Traduzir o texto para JSON usando a DSL.
3. Validar o JSON pelo schema desta especificação.
4. Validar referências, bindings e regras semânticas.
5. Conferir o resultado contra o texto original e suas erratas.
6. Revisar a carta e executar cenários de aceitação.
7. Armazenar somente cartas aprovadas.
8. Durante a partida, a engine lê exclusivamente os dados estruturados aprovados.

A LLM atua somente na preparação do banco de cartas. A engine não chama LLM e nunca interpreta texto de carta em linguagem natural.

### Autoridade das regras

- Texto oficial da carta, considerando erratas aplicáveis.
- Comprehensive Rules oficial 1.2.2, de 24/12/2026 (https://en.onepiece-cardgame.com/pdf/rule_comprehensive.pdf).
- Esta especificação, para definir como representar os efeitos em JSON.

A DSL não substitui o Comprehensive Rules. Ela descreve o que a carta faz; a engine executa o efeito respeitando as regras do jogo.

Se um texto não puder ser representado, a carta deve ser marcada como `unimplemented`. Não se deve inventar operações nem criar exceções por ID de carta na engine.

## 1. Responsabilidades

| Assunto                                    | DSL                                                                          | Engine                                                   |
|--------------------------------------------|------------------------------------------------------------------------------|----------------------------------------------------------|
| Dados impressos, cores, atributos e traits | Declara                                                                      | Lê                                                       |
| Keywords impressas ou concedidas           | Declara                                                                      | Implementa a regra                                       |
| Habilidades, condições, custos e efeitos   | Declara                                                                      | Executa                                                  |
| Ativação de habilidade de outra carta      | Declara a instância por binding e identifica a habilidade por seus atributos | Resolve a referência e executa a habilidade identificada |
| Seleção de cartas e escolhas               | Declara critérios e responsável                                              | Cria e valida decisões                                   |
| Timings e gatilhos                         | Declara                                                                      | Controla a janela de ativação                            |
| Eventos observáveis                        | Declara tipos de evento e filtros de ocorrência e ator                       | Registra ocorrências e identifica os eventos observáveis |
| Resultados terminais                       | Declara o jogador afetado e o resultado                                      | Determina e registra o encerramento da partida           |
| Regras de turno, batalha e dano            | —                                                                            | Implementa                                               |
| Permissões de ações                        | Declara ação, ator e escopo de alvos                                         | Calcula e valida as ações legais                         |
| Ordem de resolução e substituições         | Declara o que dispara ou substitui                                           | Aplica a ordem normativa                                 |
| Estado, RNG e informação oculta            | —                                                                            | Implementa                                               |
| Regras de construção do deck               | Declara restrições e exceções                                                | Aplica as regras e valida a composição do deck           |
| Interface, rede e salas                    | —                                                                            | Camada externa                                           |

## 2. Envelope da carta

Cada carta é um objeto JSON com os seguintes campos:

| Campo                | Tipo            | Obrigatório | Significado                                                                 |
|----------------------|-----------------|------------:|-----------------------------------------------------------------------------|
| `dsl_version`        | string          |         Sim | Deve ser `"1.11"`.                                                          |
| `rules_version`      | string          |         Sim | Versão das regras usadas na tradução.                                       |
| `id`                 | string          |         Sim | Identificador oficial da carta.                                             |
| `name`               | string          |         Sim | Nome impresso.                                                              |
| `status`             | enum            |         Sim | `implemented` ou `unimplemented`.                                           |
| `card_type`          | enum            |         Sim | `LEADER`, `CHARACTER`, `EVENT`, `STAGE` ou `DON`.                           |
| `colors`             | array           |         Sim | Cores impressas; pode ser vazio para cartas sem cor.                        |
| `attributes`         | array           |         Não | `SLASH`, `STRIKE`, `RANGED`, `WISDOM`, `SPECIAL` ou `UNKNOWN`.              |
| `cost`               | integer ou null |         Não | Custo impresso.                                                             |
| `power`              | integer ou null |         Não | Poder impresso.                                                             |
| `counter`            | integer ou null |         Não | Counter impresso; `null` significa que a carta não possui Counter impresso. |
| `life`               | integer         |       Líder | Vida impressa do Líder.                                                     |
| `traits`             | array           |         Não | Tipos impressos, como `Rocks Pirates`.                                      |
| `keywords`           | array           |         Não | Keywords impressas.                                                         |
| `abilities`          | array           |         Sim | Habilidades da carta.                                                       |
| `errata`             | array           |         Não | Erratas aplicáveis.                                                         |
| `source_text`        | string          |         Não | Texto original para auditoria.                                              |
| `also_names`         | array           |         Não | Outros nomes explicitamente reconhecidos pelo texto da carta.               |
| `unsupported_reason` | string          | Condicional | Obrigatório quando `status` é `unimplemented`.                              |

`life` deve existir somente em Líderes e deve ser um inteiro não negativo. `cost`, `power` e `counter` podem ser `null` quando não houver valor impresso. Para verificações numéricas, `counter: null` equivale a zero, mas continua diferente de um Counter impresso.

`attributes`, `traits`, `keywords`, `errata` e `also_names` podem ser omitidos quando não se aplicarem. `colors` e `abilities` devem sempre existir, mesmo que sejam arrays vazios.

### Status

- `implemented`: todas as habilidades estão representadas e validadas.
- `unimplemented`: a carta ainda não pode ser representada integralmente. Nesse caso, `abilities` deve ser `[]` e `unsupported_reason` deve indicar o trecho não suportado. Não se permite representar parcialmente uma carta como implementada.

## 3. Abilities

Uma habilidade é um objeto com um dos seguintes valores em `kind`:

| `kind`        | Campos obrigatórios | Função                                                       |
|---------------|---------------------|--------------------------------------------------------------|
| `triggered`   | `timing`, `effect`  | Habilidade que dispara em um evento ou timing.               |
| `activated`   | `timing`, `effect`  | Habilidade que o jogador pode ativar na janela indicada.     |
| `static`      | `modifiers`         | Efeito contínuo enquanto a fonte estiver em uma zona válida. |
| `replacement` | `replaces`, `with`  | Substitui um evento que ocorreria.                           |
| `deck_rule`   | `rule`              | Declara uma exceção ou restrição de montagem do deck.        |

Uma habilidade `deck_rule` declara uma regra aplicável durante a construção e a validação de um deck. Não é uma habilidade ativada ou resolvida durante a partida. Conforme a regra 5-1-2-4 do Comprehensive Rules, efeitos relacionados à construção do deck são tratados como efeitos permanentes para esse processo e substituem a regra geral correspondente somente no escopo determinado pelo texto do efeito.

As regras disponíveis são:

* `forbid_in_deck`: proíbe a inclusão de qualquer carta que corresponda ao filtro declarado.
* `unlimited_copies: true`: remove o limite padrão de quatro cópias para cartas com o mesmo número de carta da fonte da habilidade. Não remove outras restrições de construção do deck.
* `max_in_deck`: estabelece a quantidade máxima de cartas que correspondem ao filtro declarado. `filter` identifica as cartas contadas e `count` estabelece o limite máximo, sendo zero permitido.

O filtro de uma regra de construção de deck é avaliado sobre as características da definição das cartas, não sobre estados que somente existem durante uma partida, como cartas descansadas, cartas atacando ou DON!! anexados.

Cada regra declarada deve ser aplicada em conjunto com as demais regras de construção do deck. `unlimited_copies` não remove o tamanho obrigatório do deck, as restrições de cor do Líder, as categorias permitidas nem um limite explícito estabelecido por outra regra de construção. Uma carta que possua uma regra de construção não deve ser automaticamente tratada como uma carta sem efeito base.

Campos adicionais permitidos conforme o tipo:

- `id`: identificador local e estável da habilidade.
- `condition`: condição de ativação ou aplicação.
- `cost`: lista de custos.
- `optional`: permite que o jogador recuse a habilidade ou o efeito ao qual o custo está associado.
- `once_per_turn`: limita a uma utilização por turno e por instância da carta.
- `once_per_turn_key`: compartilha a mesma limitação entre habilidades que usam a mesma chave.
- `don_requirement`: exige DON!! anexados à carta que é a fonte da habilidade.
- `active_zones`: zonas nas quais uma habilidade estática ou de substituição permanece ativa.

### `condition`

Em habilidades `triggered` e `activated`, a condição é verificada na janela de ativação. Se não for satisfeita, a habilidade não é oferecida nem ativada.

Para habilidades `triggered` com `timing: "ON_EVENT"`, a condição é avaliada no momento em que o evento correspondente é registrado, considerando o estado imediatamente após a ocorrência do evento. Quando satisfeita, a ativação pendente preserva esse resultado e não é cancelada por mudanças posteriores de estado ocorridas antes da resolução da habilidade.

Em habilidades `static`, a condição é continuamente reavaliada sempre que o estado relevante muda.

Uma condição falsa não paga custos e não cria decisão pendente.

### `optional`

`optional: true` significa que o jogador pode recusar a ativação, o custo ou a aplicação opcional indicada pela habilidade. Quando recusa, nenhum custo é pago e o efeito não é executado.

Em uma habilidade `replacement`, recusar a substituição significa que o evento original não é substituído e continua normalmente, conforme as regras do jogo.

`optional` não substitui `choose`: `optional` representa aceitar ou recusar; `choose` representa selecionar uma entre duas ou mais opções.

### `once_per_turn` e `once_per_turn_key`

`once_per_turn: true` limita a ativação e a resolução da habilidade a uma vez por turno e por instância da carta.

Se um texto possuir duas ou mais habilidades que compartilham o mesmo limite, todas devem utilizar a mesma `once_per_turn_key`. A engine registra a chave por instância da carta. Assim, a utilização do limite por uma dessas habilidades impede a utilização pelas demais habilidades que compartilham a chave durante o mesmo turno.

Sem `once_per_turn_key`, cada habilidade possui seu próprio limite.

Quando uma habilidade com limite `once_per_turn` é ativada e resolvida, o limite fica consumido durante aquele turno. Se a habilidade for ativada e, durante o pagamento de seus custos, o jogador se tornar incapaz de pagar um custo restante, deverá pagar os custos ainda possíveis, a operação posterior aos custos não será resolvida e o limite `once_per_turn` continuará consumido, conforme as regras 8-3-1-3-1 e 10-2-13-5 do Comprehensive Rules.

Uma habilidade que não chega a ser ativada por condição não satisfeita, efeito invalidado, timing impedido ou impossibilidade de pagar integralmente os custos antes de sua ativação não consome o limite. A impossibilidade de pagamento anterior à ativação é diferente da interrupção do pagamento depois que a habilidade já foi ativada.

### `don_requirement`

Exige a quantidade indicada de DON!! anexados à carta que é a fonte da habilidade. Não conta DON!! na área de custo.

É verificado no momento de ativação de uma habilidade `triggered` ou `activated`; em uma habilidade `static`, é continuamente reavaliado.

### `active_zones`

Define em quais zonas a fonte pode manter a habilidade ativa:

`LEADER`, `FIELD`, `STAGE`, `HAND`, `LIFE`, `DECK`, `TRASH`.

Quando omitido em `static` ou `replacement`, o padrão é `["LEADER","FIELD","STAGE"]`.

A zona da fonte controla a existência da habilidade. Os destinatários e escopos de seus modificadores são definidos pelos campos específicos de cada tipo, incluindo `target`, `actor` e `target_scope`.

Exemplo: uma carta na mão pode ter uma habilidade estática que altera seu Counter, desde que declare `active_zones: ["HAND"]`.

## 4. Timings

Valores aceitos:

- `START_OF_GAME`
- `ON_PLAY`
- `WHEN_ATTACKING`
- `ON_OPPONENT_ATTACK`
- `ON_YOUR_LEADER_ATTACK`
- `ON_YOUR_LEADER_ATTACKED`
- `BLOCK_STEP`
- `ON_BLOCK`
- `ON_K_O`
- `ON_LIFE_DAMAGE`
- `ON_DON_ATTACHED`
- `ON_REMOVED_FROM_FIELD`
- `ON_YOUR_ACTIVATES_EVENT`
- `ON_OPPONENT_ACTIVATES_EVENT`
- `START_OF_YOUR_TURN`
- `END_OF_YOUR_TURN`
- `END_OF_OPPONENT_TURN`
- `MAIN`
- `COUNTER`
- `TRIGGER`
- `ON_EVENT`

Semântica:

- `START_OF_GAME`: resolve na preparação da partida, na janela prevista pelas regras.
- `ON_PLAY`: dispara quando a carta é jogada e entra na zona correspondente.
- `WHEN_ATTACKING`: dispara quando a própria carta declara um ataque.
- `ON_OPPONENT_ATTACK`: dispara quando o oponente declara um ataque.
- `ON_YOUR_LEADER_ATTACK`: dispara quando o Líder do controlador declara um ataque.
- `ON_YOUR_LEADER_ATTACKED`: dispara quando o Líder do controlador é escolhido como alvo de um ataque.
- `BLOCK_STEP`: janela de declaração de Blocker.
- `ON_BLOCK`: identifica o timing das habilidades automáticas da própria carta quando ela é efetivamente ativada como Blocker durante o Block Step. Não representa uma tentativa inválida de bloqueio nem uma observação global de todas as ativações de Blocker. Para observar globalmente essas ocorrências, utilize `ON_EVENT` com `event.type: "BLOCKER_ACTIVATED"`.
- `ON_K_O`: identifica o timing de uma habilidade automática quando a própria carta é efetivamente K.O.'d na área de Personagem. A habilidade é ativada enquanto a carta ainda está nessa área; depois da ativação, a carta é movimentada para a Lixeira e o efeito é resolvido enquanto sua fonte está na Lixeira, conforme a regra 10-2-17 do Comprehensive Rules.
- `ON_LIFE_DAMAGE`: dispara quando o jogador sofre dano na Vida.
- `ON_DON_ATTACHED`: dispara quando DON!! é anexado à carta.
- `ON_REMOVED_FROM_FIELD`: dispara quando uma carta sai da área de Personagem ou Stage.
- `ON_YOUR_ACTIVATES_EVENT`: dispara quando o controlador ativa um Evento.
- `ON_OPPONENT_ACTIVATES_EVENT`: dispara quando o oponente ativa um Evento.
- `START_OF_YOUR_TURN`: início do turno do controlador.
- `END_OF_YOUR_TURN`: fim do turno do controlador.
- `END_OF_OPPONENT_TURN`: fim do turno do oponente.
- `MAIN`: janela de ativação manual da Main Phase.
- `COUNTER`: janela de ativação de efeitos de Counter.
- `TRIGGER`: identifica uma habilidade automática impressa como `[Trigger]`. Durante o processamento normal de dano na Vida, quando uma carta com `[Trigger]` é adicionada à mão a partir da Vida, seu controlador pode revelá-la e ativar essa habilidade em vez de adicioná-la à mão sem revelá-la. Se a carta da Vida não puder ser adicionada à mão devido a um efeito ou substituição, seu `[Trigger]` não pode ser ativado. Quando um Trigger é ativado pelo procedimento normal de dano na Vida, a carta não pertence a nenhuma área durante a resolução do efeito e, depois da resolução, é enviada à Lixeira, salvo indicação contrária. A habilidade também pode ser ativada externamente por uma operação `activate_ability` que a identifique explicitamente. Essa ativação externa não executa automaticamente o procedimento de dano na Vida, não remove a carta de sua zona e não a movimenta para a Lixeira.
- `ON_EVENT`: gatilho definido por um objeto `event`.

As janelas específicas do Líder existem para não disparar um efeito de batalha do Líder quando outro Personagem ataca ou é atacado.

## 5. Custos

Todo custo deve ser pagável integralmente antes de a ativação ser oferecida. Custos são diferentes de operações: o custo é pago antes do efeito e não é desfeito se o efeito posterior não produzir resultado.

| `op`             | Parâmetros               | Semântica                                                                      |
|------------------|--------------------------|--------------------------------------------------------------------------------|
| `rest_self`      | —                        | Descansa a própria fonte da habilidade. Só é pagável se estiver ativa.         |
| `trash_self`     | —                        | Envia a própria fonte à Lixeira como custo.                                    |
| `pay_don`        | `count`                  | Descansa DON!! ativos da área de custo.                                        |
| `return_don`     | `count`, `to`, `select?` | Devolve DON!! anexados ou na área de custo à zona indicada.                    |
| `trash`          | `select`                 | Envia as cartas selecionadas à Lixeira como custo.                             |
| `return_to_hand` | `select`                 | Devolve cartas selecionadas à mão como custo.                                  |
| `ko`             | `select`                 | Aplica K.O. às cartas selecionadas como custo.                                 |
| `rest`           | `select`                 | Descansa as cartas selecionadas como custo.                                    |
| `reveal`         | `select`                 | Revela as cartas selecionadas como custo, sem movê-las nem alterar seu estado. |
| `trash_life`     | `count`                  | Envia Vida própria à Lixeira como custo.                                       |
| `life_to_hand`   | `count`                  | Adiciona Vida própria à mão como custo.                                        |
| `place_on_deck`  | `select`, `position`     | Coloca cartas selecionadas no topo ou fundo do deck como custo.                |
| `one_of`         | `options`                | Paga exatamente uma das alternativas disponíveis.                              |

`one_of` oferece somente alternativas integralmente pagáveis. O jogador escolhe uma alternativa e paga seus custos. As demais não são pagas.

`reveal` como custo exige que as cartas selecionadas existam na zona indicada e satisfaçam o filtro no momento do pagamento. Não move as cartas, não as descansa e não altera nenhuma propriedade. A engine apenas valida a seleção e registra a revelação. Um custo `reveal` não é uma operação `reveal`: aquele paga para ativar a habilidade; esta revela cartas durante a resolução.

Um custo `ko` utiliza um seletor para identificar as cartas que sofrerão K.O. durante o pagamento do custo. Esse K.O. faz parte do custo e ocorre antes da execução do efeito da habilidade. A engine aplica as regras de K.O., substituições e demais consequências previstas no Comprehensive Rules. Se o custo não puder ser pago integralmente, a habilidade não é ativada. Um K.O. pago como custo não é uma operação de efeito e não é desfeito caso o efeito posterior não produza resultado.

Uma lista `cost` é paga na ordem declarada. Antes da ativação, todos os custos obrigatórios devem ser integralmente pagáveis. Se não for possível pagar algum custo antes da ativação, a habilidade não é ativada e nenhum custo é pago.

Existe uma situação específica quando a habilidade já foi ativada e o jogador se torna incapaz de pagar um custo restante durante o próprio processo de pagamento. Nesse caso, a engine deve realizar o pagamento de todos os custos ainda possíveis, não desfazer os custos já pagos e impedir a resolução do efeito que viria depois dos custos. Essa interrupção segue a regra 8-3-1-3-1 do Comprehensive Rules. Quando a habilidade possui `once_per_turn`, também se aplica a regra de consumo do limite descrita em 10-2-13-5.

Essa situação não deve ser confundida com a impossibilidade de pagar integralmente os custos antes da ativação. A primeira ocorre depois da ativação e permite pagar o que ainda for possível; a segunda impede que a habilidade seja ativada.

## 6. Expressões numéricas

Expressões numéricas podem ser:

- inteiro;
- referência de binding, como `"$target.cost"`;
- objeto de contagem;
- objeto de DON!!;
- operação aritmética.

### Formatos

| Forma                      | Significado                                      |
|----------------------------|--------------------------------------------------|
| `{"ref":"$target.cost"}`   | Lê uma propriedade da carta vinculada.           |
| `{"count":{...}}`          | Conta cartas que satisfazem um seletor.          |
| `{"don_on_field":"SELF"}`  | Quantidade de DON!! do jogador na área de custo. |
| `{"don_attached":"$self"}` | Quantidade de DON!! anexados à carta vinculada.  |
| `{"add":[a,b]}`            | Soma.                                            |
| `{"sub":[a,b]}`            | Subtração.                                       |
| `{"mul":[a,b]}`            | Multiplicação.                                   |
| `{"div":[a,b]}`            | Divisão inteira, arredondada para baixo.         |
| `{"min":[a,b]}`            | Menor valor.                                     |
| `{"max":[a,b]}`            | Maior valor.                                     |

Uma expressão deve resultar em inteiro. Divisão por zero é inválida e não pode produzir um valor implícito.

### Propriedades de carta

- `cost`: custo efetivo.
- `base_cost`: custo impresso.
- `current_base_cost`: custo base atual, após os efeitos que definem o custo base.
- `power`: poder efetivo, calculado a partir do poder base atual e dos modificadores de poder aplicáveis.
- `base_power`: poder base impresso.
- `current_base_power`: poder base atual, após os efeitos que definem o poder base.
- `counter`: Counter impresso.
- `effective_counter`: Counter após modificadores aplicáveis.

`base_power` é um dado impresso e não muda durante a partida. `current_base_power` começa com o valor de `base_power` e representa o valor considerado pelas regras depois da aplicação dos efeitos que definem o poder base. Modificadores aditivos de poder não alteram `current_base_power`; eles afetam somente `power`.

`base_cost` é o custo impresso e não muda durante a partida. `current_base_cost` começa com o valor de `base_cost` e representa o custo base considerado pelas regras depois da aplicação dos efeitos que definem o custo base. `cost` representa o custo efetivo resultante de `current_base_cost` e dos modificadores de custo aplicáveis.

Quando dois ou mais efeitos que definem o poder base de uma mesma carta estabelecem valores diferentes, aplica-se o maior valor, conforme a regra 4-9-2-1 do Comprehensive Rules. A mesma regra de precedência se aplica aos efeitos que definem o custo base, conforme a regra 4-9-2-2. Essa precedência é específica para efeitos que definem valores base e não substitui a ordem normal de aplicação dos demais modificadores.

O poder efetivo de uma carta pode ser negativo. Um poder negativo permanece negativo e, por si só, não faz a carta ser movimentada para outra zona. O custo de uma carta pode assumir um valor negativo durante um cálculo de custo; fora desses cálculos, um custo efetivo negativo é tratado como zero. Quando um cálculo posterior utiliza um custo que se tornou negativo, o valor negativo intermediário continua sendo considerado conforme a regra 1-3-6-2 do Comprehensive Rules.

Uma referência como `{"ref":"$target.current_base_power"}` lê o poder base atual; `{"ref":"$target.base_power"}` lê o valor impresso.

`counter` não deve ser confundido com `effective_counter`. Filtros de cartas que verificam se a carta possui Counter impresso devem utilizar `counter`.

### Bindings

Bindings são criados por seletores e operações que produzem referências a cartas, conjuntos de cartas, quantidades ou jogadores.

- `$self`: instância da carta que contém a habilidade atualmente em execução.
- `$target`: carta selecionada.
- `$targets`: conjunto de cartas selecionadas.
- `$count`: quantidade vinculada por `bind_count`.
- `$player`: jogador vinculado quando a operação cria uma escolha de jogador.

Um binding só existe após a operação que o declara ser resolvida. Referências a bindings inexistentes são erros semânticos.

Bindings que representam cartas podem ser utilizados como fonte de habilidades externas em `activate_ability`. Nesse caso, o binding deve identificar no máximo uma instância de carta. Um conjunto vazio é permitido quando a seleção que o produziu admite zero cartas, como `up_to: 1`; nesse caso, a ativação não é executada.

Durante a execução de uma habilidade ativada externamente, `$self` identifica a instância da carta indicada por `source`, e não a carta que contém a operação `activate_ability`. Quando a habilidade externa termina, o contexto da habilidade que a ativou é restaurado.

## 7. Condições

Condições retornam booleano.

Operadores:

- `all`: todas as condições precisam ser verdadeiras.
- `any`: ao menos uma condição precisa ser verdadeira.
- `not`: inverte uma condição.
- `cmp`: compara expressões.
- `exists`: verifica se existe ao menos uma carta correspondente.
- `is_turn_of`: verifica de quem é o turno.
- `has_keyword`: verifica uma keyword.
- `has_trait`: verifica um trait.
- `in_zone`: verifica a zona de uma carta.
- `is_attacking`: verifica se uma carta está atacando.
- `is_rested`: verifica se uma carta está descansada.
- `flag`: verifica uma flag do estado.

### Comparações

`eq`, `ne`, `lt`, `le`, `gt`, `ge`.

Exemplo:

```json
{
  "cmp": {
    "left": {"count": {"zone": "TRASH", "owner": "SELF"}},
    "operator": "ge",
    "right": 10
  }
}
```

### Existência

```json
{
  "exists": {
    "zone": "FIELD",
    "owner": "SELF",
    "filter": {"traits": "Rocks Pirates"}
  }
}
```

`exists` é falso quando não existe nenhuma carta correspondente. Não deve ser interpretado como verdadeiro para um conjunto vazio.

### 8. Seletores e filtros

Um seletor define quais cartas podem ser escolhidas, quantas podem ser escolhidas e quem toma a decisão.

Formato:

```json
{
  "zone": "FIELD",
  "owner": "OPPONENT",
  "filter": {
    "card_type": "CHARACTER"
  },
  "count": {
    "up_to": 1
  },
  "chooser": "SELF",
  "bind": "$target"
}
```

### Zonas

* `DECK`

* `HAND`

* `TRASH`

* `LIFE`

* `LEADER`

* `FIELD`

* `STAGE`

* `DON_DECK`

* `DON_COST`

* `BOARD`

`BOARD` representa as zonas de Líder, Personagens e Stage. Quando usada, a seleção deve continuar respeitando o filtro e o proprietário.

### Owner

* `SELF`

* `OPPONENT`

* `ANY`

`ANY` permite cartas de qualquer jogador. Não significa que o jogador que escolhe seja aleatório.

### Count

Formatos:

```json
{"exactly": 2}
```

```json
{"up_to": 2}
```

```json
{"at_least": 1}
```

```json
{"all": true}
```

`exactly` exige a quantidade completa. `up_to` permite selecionar qualquer quantidade entre zero e o limite. `at_least` exige o mínimo. `all` seleciona todas as cartas válidas.

Quando o texto permite escolher até N cartas, a seleção pode resultar em zero cartas.

### Chooser

* `SELF`

* `OPPONENT`

* `RANDOM`

`SELF` significa o controlador da habilidade. `OPPONENT` significa o oponente desse controlador. `RANDOM` significa que a engine escolhe aleatoriamente entre as opções válidas usando o RNG da partida.

Quando omitido, o padrão é `SELF`.

### Distinct

`distinct` define uma propriedade que deve ser diferente entre as cartas selecionadas.

Valores aceitos:

* `name`

* `id`

Exemplo:

```json
{
  "zone": "HAND",
  "owner": "SELF",
  "count": {"up_to": 2},
  "distinct": "name"
}
```

A seleção não pode conter duas cartas com o mesmo nome.

### Total

`total` restringe a soma de uma propriedade de todas as cartas selecionadas.

```json
{
  "total": {
    "field": "cost",
    "operator": "le",
    "value": 9
  }
}
```

Campos permitidos:

* `cost`

* `base_cost`

* `current_base_cost`

* `power`

* `base_power`

* `current_base_power`

A soma considera todas as cartas selecionadas, não cada carta isoladamente.

### Bindings de seleção

* `bind`: nome da referência que receberá a carta ou conjunto selecionado.

* `bind_count`: nome da referência que receberá a quantidade selecionada.

Quando `count` permite múltiplas cartas, `bind` representa um conjunto. Quando exige exatamente uma carta, pode ser usado como referência individual.

### Filtros

Filtros aceitos:

* `all`

* `any`

* `not`

* `card_type`

* `name`

* `name_contains`

* `traits`

* `colors`

* `attributes`

* `keyword`

* `is_self`

* `is_rested`

* `is_attacking`

* `is_face_up`

* `has_attached_don`

* `don_attached`

* `trait_contains`

* `played_this_turn`

* `is`

* `cost`

* `base_cost`

* `current_base_cost`

* `power`

* `base_power`

* `current_base_power`

* `counter`

* `no_base_effect`

* `has_ability`

Filtros numéricos usam:

```json
{
  "cost": {
    "cmp": "le",
    "value": 5
  }
}
```

`traits` exige correspondência de trait. `trait_contains` verifica se o texto do trait contém a expressão informada. `name` exige que o nome impresso seja igual à expressão informada. `name_contains` verifica se o nome impresso contém a expressão informada. `colors` aceita uma ou mais cores e verifica se a carta possui pelo menos uma delas.

### Counter impresso

```json
{
  "counter": {
    "cmp": "gt",
    "value": 0
  }
}
```

O filtro consulta o Counter impresso. Uma carta sem Counter impresso não satisfaz `gt 0`, mesmo que receba um modificador de Counter efetivo.

Para consultar o Counter após modificadores, utiliza-se `effective_counter`.

### Efeito base

O filtro `no_base_effect: true` identifica cartas cujo texto de efeito impresso originalmente não contém um efeito base, conforme o Comprehensive Rules, seção 2-8-5.

A condição é determinada pela definição original da carta, usando suas `abilities` e `keywords` impressas. A engine avalia esse critério a partir dos dados estruturados da carta; não deve interpretar `source_text` durante a partida.

Regras de interpretação:

* Uma carta sem `abilities` e sem `keywords` impressas satisfaz `no_base_effect: true`.
* Uma habilidade impressa `[Trigger]` é texto de carta e, portanto, impede que a carta satisfaça o filtro.
* Um valor de Counter impresso, isoladamente, não é texto de efeito e não impede que a carta satisfaça o filtro.
* Efeitos concedidos à carta durante a partida não alteram a existência ou ausência de efeito base.
* A negação dos efeitos de uma carta que possui texto de efeito impresso não faz com que ela passe a satisfazer o filtro.

`no_base_effect` é um critério declarativo de seleção. A DSL descreve a condição; cabe à engine avaliá-la sobre a definição original da carta.

### Habilidade existente

O filtro `has_ability` verifica se uma carta possui pelo menos uma habilidade declarada em `abilities` que corresponda aos critérios informados.

Pode receber:

* `kind`: tipo da habilidade.
* `timing`: timing da habilidade.
* `effective`: quando `true`, exige que a habilidade continue efetiva no estado atual, sem estar negada ou suprimida por efeitos aplicáveis.

Quando mais de um campo de identificação é informado, todos devem corresponder à mesma habilidade. Pelo menos um entre `kind` e `timing` deve ser informado.

Quando `effective` é omitido ou `false`, o filtro verifica somente a existência da habilidade declarada na carta. Quando é `true`, também verifica se a habilidade continua efetiva no estado atual. Essa verificação considera efeitos que neguem a habilidade, mas não exige que seu timing esteja aberto, que sua condição de ativação seja satisfeita ou que seus custos possam ser pagos naquele instante.

O filtro não executa nem ativa a habilidade. Ele apenas declara um critério de seleção baseado na estrutura da carta e, quando solicitado, em sua efetividade atual.

A existência de uma habilidade `[Trigger]` é representada por:

* `kind: "triggered"`
* `timing: "TRIGGER"`

`TRIGGER` não é uma keyword. É um timing de uma habilidade triggered.

Exemplo de verificação da existência declarada de um Trigger que também precisa continuar efetivo:

```json
{
  "has_ability": {
    "kind": "triggered",
    "timing": "TRIGGER",
    "effective": true
  }
}
```

### Seleção composta

Filtros, `distinct` e `total` são aplicados simultaneamente.

Exemplo: até dois Personagens com trait Rocks Pirates, nomes diferentes e custo total até 9:

```json
{
  "zone": "HAND",
  "owner": "SELF",
  "filter": {
    "all": [
      {"card_type": "CHARACTER"},
      {"traits": "Rocks Pirates"}
    ]
  },
  "count": {"up_to": 2},
  "distinct": "name",
  "total": {
    "field": "cost",
    "operator": "le",
    "value": 9
  },
  "chooser": "SELF",
  "bind": "$targets"
}
```

### Seleção agrupada

A seleção agrupada permite selecionar cartas pertencentes a grupos independentes, cada um com seus próprios critérios e limites de quantidade.

É utilizada quando um texto determina seleções separadas com filtros diferentes, mas movimenta todas as cartas selecionadas como um único conjunto.

Cada grupo é um seletor completo e independente.

A operação que recebe `select_groups` deve:

* Resolver cada grupo conforme seu próprio filtro e limite.

* Impedir que uma mesma instância seja selecionada mais de uma vez entre os grupos.

* Preservar a associação de cada carta ao grupo que a selecionou durante a decisão.

* Reunir todas as cartas selecionadas em um conjunto final.

* Aplicar a movimentação ao conjunto final.

* Aplicar a ordenação conjunta quando `order` permitir.

Uma carta que satisfaz mais de um grupo não pode ser selecionada duas vezes. A seleção deve considerar as escolhas já realizadas nos grupos anteriores.

A ordem dos grupos em `select_groups` determina a ordem em que suas decisões são apresentadas, não a ordem final de movimentação das cartas.

Exemplo conceitual:

```json
{
  "select_groups": [
    {
      "zone": "FIELD",
      "owner": "OPPONENT",
      "filter": {
        "all": [
          {"card_type": "CHARACTER"},
          {"cost": {"cmp": "le", "value": 6}}
        ]
      },
      "count": {"up_to": 1},
      "chooser": "SELF"
    },
    {
      "zone": "FIELD",
      "owner": "OPPONENT",
      "filter": {
        "all": [
          {"card_type": "CHARACTER"},
          {"cost": {"cmp": "le", "value": 5}}
        ]
      },
      "count": {"up_to": 1},
      "chooser": "SELF"
    }
  ]
}
```

### 9. Operações

Operações são os efeitos executados depois do pagamento dos custos.

### 9.1 Fluxo

* `sequence`

* `if`

* `may`

* `choose`

* `for_each`

* `repeat`

* `optional_cost`

* `activate_ability`

* `delayed`

### sequence

Executa as operações na ordem declarada.

```json
{
  "op": "sequence",
  "steps": [
    {"op": "draw", "player": "SELF", "count": 1},
    {"op": "rest", "select": {"zone": "FIELD", "owner": "OPPONENT", "count": {"up_to": 1}}}
  ]
}
```

### if

Executa `then` quando `cond` é verdadeira. `else` é opcional.

A estrutura `if` também representa a dependência entre cláusulas condicionais do texto da carta. Quando uma cláusula iniciada por "If" não é satisfeita, as cláusulas posteriores que dependem dela não são resolvidas. Por isso, todas as operações textualmente dependentes dessa condição devem ser declaradas dentro do campo `then`, normalmente utilizando uma operação `sequence` para preservar a ordem do texto.

A impossibilidade de executar uma operação dentro de `then` não significa, por si só, que as operações seguintes dessa sequência também devam ser ignoradas. Quando uma cláusula anterior do texto é introduzida por "Then", as cláusulas posteriores ainda podem ser resolvidas mesmo que essa cláusula anterior não possa ser executada, desde que a condição `if` que iniciou a dependência tenha sido satisfeita. Essa distinção segue a regra 4-10 do Comprehensive Rules.

```json
{
  "op": "if",
  "cond": {
    "exists": {
      "zone": "FIELD",
      "owner": "SELF",
      "filter": {"traits": "Rocks Pirates"}
    }
  },
  "then": {"op": "draw", "player": "SELF", "count": 1}
}
```

### may

Permite ao controlador aceitar ou recusar a operação.

```json
{
  "op": "may",
  "effect": {
    "op": "draw",
    "player": "SELF",
    "count": 1
  }
}
```

### choose

O jogador indicado escolhe uma opção.

```json
{
  "op": "choose",
  "chooser": "OPPONENT",
  "options": [
    {
      "label": "DRAW",
      "effect": {"op": "draw", "player": "SELF", "count": 2}
    },
    {
      "label": "TRASH",
      "effect": {
        "op": "trash",
        "select": {
          "zone": "HAND",
          "owner": "SELF",
          "count": {"exactly": 2},
          "chooser": "SELF"
        }
      }
    }
  ]
}
```

O controlador da habilidade continua sendo o jogador que executa as operações internas. `chooser` determina somente quem seleciona a opção.

### for_each

Executa uma operação para cada carta de um conjunto vinculado.

```json
{
  "op": "for_each",
  "ref": "$targets",
  "effect": {
    "op": "rest",
    "select": {
      "zone": "FIELD",
      "owner": "SELF",
      "filter": {"is_self": true},
      "count": {"exactly": 1}
    }
  }
}
```

A carta iterada fica disponível por `$target` durante cada iteração.

### repeat

Repete uma operação uma quantidade definida por expressão.

```json
{
  "op": "repeat",
  "count": 2,
  "effect": {
    "op": "draw",
    "player": "SELF",
    "count": 1
  }
}
```

### optional_cost

Oferece um custo opcional e executa o efeito somente se o jogador pagar.

```json
{
  "op": "optional_cost",
  "cost": [
    {
      "op": "trash",
      "select": {
        "zone": "HAND",
        "owner": "SELF",
        "count": {"exactly": 2}
      }
    }
  ],
  "effect": {
    "op": "play_card",
    "select": {
      "zone": "TRASH",
      "owner": "SELF",
      "count": {"up_to": 1},
      "filter": {"name": "Sleeptids"}
    },
    "pay_cost": false
  }
}
```

### activate_ability

Ativa uma habilidade identificada por referência. Existem duas formas mutuamente exclusivas de utilização.

**Habilidade da própria carta:** utiliza `ref` para identificar uma habilidade existente na mesma carta que contém a operação.

```json
{
  "op": "activate_ability",
  "ref": "a1"
}
```

**Habilidade de outra carta:** utiliza `source` para referenciar um binding que identifica a instância da carta cuja habilidade será ativada. O campo `ability` identifica a habilidade por seus atributos.

```json
{
  "op": "activate_ability",
  "source": "$revealed",
  "ability": {
    "kind": "triggered",
    "timing": "TRIGGER"
  }
}
```

O campo `source` deve conter o nome de um binding previamente declarado, e não um identificador de carta ou uma seleção direta. O binding deve representar no máximo uma instância de carta. Caso não contenha nenhuma instância, como resultado de uma seleção `up_to: 1` que selecionou zero cartas, nenhuma habilidade é ativada.

O objeto `ability` identifica a habilidade da carta referenciada pelos seguintes campos:

- `kind`: tipo da habilidade. São aceitos `triggered` e `activated`.
- `timing`: timing declarado na habilidade.
- `id`: identificador local da habilidade, opcional. Pode ser utilizado para desambiguar habilidades que possuam o mesmo `kind` e `timing`.

A combinação dos campos informados deve identificar uma única habilidade na carta referenciada. Se houver mais de uma correspondência, o campo `id` deve ser utilizado para desambiguar. Se nenhuma habilidade corresponder, nenhuma habilidade é ativada.

A forma com `ref` continua restrita a habilidades da própria carta. A forma com `source` e `ability` permite referenciar habilidades de outras instâncias, inclusive cartas selecionadas na mão, na Vida, na Lixeira ou em outras zonas permitidas pelas regras.

A ativação externa não significa jogar a carta referenciada. Não paga o custo normal de jogo da carta, não a trata como uma carta recém-jogada e não dispara seu timing `ON_PLAY`. A engine executa exclusivamente a habilidade identificada, respeitando suas condições, custos próprios, limites e demais regras aplicáveis.

Quando a habilidade referenciada possui `timing: "TRIGGER"`, a operação `activate_ability` autoriza sua execução sem exigir que esteja ocorrendo a janela normal de dano na Vida. O timing continua identificando a natureza da habilidade, enquanto a instrução externa determina sua ativação.

Durante a execução externa, a carta referenciada passa a ser a fonte da habilidade para fins de `$self`. A operação não movimenta automaticamente a carta referenciada. Qualquer movimentação decorrente da execução ou das regras aplicáveis fica a cargo da engine.

### delayed

Agenda uma operação para uma duração ou evento futuro.

```json
{
  "op": "delayed",
  "until": "END_OF_TURN",
  "effect": {
    "op": "modify_power",
    "select": {"zone": "FIELD", "owner": "SELF", "count": {"up_to": 1}},
    "amount": 1000,
    "duration": "THIS_TURN"
  }
}
```

### 9.2 Movimento e informação

Operações:

* `move`

* `trash`

* `return_to_hand`

* `place_on_deck`

* `add_to_life`

* `draw`

* `draw_up_to`

* `mill`

* `play_card`

* `look`

* `reveal`

* `search`

* `shuffle`

* `reorder`

### move

Move cartas selecionadas para uma zona.

```json
{
  "op": "move",
  "select": {"zone": "FIELD", "owner": "SELF", "count": {"exactly": 1}},
  "to": "TRASH"
}
```

### trash

Envia cartas selecionadas à Lixeira.

```json
{
  "op": "trash",
  "select": {"zone": "HAND", "owner": "SELF", "count": {"exactly": 1}}
}
```

### return_to_hand

Devolve cartas selecionadas à mão de seus proprietários.

```json
{
  "op": "return_to_hand",
  "select": {"zone": "FIELD", "owner": "OPPONENT", "count": {"up_to": 1}}
}
```

### place_on_deck

Coloca cartas no topo ou fundo do deck.

A operação aceita duas formas de seleção:

* `select`: seleção simples, utilizando um único seletor.

* `select_groups`: seleção composta, utilizando múltiplos seletores independentes.

Exatamente uma dessas propriedades deve ser informada.

`position` aceita `TOP` ou `BOTTOM`.

`order` aceita:

* `RULES`: a ordem é determinada pelas regras aplicáveis. É o padrão quando omitido.

* `CHOOSER`: o jogador indicado pelos seletores escolhe a ordem final do conjunto movimentado.

Quando `order` é `CHOOSER`, a operação cria uma decisão `ORDER_CARDS` para determinar a sequência final das cartas.

Na seleção agrupada, a decisão de ordenação considera todas as cartas selecionadas em todos os grupos, não apenas as cartas de um grupo individual.

A seleção agrupada não altera a propriedade das cartas nem seus proprietários. Todas as cartas são movimentadas para o deck de seus respectivos proprietários, conforme as regras aplicáveis.

Exemplo de seleção simples:

```json
{
  "op": "place_on_deck",
  "select": {
    "zone": "FIELD",
    "owner": "OPPONENT",
    "count": {"up_to": 1},
    "chooser": "SELF"
  },
  "position": "BOTTOM"
}
```

Exemplo de seleção agrupada com ordenação conjunta:

```json
{
  "op": "place_on_deck",
  "select_groups": [
    {
      "zone": "FIELD",
      "owner": "OPPONENT",
      "filter": {
        "all": [
          {"card_type": "CHARACTER"},
          {"cost": {"cmp": "le", "value": 6}}
        ]
      },
      "count": {"up_to": 1},
      "chooser": "SELF"
    },
    {
      "zone": "FIELD",
      "owner": "OPPONENT",
      "filter": {
        "all": [
          {"card_type": "CHARACTER"},
          {"cost": {"cmp": "le", "value": 5}}
        ]
      },
      "count": {"up_to": 1},
      "chooser": "SELF"
    }
  ],
  "position": "BOTTOM",
  "order": "CHOOSER"
}
```

### add_to_life

Adiciona cartas à Vida.

```json
{
  "op": "add_to_life",
  "select": {"zone": "DECK", "owner": "SELF", "count": {"exactly": 1}},
  "position": "TOP"
}
```

### draw

Compra cartas.

### draw_up_to

Compra até uma quantidade máxima de cartas, declarada por `count`.

A operação permite que o jogador indicado em `player` decida encerrar a ação antes de cada compra individual. Se o jogador optar por continuar, compra exatamente uma carta e recebe novamente a oportunidade de encerrar a ação ou continuar. O procedimento se repete até que o jogador encerre a ação ou a quantidade máxima definida por `count` seja alcançada.

A decisão de encerrar ou continuar utiliza uma decisão pendente `YES_NO` para cada etapa. A decisão não escolhe previamente a quantidade total de cartas que será comprada.

Se `count` resultar em zero ou em valor negativo, nenhuma compra é realizada. Se o jogador continuar quando seu deck estiver sem cartas, a engine aplica imediatamente as regras normais de processamento de derrota por deck vazio. Essa operação representa especificamente o procedimento "draw up to X cards" da regra 4-5-4 do Comprehensive Rules e não deve ser substituída por `draw` com uma quantidade fixa.

```json
{
  "op": "draw",
  "player": "SELF",
  "count": 1
}
```

### mill

Envia as cartas do topo do deck à Lixeira.

```json
{
  "op": "mill",
  "player": "SELF",
  "count": 2
}
```

### play_card

Joga uma carta de uma zona permitida.

```json
{
  "op": "play_card",
  "select": {
    "zone": "TRASH",
    "owner": "SELF",
    "count": {"up_to": 1},
    "filter": {"card_type": "CHARACTER"}
  },
  "pay_cost": false
}
```

`pay_cost: false` significa que o custo normal da carta não é pago. A carta continua sujeita às regras de entrada, restrições de jogo e procedimentos aplicáveis.

`rested: true` determina que a carta entre descansada quando o efeito assim especificar.

### look

Olha cartas sem revelá-las ao oponente.

```json
{
  "op": "look",
  "player": "SELF",
  "zone": "DECK",
  "count": 3,
  "bind": "$looked"
}
```

O conjunto olhado fica disponível para operações posteriores. A informação permanece privada para o jogador indicado.

### reveal

Revela cartas aos jogadores.

```json
{
  "op": "reveal",
  "select": {
    "zone": "DECK",
    "owner": "SELF",
    "count": {"exactly": 3}
  },
  "bind": "$revealed"
}
```

Revelar não movimenta as cartas.

### search

Procura cartas em uma zona, normalmente o deck.

Campos:

| Campo      | Tipo       | Obrigatório | Significado                                                |
|------------|------------|-------------|------------------------------------------------------------|
| op         | string     | Sim         | search.                                                    |
| player     | player     | Sim         | Proprietário da zona examinada.                            |
| zone       | zone       | Sim         | Zona na qual a busca ocorre.                               |
| count      | expr       | Sim         | Quantidade de cartas examinadas.                           |
| filter     | filter     | Não         | Critérios para selecionar cartas que podem ser escolhidas. |
| take       | count_spec | Sim         | Quantidade de cartas que podem ser selecionadas.           |
| to         | zone       | Sim         | Destino das cartas selecionadas.                           |
| rest_to    | enum       | Sim         | Destino das cartas não selecionadas.                       |
| chooser    | player     | Não         | Jogador que escolhe as cartas encontradas.                 |
| reveal     | enum       | Não         | Define quais cartas examinadas são reveladas.              |
| rest_order | enum       | Não         | Define quem determina a ordem das cartas não selecionadas. |

`rest_to` aceita:

* `DECK_BOTTOM`

* `DECK_TOP`

* `TRASH`

`chooser` aceita:

* `SELF`

* `OPPONENT`

`reveal` aceita:

* `NONE`: nenhuma carta examinada é revelada por esta operação.

* `TAKEN`: somente as cartas selecionadas são reveladas.

* `ALL`: todas as cartas examinadas são reveladas.

`rest_order` aceita:

* `RULES`: a ordem é determinada pelas regras aplicáveis.

* `CHOOSER`: o jogador que realiza a escolha determina a ordem das cartas não selecionadas.

Padrões quando omitidos:

* `chooser`: `SELF`.

* `reveal`: `NONE`.

* `rest_order`: `RULES`.

A operação examina até a quantidade indicada por `count`, respeitando a quantidade efetivamente disponível na zona.

O filtro determina quais cartas podem ser escolhidas. Cartas que não correspondem ao filtro não podem ser selecionadas, mas continuam fazendo parte do conjunto examinado.

`take` determina quantas cartas correspondentes podem ser escolhidas. A seleção deve respeitar a quantidade disponível e os limites definidos pelo texto.

As cartas selecionadas são movimentadas para `to`. As demais cartas examinadas são movimentadas para `rest_to`.

Quando `rest_to` é `DECK_BOTTOM` ou `DECK_TOP`, a ordem das cartas não selecionadas é determinada por `rest_order`.

Quando `rest_order` é `CHOOSER`, a engine cria uma decisão `ORDER_CARDS` para o jogador definido em `chooser`.

A ordem das cartas não selecionadas é independente da ordem das cartas selecionadas.

A operação não deve revelar automaticamente todas as cartas examinadas. O campo `reveal` determina explicitamente a informação compartilhada.

Exemplo de busca com seleção e ordenação das cartas restantes:

```json
{
  "op": "search",
  "player": "SELF",
  "zone": "DECK",
  "count": 4,
  "filter": {
    "traits": "Cross Guild"
  },
  "take": {
    "up_to": 1
  },
  "to": "HAND",
  "rest_to": "DECK_BOTTOM",
  "chooser": "SELF",
  "reveal": "TAKEN",
  "rest_order": "CHOOSER"
}
```

Exemplo de busca que revela todas as cartas examinadas:

```json
{
  "op": "search",
  "player": "SELF",
  "zone": "DECK",
  "count": 5,
  "filter": {
    "traits": "Rocks Pirates"
  },
  "take": {
    "up_to": 1
  },
  "to": "HAND",
  "rest_to": "DECK_BOTTOM",
  "reveal": "ALL",
  "rest_order": "RULES"
}
```

### shuffle

Embaralha uma zona.

```json
{
  "op": "shuffle",
  "player": "SELF",
  "zone": "DECK"
}
```

### reorder

Reorganiza um conjunto de cartas previamente olhado ou revelado.

```json
{
  "op": "reorder",
  "ref": "$looked",
  "destination": "DECK_TOP",
  "chooser": "SELF"
}
```

`destination` aceita `DECK_TOP` ou `DECK_BOTTOM`.

Quando o texto manda colocar todas as cartas olhadas no topo ou no fundo, a operação move o conjunto inteiro. Se a ordem puder ser escolhida, cria uma decisão `ORDER_CARDS`. Não é permitido descartar silenciosamente cartas do conjunto.

### 9.3 DON!!, estado e resultado da partida

Operações:

* `rest`

* `activate`

* `set_flag`

* `give_don`

* `add_don`

* `return_don`

* `modify_power`

* `set_power_to_zero`

* `modify_cost`

* `set_base_power`

* `set_base_cost`

* `grant_keyword`

* `forbid`

* `grant_permission`

* `negate_effects`

* `negate_timing`

* `ko`

* `deal_damage`

* `change_attack_target`

* `end_battle`

* `game_result`

### rest e activate

Descansam ou ativam cartas selecionadas.

### set_flag

Define uma flag de estado associada a uma carta ou jogador.

### give_don

Anexa DON!! ao destinatário selecionado. `select` define o destinatário (Líder ou Personagem). `count` define a quantidade de DON!!. `from` declara de onde os DON!! são retirados: `zone` (`DON_COST` ou `DON_DECK`) e `state` (`ACTIVE`, `RESTED` ou `ANY`). Quando `from` é omitido, o padrão é `{"zone": "DON_COST", "state": "ANY"}`.

Exemplo: dar até 1 DON!! descansado da área de custo ao Líder ou a 1 Personagem:

```json
{
  "op": "give_don",
  "select": {
    "zone": ["LEADER", "FIELD"],
    "owner": "SELF",
    "filter": {"any": [{"card_type": "LEADER"}, {"card_type": "CHARACTER"}]},
    "count": {"up_to": 1}
  },
  "count": 1,
  "from": {"zone": "DON_COST", "state": "RESTED"}
}
```

### add_don

Move DON!! da DON!! Deck para a área de custo. O campo opcional `state` define o estado dos DON!! após a movimentação e aceita `ACTIVE` ou `RESTED`. Quando omitido, o padrão é `ACTIVE`.

### return_don

Devolve DON!! à DON!! Deck ou à zona definida.

### modify_power

Altera o poder efetivo de cartas selecionadas durante a duração indicada.

```json
{
  "op": "modify_power",
  "select": {"zone": "FIELD", "owner": "SELF", "count": {"up_to": 1}},
  "amount": 2000,
  "duration": "THIS_TURN"
}
```

### set_power_to_zero

Reduz o poder efetivo das cartas selecionadas pelo mesmo valor que o poder efetivo de cada alvo possuía no momento em que a operação foi ativada. A redução permanece durante a duração indicada.

Se o poder do alvo já for negativo no momento da ativação, a operação não produz alteração naquele alvo. Se o poder for zero, a redução aplicada também é zero.

O valor utilizado para a redução é determinado no momento da ativação e não é recalculado continuamente como um limite fixo de zero. Modificadores posteriores de poder continuam sendo aplicados normalmente durante a duração do efeito. A operação não altera `base_power` nem `current_base_power`.

### modify_cost

Altera o custo efetivo de cartas selecionadas.

### set_base_power

Define o poder base atual das cartas selecionadas durante a duração indicada. Não altera o valor impresso de `base_power` nem adiciona poder diretamente. O poder efetivo (`power`) é recalculado a partir de `current_base_power` e dos modificadores de poder aplicáveis.

### set_base_cost

Define o custo base atual das cartas selecionadas durante a duração indicada. Não altera o custo impresso `base_cost`. O custo efetivo (`cost`) é recalculado a partir de `current_base_cost` e dos modificadores de custo aplicáveis.

Quando vários efeitos `set_base_cost` estabelecem valores diferentes para a mesma carta, aplica-se o maior valor, conforme a regra 4-9-2-2 do Comprehensive Rules.

### grant_keyword

Concede uma keyword durante a duração indicada.

### forbid

Impede uma ação definida por `action`, `player` e `target`.

O campo opcional `by` restringe a origem da ação ou do evento que está sendo impedido.

Valores aceitos:

* `OPPONENT_EFFECT`: a restrição aplica-se somente quando a origem é um efeito do oponente.

* `BATTLE`: a restrição aplica-se somente quando a origem é uma batalha.

Quando `by` é omitido, a restrição não limita a origem da ação.

`target` pode ser:

* um `selector`, quando a restrição se aplica a instâncias de cartas identificadas por zona, proprietário e critérios;

* um `filter`, quando a restrição se aplica a qualquer carta que corresponda aos critérios no momento em que a ação é tentada.

Quando `target` é um `filter`, a engine deve avaliar o filtro sobre a carta envolvida na ação no momento da validação. A restrição não fica limitada às cartas que existiam quando o efeito foi aplicado.

Isso permite representar restrições globais sobre ações futuras, inclusive cartas que entrarem em uma zona depois da criação da restrição.

Exemplo: impedir que o controlador jogue Personagens durante o restante do turno.

```json
{
  "op": "forbid",
  "action": "PLAY",
  "player": "SELF",
  "target": {
    "card_type": "CHARACTER"
  },
  "duration": "THIS_TURN"
}
```

Exemplo: impedir que os Personagens próprios sejam K.O.'d em batalha durante uma duração específica.

```json
{
  "op": "forbid",
  "action": "BE_KOED",
  "player": "OPPONENT",
  "target": {
    "zone": "FIELD",
    "owner": "SELF",
    "filter": {
      "all": [
        {"card_type": "CHARACTER"},
        {"traits": "Big Mom Pirates"},
        {
          "base_power": {
            "cmp": "eq",
            "value": 4000
          }
        }
      ]
    },
    "count": {
      "all": true
    }
  },
  "by": "BATTLE",
  "duration": "UNTIL_OPPONENT_NEXT_END_PHASE"
}
```

A restrição é avaliada quando uma tentativa de ação ocorre. Ela também se aplica a cartas que entrarem na zona depois da aplicação do efeito.


### grant_permission

Concede uma permissão por efeito, com duração declarada, para que uma carta ou conjunto de cartas possa realizar uma ação definida por `permission_action`.

Campos obrigatórios:

* `action`: ação que recebe a permissão, conforme `$defs/permission_action`.

* `actor`: carta ou conjunto de cartas que recebe a permissão, conforme `$defs/permission_actor`.

* `duration`: duração da permissão, conforme `$defs/duration`.

* `target_scope`: obrigatório somente para `action: "ATTACK_TARGET"`; define os alvos adicionais permitidos, conforme `$defs/target_scope`.

`actor` e `target_scope` representam conceitos diferentes. `actor` identifica quem pode realizar a ação. `target_scope` identifica quais cartas podem ser alvos adicionais dessa ação. `target_scope` não identifica o atacante.

`actor` aceita três formas:

* Uma referência textual, como `$self`, `$target`, `$targets` ou outro binding previamente declarado. A referência identifica uma instância ou conjunto de instâncias já produzido por outra operação.

* Um `selector`, resolvido uma única vez durante a resolução de `grant_permission`. A seleção utiliza as regras normais de quantidade e `chooser` e pode criar uma decisão pendente. As instâncias selecionadas recebem a permissão; a seleção não é repetida a cada tentativa de ação. Se a seleção resultar em um conjunto vazio, nenhum ator recebe a permissão.

* Um `actor_scope`, que identifica dinamicamente as cartas correspondentes a `zone`, `owner` e `filter`. O escopo é reavaliado no momento em que a ação é tentada; não seleciona cartas, não cria decisão e não gera binding.

`actor_scope` e `target_scope` utilizam o mesmo formato de escopo de cartas. Ambos exigem `zone` e `owner`, e aceitam `filter` opcional. `zone` pode ser uma zona ou uma lista de zonas. Os filtros são avaliados sobre o estado atual, de modo que cartas que entrem posteriormente na zona ou deixem de satisfazer os critérios sejam incluídas ou excluídas dinamicamente.

Em ambos os escopos, `owner: "SELF"`, `owner: "OPPONENT"` e `owner: "ANY"` são interpretados em relação ao controlador da habilidade que criou a permissão. Em `grant_permission`, esse controlador é registrado quando a operação é resolvida. Em `permission` estática, é o controlador atual da fonte enquanto a habilidade permanecer ativa.

Para `action: "ATTACK_TARGET"`, `actor` identifica o atacante e `target_scope` define alvos adicionais que ele pode escolher. A permissão amplia o conjunto de alvos permitido pelas regras básicas; não substitui nem remove os alvos normalmente legais.

Para `action: "ATTACK"` e `action: "BLOCK"`, `target_scope` não é utilizado e não deve ser informado. Essas permissões tratam da elegibilidade do ator para declarar o ataque ou ser declarado como Blocker, respectivamente, conforme as regras específicas documentadas em `permission_action`.

A permissão modifica somente a dimensão de elegibilidade correspondente à ação declarada. Ela não ignora outras condições necessárias para realizar a ação e não anula `forbid`, `restriction` ou outras restrições aplicáveis. Por exemplo, uma permissão `ATTACK_TARGET` não permite que uma carta descansada ataque; apenas acrescenta alvos elegíveis quando a carta puder atacar.

Permissões simultâneas são combinadas sem duplicar atores ou alvos. Uma carta que corresponda a mais de um escopo aparece uma única vez no conjunto de opções legais.

Exemplo: permitir que a própria carta ataque Personagens ativos do oponente durante o turno atual:

```json
{
  "op": "grant_permission",
  "action": "ATTACK_TARGET",
  "actor": "$self",
  "target_scope": {
    "zone": "FIELD",
    "owner": "OPPONENT",
    "filter": {
      "all": [
        {"card_type": "CHARACTER"},
        {"is_rested": false}
      ]
    }
  },
  "duration": "THIS_TURN"
}
```

Exemplo: permitir que a própria carta declare ataques durante o turno atual, sem declarar um escopo de alvos:

```json
{
  "op": "grant_permission",
  "action": "ATTACK",
  "actor": "$self",
  "duration": "THIS_TURN"
}
```

### negate_effects

Anula efeitos de cartas selecionadas conforme o escopo e duração definidos.

### negate_timing

Impede que habilidades de determinado timing sejam ativadas para o jogador indicado.

```json
{
  "op": "negate_timing",
  "player": "OPPONENT",
  "timing": "ON_PLAY",
  "duration": "UNTIL_OPPONENT_NEXT_END_PHASE"
}
```

A negação de timing não remove keywords nem desativa habilidades estáticas. Ela impede somente a ativação do timing indicado.

### ko

Aplica K.O. às cartas selecionadas, respeitando substituições e restrições.

### deal_damage

Aplica dano ao jogador ou à Vida conforme o alvo definido.

### change_attack_target

Altera o alvo de um ataque quando as regras permitirem.

### end_battle

Encerra a batalha conforme as regras do jogo.

### game_result

Determina diretamente o resultado da partida para o jogador indicado.

Campos obrigatórios:

* `player`: `SELF` ou `OPPONENT`, relativos ao controlador da habilidade que executa a operação.
* `result`: `WIN` ou `LOSE`.

Quando `result` é `WIN`, o jogador indicado é declarado vencedor. Quando `result` é `LOSE`, o jogador indicado é declarado perdedor e o outro jogador é declarado vencedor.

A operação é terminal. Quando resolvida, determina imediatamente o resultado e encerra a partida durante o processamento daquele efeito. Nenhuma operação posterior da sequência ou de qualquer operação aninhada continua sendo executada. Habilidades pendentes e decisões pendentes deixam de poder ser resolvidas ou respondidas, e novas ações não podem ser realizadas.

`game_result` não substitui `end_battle`, que encerra somente a batalha. Também não representa as condições normais de vitória e derrota determinadas pelas regras do jogo, empate por loop infinito ou concessão voluntária. Esses resultados são reconhecidos e processados pela engine conforme o Comprehensive Rules.

### 9.4 Ações

Valores de ação:

* `ATTACK`

* `ATTACK_TARGET`

* `BLOCK`

* `PLAY`

* `BECOME_ACTIVE`

* `BECOME_RESTED`

* `ACTIVATE`

* `BE_REMOVED`

* `BE_KOED`

`ATTACK` representa a declaração de um ataque. `ATTACK_TARGET` representa a seleção de uma carta como alvo de ataque. São ações diferentes.

#### Ações aceitas por permissões

As permissões utilizam `permission_action`, uma enumeração própria e distinta de `$defs/action`. `$defs/action` continua descrevendo todas as ações reconhecidas por restrições e outros recursos; nem todo valor dessa enumeração representa uma ação que possa receber uma permissão.

Valores de `permission_action` na versão 1.10:

* `ATTACK`: permite que o ator declare um ataque mesmo quando a regra básica de elegibilidade impediria o ataque por a carta ter sido jogada ou entrado no campo no turno atual. Não permite atacar com uma carta descansada, fora da janela de batalha ou quando outra regra ou restrição independente proibir o ataque.

* `ATTACK_TARGET`: acrescenta os alvos correspondentes a `target_scope` ao conjunto de alvos legais do ator. Não concede, por si só, autorização para declarar um ataque. Exige `target_scope`.

* `BLOCK`: permite que o ator seja declarado como Blocker mesmo sem possuir a keyword `BLOCKER` ou outra concessão equivalente. Não permite bloquear com uma carta descansada nem ignora outras condições ou restrições aplicáveis.

Essas permissões não concedem nem removem keywords: `ATTACK` não concede `RUSH`; `BLOCK` não concede `BLOCKER`; `ATTACK_TARGET` não cria uma keyword. A verificação de `has_keyword` continua refletindo somente as keywords efetivamente impressas ou concedidas.

`ATTACK` e `ATTACK_TARGET` são permissões independentes. `ATTACK` permite iniciar o ataque, mas não amplia seus alvos. `ATTACK_TARGET` amplia os alvos, mas não autoriza um ator que não possa atacar. Quando ambas as exceções forem necessárias, as duas permissões devem estar válidas.

`ATTACK` e `BLOCK` não utilizam `target_scope`. A lista é deliberadamente limitada às ações cujas semânticas de permissão estão definidas nesta versão. Novos valores somente devem ser adicionados quando sua relação com as regras básicas, seus atores e seus alvos estiverem especificados.

### 9.5 Operações e decisões

Quando uma operação exige escolha do jogador, a engine cria uma decisão pendente. A resolução não continua até a decisão ser respondida.

Se uma operação permitir escolher até N cartas, a decisão pode selecionar menos que N, inclusive zero.

Se uma operação exigir exatamente N cartas, a engine só oferece a escolha quando existem N alvos válidos.

### 10. Modificadores estáticos

Uma habilidade `static` contém uma lista de modificadores.

Cada modificador possui `type` e os campos de ator, alvo ou escopo exigidos pelo seu tipo, além dos parâmetros específicos.

Tipos:

* `power`

* `cost`

* `set_base_power`

* `keyword`

* `set_base_cost`

* `restriction`

* `permission`

* `negate`

* `counter`

* `negate_timing`

### power

Adiciona ou reduz poder efetivo.

### cost

Adiciona ou reduz custo efetivo.

### set_base_power

Define o poder base atual. Não altera o valor impresso de `base_power`.

Durante cada avaliação de efeitos contínuos, a engine reconstrói os valores atuais a partir das propriedades impressas e aplica os modificadores ativos na ordem determinada pelo Comprehensive Rules. O seletor de cada modificador é avaliado imediatamente antes de sua aplicação, usando o estado resultante dos modificadores anteriores nessa ordem. O modificador não pode usar o valor que ele próprio acabou de produzir para alterar retroativamente sua própria elegibilidade, nem ser alternado repetidamente durante a mesma avaliação.

Existe uma regra específica para efeitos que definem valores base. Quando vários efeitos `set_base_power` afetam a mesma carta e estabelecem valores diferentes, aplica-se o maior valor, independentemente da ordem em que esses efeitos foram declarados ou ativados. O mesmo princípio se aplica aos efeitos `set_base_cost`, utilizando o maior valor definido. Essas regras seguem, respectivamente, as regras 4-9-2-1 e 4-9-2-2 do Comprehensive Rules. Elas não alteram a ordem de aplicação dos demais modificadores.

Quando uma mudança relevante de estado ocorrer, a engine realiza uma nova avaliação completa, partindo novamente dos valores impressos. O resultado calculado na avaliação anterior não é acumulado. A interação e a ordem entre os demais modificadores simultâneos seguem as Comprehensive Rules.

### set_base_cost

Define o custo base atual do alvo. Não altera o valor impresso de `base_cost`. O custo efetivo (`cost`) é calculado a partir de `current_base_cost` e dos modificadores de custo aplicáveis.

Quando vários modificadores `set_base_cost` afetam a mesma carta e definem valores diferentes, o maior valor é aplicado, conforme a regra 4-9-2-2 do Comprehensive Rules.

### keyword

Concede uma keyword.

### restriction

Impede uma ação sobre determinado alvo.

Formato:

```json
{
  "type": "restriction",
  "target": "$self",
  "action": "BE_REMOVED",
  "player": "OPPONENT",
  "by": "OPPONENT_EFFECT"
}
```

`player` indica quem não pode realizar a ação.

`by` restringe a origem da ação ou do evento:

* `OPPONENT_EFFECT`: somente ações originadas por efeitos do oponente.

* `BATTLE`: somente ações ou eventos originados por batalha.

Quando omitido, não existe restrição de origem.

Para impedir que cartas sejam escolhidas como alvo de ataque:

```json
{
  "type": "restriction",
  "target": {
    "zone": "FIELD",
    "owner": "SELF",
    "count": "all"
  },
  "action": "ATTACK_TARGET",
  "player": "OPPONENT"
}
```

A engine verifica a restrição no momento de selecionar o alvo e ao validar a ação de ataque. Ela não impede a carta de atacar.

O campo `target` também pode receber um `filter` em vez de um seletor.

Quando recebe um filtro, a restrição é avaliada dinamicamente sobre a carta envolvida na ação. Isso permite que a habilidade restrinja ações envolvendo cartas que entrem em campo depois da ativação ou aplicação do efeito contínuo.

Exemplo:

```json
{
  "type": "restriction",
  "target": {
    "card_type": "CHARACTER",
    "cost": {
      "cmp": "le",
      "value": 3
    }
  },
  "action": "ATTACK",
  "player": "OPPONENT"
}
```

### permission

Concede continuamente uma permissão enquanto a habilidade estática estiver ativa e sua condição, quando existir, for satisfeita.

Campos:

* `action`: ação permitida, conforme `$defs/permission_action`.

* `actor`: `$self` ou um `actor_scope`, conforme `$defs/static_permission_actor`.

* `target_scope`: obrigatório somente para `action: "ATTACK_TARGET"`.

O modificador estático não aceita `selector`, pois uma habilidade estática não cria decisões de seleção. Quando for necessário conceder a permissão a um conjunto variável de cartas, utilize `actor_scope`. O escopo é reavaliado dinamicamente no momento em que a ação é tentada.

Não possui `duration`. A validade acompanha a habilidade estática, incluindo `active_zones` e `condition`. `target_scope` também é avaliado dinamicamente no momento da tentativa da ação.

As permissões não concedem nem removem keywords. Por exemplo, `permission` com `action: "ATTACK"` não concede `RUSH`, e `permission` com `action: "BLOCK"` não concede `BLOCKER`. Elas alteram somente a elegibilidade da ação descrita.

Exemplo: enquanto a habilidade estiver ativa, todos os Personagens próprios podem atacar Personagens ativos do oponente:

```json
{
  "kind": "static",
  "modifiers": [
    {
      "type": "permission",
      "action": "ATTACK_TARGET",
      "actor": {
        "zone": "FIELD",
        "owner": "SELF",
        "filter": {"card_type": "CHARACTER"}
      },
      "target_scope": {
        "zone": "FIELD",
        "owner": "OPPONENT",
        "filter": {
          "all": [
            {"card_type": "CHARACTER"},
            {"is_rested": false}
          ]
        }
      }
    }
  ]
}
```

### negate

Anula efeitos aplicáveis ao alvo conforme as regras.

### counter

Modifica o Counter efetivo do alvo. O campo `mode` determina como o valor de `amount` será aplicado:

- `ADD`: adiciona `amount` ao Counter efetivo atual. Um valor positivo aumenta o Counter; um valor negativo o reduz.
- `SET`: define o Counter efetivo do alvo como o valor de `amount`, substituindo o valor que resultaria do Counter impresso e dos modificadores anteriores na ordem de aplicação.

Quando `mode` é omitido, o padrão é `ADD`, preservando a semântica das declarações existentes. `amount` aceita uma expressão numérica e pode ser calculado dinamicamente.

Exemplo de adição de Counter:

```json
{
  "type": "counter",
  "mode": "ADD",
  "target": "$self",
  "amount": 2000
}
```

Exemplo de definição de Counter para um valor absoluto:

```json
{
  "type": "counter",
  "mode": "SET",
  "target": "$self",
  "amount": 2000
}
```

Uma carta com Counter impresso de 1000 que recebe `SET` com `amount: 2000` passa a ter `effective_counter` igual a 2000, e não 3000. Com `ADD` e o mesmo valor, seu `effective_counter` passa a ser 3000.

Quando houver mais de um modificador aplicável, a engine os aplica na ordem determinada pelas Comprehensive Rules. O modificador pode atuar sobre uma carta na mão se `active_zones` incluir `HAND`. Nenhum desses modos altera o Counter impresso.

### negate_timing

Impede determinado timing para um jogador, conforme a duração e as regras de negação.

### 11. Durações

Valores:

* `THIS_BATTLE`

* `THIS_TURN`

* `UNTIL_YOUR_NEXT_TURN`

* `UNTIL_OPPONENT_NEXT_TURN`

* `UNTIL_OPPONENT_NEXT_REFRESH`

* `UNTIL_OPPONENT_NEXT_END_PHASE`

* `UNTIL_YOUR_NEXT_REFRESH`

* `PERMANENT`

* `WHILE`

`WHILE` exige uma condição associada. O modificador permanece ativo enquanto a condição for verdadeira.

A engine remove os modificadores expirados na janela correta do turno ou da batalha. `PERMANENT` permanece enquanto a fonte e as condições de aplicação forem válidas, salvo regra específica que determine o contrário.

### 12. Keywords

Keywords reconhecidas:

* `RUSH`

* `RUSH_CHARACTER`

* `BLOCKER`

* `DOUBLE_ATTACK`

* `BANISH`

* `UNBLOCKABLE`

A DSL declara a keyword. A engine implementa seu funcionamento segundo as regras oficiais.

Uma keyword concedida por efeito deve usar `grant_keyword` ou um modificador `keyword`. Uma keyword impressa deve aparecer em `keywords`.

### 13. Decisões pendentes

Tipos de decisão:

* `SELECT_TARGETS`

* `SELECT_OPTION`

* `YES_NO`

* `PAY_OR_DECLINE`

* `ORDER_TRIGGERS`

* `ORDER_CARDS`

* `REVEAL_CHOICE`

* `SELECT_BLOCKER`

* `CHOOSE_COUNT`

Uma decisão pendente contém, conceitualmente:

* identificador;

* jogador responsável;

* tipo;

* opções válidas;

* quantidade mínima e máxima, quando aplicável;

* referência à habilidade ou operação que originou a decisão.

A engine não pode aceitar uma resposta que não esteja entre as opções válidas.

Enquanto existir decisão pendente, nenhum jogador pode executar outra ação incompatível com a resolução em andamento.

### Decisões de ordenação

`ORDER_CARDS` representa uma decisão na qual o jogador responsável determina a sequência final de um conjunto de cartas.

Essa decisão pode ser originada por:

* `reorder`;

* `place_on_deck` com `order: "CHOOSER"`;

* `search` com `rest_order: "CHOOSER"`.

A decisão deve identificar exatamente quais cartas pertencem ao conjunto a ser ordenado.

Cada instância deve aparecer exatamente uma vez na resposta.

A engine deve rejeitar:

* cartas que não pertencem ao conjunto;

* cartas repetidas;

* omissão de cartas;

* inclusão de instâncias inexistentes.

A ordenação não pode alterar a propriedade das cartas nem modificar o destino definido pela operação original.

### 14. Gatilhos por evento e substituições

Habilidades `triggered` com `timing: "ON_EVENT"` exigem o campo `event`.

Tipos de evento:

* `KO`

* `REMOVED`

* `PLAYED`

* `TRASHED_FROM_HAND`

* `EVENT_ACTIVATED`

* `DAMAGE_TAKEN`

* `LIFE_COUNT_CHANGED`

* `DON_RETURNED_TO_DECK`

* `BLOCKER_ACTIVATED`

`LIFE_COUNT_CHANGED` ocorre sempre que a quantidade de cartas na zona `LIFE` de um jogador muda, independentemente da causa. Para esse evento, `owner` identifica o jogador cuja quantidade de cartas na Vida foi alterada.

`DON_RETURNED_TO_DECK` ocorre quando um ou mais DON!! de um jogador são devolvidos ao DON!! Deck em uma mesma ocorrência de movimentação. Os DON!! podem estar na área de custo ou anexados a cartas. Para esse evento, `owner` identifica o jogador a quem pertenciam os DON!! imediatamente antes da movimentação. O campo opcional `count` utiliza a estrutura `numeric_filter` e compara a quantidade de DON!! devolvidos naquela ocorrência específica. A engine registra uma ocorrência para cada conjunto de DON!! devolvido simultaneamente; movimentações realizadas em ocorrências distintas nunca são somadas, mesmo que aconteçam durante a mesma habilidade ou turno. O evento independe da causa da devolução, que pode ser restringida adicionalmente por `cause` quando aplicável.

`BLOCKER_ACTIVATED` ocorre quando um jogador efetivamente ativa uma carta como Blocker durante o Block Step. O evento somente existe quando uma ação válida de Blocker é aceita e ativada pelas regras do jogo. Uma carta possuir a keyword `BLOCKER`, receber permissão `BLOCK` ou estar elegível para bloquear não registra o evento por si só.

Para esse evento:

* `actor` identifica o jogador que efetivamente ativou o Blocker.
* `owner` identifica o proprietário original da carta utilizada como Blocker.
* `filter`, quando informado, restringe a carta efetivamente utilizada como Blocker.

`actor` aceita `SELF`, `OPPONENT` ou `ANY`, sempre em relação ao controlador da habilidade que observa o evento. `SELF` identifica uma ação realizada pelo próprio controlador da habilidade observadora; `OPPONENT` identifica uma ação realizada pelo oponente; `ANY` aceita uma ação realizada por qualquer um dos jogadores. `actor` não identifica o proprietário da carta. Essa informação permanece em `owner`.

A ocorrência `BLOCKER_ACTIVATED` corresponde à mesma ativação que satisfaz o timing `ON_BLOCK` da própria carta utilizada como Blocker. A engine não deve criar duas ocorrências distintas para a mesma ativação. Uma habilidade `ON_BLOCK` pertence à carta utilizada como Blocker; uma habilidade `ON_EVENT` com `BLOCKER_ACTIVATED` pode observar a ocorrência a partir de outra carta.

O evento não é registrado para uma tentativa recusada ou inválida. Também não é registrado apenas porque uma carta recebeu permissão `BLOCK`. A permissão não ignora o limite de uma ativação de Blocker por batalha nem permite bloquear um ataque que não possa ser bloqueado pelas regras, incluindo a aplicação de `UNBLOCKABLE`.

A ocorrência deve preservar internamente a identidade exata da instância utilizada como Blocker, o jogador que realizou a ação, o proprietário original da carta e a batalha à qual a ativação pertence. Essa identidade é necessária para que a engine não confunda cópias diferentes da mesma carta e processe corretamente as habilidades vinculadas à ocorrência.

A condição de uma habilidade `ON_EVENT` que observa `BLOCKER_ACTIVATED` é avaliada no momento em que a ocorrência é registrada, conforme as regras de ativação de efeitos automáticos. O resultado dessa avaliação é preservado para a ativação pendente, mas não dispensa a verificação de que a fonte da habilidade ainda pode ser ativada no momento normativo de sua ativação.

Exemplo genérico de filtro de uma ativação de Blocker realizada pelo oponente:

```json
{
  "kind": "triggered",
  "timing": "ON_EVENT",
  "event": {
    "type": "BLOCKER_ACTIVATED",
    "owner": "ANY",
    "actor": "OPPONENT"
  },
  "effect": {
    "op": "draw",
    "player": "SELF",
    "count": 1
  }
}
```

Exemplo genérico de uma habilidade que dispara quando pelo menos dois DON!! do próprio jogador são devolvidos simultaneamente:

```json
{
  "kind": "triggered",
  "timing": "ON_EVENT",
  "event": {
    "type": "DON_RETURNED_TO_DECK",
    "owner": "SELF",
    "count": {
      "cmp": "ge",
      "value": 2
    }
  },
  "effect": {
    "op": "draw",
    "player": "SELF",
    "count": 1
  }
}
```

Em habilidades `triggered` com `timing: "ON_EVENT"`, a condição é avaliada quando o evento é registrado, depois que a alteração correspondente no estado foi aplicada. Se a condição for satisfeita, a habilidade fica pendente com essa condição já confirmada. Mudanças posteriores na Vida, inclusive durante a resolução de outros efeitos, não cancelam retroativamente a ativação pendente.

Exemplo genérico de uma habilidade que depende de a quantidade de cartas na própria Vida ser zero após uma mudança:

```json
{
  "kind": "triggered",
  "timing": "ON_EVENT",
  "event": {
    "type": "LIFE_COUNT_CHANGED",
    "owner": "SELF"
  },
  "condition": {
    "cmp": {
      "left": {
        "count": {
          "zone": "LIFE",
          "owner": "SELF",
          "count": {"all": true}
        }
      },
      "operator": "eq",
      "right": 0
    }
  },
  "effect": {
    "op": "draw",
    "player": "SELF",
    "count": 1
  }
}
```

Os campos de evento aplicáveis podem restringir:

* `owner`, que identifica o jogador ou proprietário associado à ocorrência conforme a semântica do tipo de evento;

* `actor`, exclusivamente para `BLOCKER_ACTIVATED`, identificando o jogador que efetivamente realizou a ação;

* `filter`, quando o tipo de evento possuir uma carta associada que possa ser filtrada;

* `from`;

* `cause`;

* `source`;

* `count`.

Para `BLOCKER_ACTIVATED`, `actor` é obrigatório e `owner` continua identificando o proprietário da carta usada como Blocker. Os dois campos não são intercambiáveis.

### Replacement

Uma habilidade `replacement` exige:

* `replaces`: evento que pode ser substituído;

* `with`: efeito que substitui o evento, ou `null` quando a substituição cancela o evento sem executar outro efeito.

Exemplo conceitual:

```json
{
  "kind": "replacement",
  "replaces": {
    "event": "KO",
    "owner": "SELF",
    "cause": "OPPONENT_EFFECT"
  },
  "with": {
    "op": "sequence",
    "steps": [
      {
        "op": "trash",
        "select": {
          "zone": "HAND",
          "owner": "SELF",
          "count": {"exactly": 2}
        }
      },
      {
        "op": "move",
        "select": {
          "zone": "FIELD",
          "owner": "SELF",
          "filter": {"is_self": true},
          "count": {"exactly": 1}
        },
        "to": "TRASH"
      }
    ]
  }
}
```

O evento original não deve ser executado novamente depois de substituído. A engine precisa preservar a identidade do evento substituído para evitar loops de substituição.

A substituição só é oferecida quando todos os custos obrigatórios puderem ser pagos e as condições forem satisfeitas.

### 15. Semântica de resolução

* A habilidade só é oferecida quando seu timing e suas condições são válidos.

* Custos são verificados antes da ativação.

* Custos são pagos na ordem declarada.

* `activate_ability` com `ref` ativa uma habilidade pertencente à própria carta que contém a operação.

* `activate_ability` com `source` e `ability` ativa uma habilidade pertencente à instância indicada pelo binding.

* A ativação externa é uma instrução explícita de execução. O timing declarado identifica a habilidade, mas não exige que sua janela natural de ativação esteja ocorrendo naquele momento.

* A ativação externa não representa o jogo da carta referenciada, não paga seu custo normal de jogo e não dispara `ON_PLAY`.

* As condições, os custos próprios, os limites de utilização e as demais regras aplicáveis à habilidade referenciada continuam sendo respeitados.

* Durante a resolução da habilidade externa, `$self` representa a carta referenciada por `source`. Após sua resolução, o contexto da habilidade que originou a ativação é restaurado.

* A resolução segue a ordem do texto representado.

* Operações posteriores não são executadas antes das anteriores.

* Uma operação que não encontra alvos não inventa resultados.

* `up_to` permite selecionar zero.

* `exactly` exige a quantidade completa.

* Escolhas são feitas pelo jogador indicado em `chooser`.

* `choose` não muda o controlador da habilidade.

* Modificadores contínuos são recalculados quando o estado relevante muda.

* Uma carta que muda de zona e deixa o campo passa a ser tratada conforme as regras de identidade de instância.

* Substituições são verificadas antes da execução do evento substituído.

* Restrições prevalecem sobre permissões quando as regras determinarem.

* A ordem de resolução de habilidades simultâneas segue o Comprehensive Rules.

* Informação privada não pode ser exposta ao jogador que não tem direito de conhecê-la.

* O RNG deve ser determinístico a partir da seed da partida e do estado do gerador.

* O embaralhamento utiliza Fisher-Yates com o RNG da partida.

* A engine não pode transformar falhas de validação em efeitos vazios silenciosos.

* Uma carta marcada como `unimplemented` não pode entrar em uma partida executável.

### Validade e invalidação de efeitos

Um efeito que esteja total ou parcialmente invalidado pelas condições de outro efeito não pode ser executado na parte invalidada. Se estiver totalmente invalidado antes de sua ativação, não pode ser ativado, nenhuma escolha exigida por ele é realizada e nenhum custo de ativação é pago. Se estiver parcialmente invalidado, somente a parte invalidada deixa de ocorrer. Essas regras seguem a seção 8-2 do Comprehensive Rules.

A invalidação de um efeito não deve ser simulada por `may`, por uma escolha artificial ou por uma condição `if` que não esteja expressa no texto da carta. A validade do efeito é uma propriedade normativa verificada pela engine e é diferente de uma condição declarada na habilidade.

Uma carta que possua efeitos invalidados não passa a ser considerada uma carta sem efeito base. Efeitos automáticos ou ativados que já tenham sido ativados e resolvidos não são invalidados retroativamente por outros efeitos. Quando uma carta cujo efeito foi invalidado recebe um novo efeito, esse novo efeito não é automaticamente invalidado, salvo indicação contrária.

### Ativação de efeitos automáticos e movimentação de cartas

Quando o timing de um efeito automático é satisfeito, a engine deve preservar a identidade da carta que satisfez aquele timing. Se essa carta mudar de área antes da ativação do efeito automático, o efeito não é ativado nem resolvido, conforme a regra 8-1-3-1-3 do Comprehensive Rules. A avaliação anterior de uma condição não elimina essa exigência.

Efeitos automáticos cujo timing depende da movimentação de uma carta entre áreas somente são ativados quando a carta é movimentada para uma área aberta, conforme a regra 8-4-5. A engine deve verificar essa condição antes de ativar o efeito.

`ON_K_O` possui um procedimento específico: quando a carta é K.O.'d na área de Personagem, o timing é satisfeito e as condições são verificadas enquanto a carta ainda está nessa área. Se o efeito puder ser ativado, ele é ativado primeiro; depois disso, a carta é enviada à Lixeira e o efeito é resolvido com a fonte na Lixeira. Essa movimentação entre ativação e resolução é própria do procedimento `[On K.O.]` e não deve ser aplicada indiscriminadamente aos demais efeitos automáticos.

Durante o processamento normal de dano na Vida, uma carta com `[Trigger]` só pode ter seu Trigger ativado pelo procedimento de dano quando puder ser adicionada à mão a partir da Vida. Se um efeito ou uma substituição impedir essa movimentação para a mão, o Trigger não pode ser ativado. Quando ativado pelo procedimento normal de dano, o Trigger resolve enquanto a carta não pertence a nenhuma área e, após a resolução, a carta é enviada à Lixeira, salvo indicação contrária. A ativação externa por `activate_ability` continua sendo um procedimento diferente e não aplica automaticamente essa movimentação.

Se o timing de um efeito for satisfeito durante o processamento de dano, sua ativação normalmente ocorre depois que o processamento de dano correspondente termina. O procedimento especial de `[Trigger]` pode suspender o processamento de dano no momento previsto pelas regras para revelar e ativar o Trigger.

### Processamento imediato de regras e término da partida

O processamento de regras ocorre imediatamente quando o evento correspondente acontece, mesmo que outra ação ou operação esteja em andamento. A engine não deve adiar esse processamento até o término de uma sequência de efeitos.

Quando o processamento de derrota começa, todos os jogadores que satisfazem uma condição de derrota naquele momento perdem a partida. Se ambos satisfizerem as condições, ambos perdem; esse resultado não deve ser convertido em empate nem produzir um vencedor inexistente por escolha arbitrária da engine.

A operação `game_result` encerra imediatamente a partida quando é resolvida. O encerramento deve interromper a sequência atual, operações aninhadas, repetições, iterações e demais operações que ainda não foram resolvidas. Habilidades e decisões pendentes deixam de poder ser processadas depois do encerramento.

O encerramento da partida também impede a execução de novas ações. O estado terminal e seu resultado devem permanecer registrados e disponíveis na visão da partida, respeitando as regras de informação pública e privada.

### Negação de timing

`negate_timing`:

* aplica-se ao jogador indicado;

* afeta habilidades do timing indicado;

* também afeta cartas que entrem em campo depois da aplicação;

* não cria ativações;

* não cobra custos de habilidades impedidas;

* não remove keywords;

* não desativa habilidades estáticas;

* termina na duração definida.

### Restrição de alvo de ataque

`ATTACK_TARGET` impede que a carta seja selecionada como alvo de ataque por jogadores afetados.

A restrição é avaliada no momento da seleção do alvo e na validação final do ataque. Não impede que a carta ataque, seja descansada ou seja afetada por efeitos que não envolvam seleção como alvo de ataque.

### Restrições globais de ações

Uma restrição cujo `target` seja um `filter` não representa uma lista de instâncias selecionadas no momento da aplicação.

Ela representa um critério que deve ser avaliado sobre a carta envolvida na ação.

A engine deve avaliar a restrição no momento em que a ação é proposta e novamente quando a ação é validada definitivamente.

A restrição deve continuar aplicável a cartas que satisfaçam o filtro posteriormente, enquanto sua duração permanecer válida.

Exemplo: uma restrição de `PLAY` com filtro `card_type: CHARACTER` impede que o jogador jogue qualquer Personagem durante sua duração, inclusive cartas que ainda não estavam em sua mão quando o efeito foi criado.

### Permissões de ações

As permissões ampliam a elegibilidade de uma ação somente no aspecto definido por `permission_action`:

* `ATTACK` amplia a elegibilidade do ator para declarar ataques, sem remover requisitos independentes como estar ativo, respeitar a janela de batalha e não estar sujeito a proibição ou restrição aplicável.

* `ATTACK_TARGET` acrescenta ao conjunto básico de alvos legais as cartas que correspondam ao `target_scope` de uma permissão válida para o atacante. A permissão não remove nem substitui os alvos que já eram legais pelas regras básicas.

* `BLOCK` amplia a elegibilidade do ator para ser declarado como Blocker, sem remover requisitos independentes como estar ativo ou não estar sujeito a proibição ou restrição aplicável.

A engine reúne todas as permissões válidas aplicáveis ao ator e à ação. Para `ATTACK_TARGET`, combina os alvos básicos com a união dos escopos adicionais. Em seguida, aplica todas as proibições, restrições e demais requisitos das regras do jogo antes de oferecer ou validar a ação. Permissões duplicadas não duplicam uma mesma opção.

`ATTACK` e `ATTACK_TARGET` são permissões independentes. A primeira amplia a elegibilidade para iniciar ataques; a segunda amplia somente o conjunto de alvos. Uma não implica a outra.

`actor_scope` e `target_scope` são critérios dinâmicos, não listas de cartas capturadas. A engine os avalia sobre o estado atual quando calcula e valida a ação. Uma carta que entre posteriormente na zona pode passar a corresponder; uma carta que deixe de satisfazer o escopo deixa de corresponder.

Quando `actor` utiliza um `selector` em `grant_permission`, a seleção é resolvida uma vez durante a operação e as instâncias resultantes são os destinatários da permissão. Quando utiliza uma referência, o binding deve existir e identificar carta ou conjunto de cartas. Quando utiliza `actor_scope`, o conjunto de atores é calculado dinamicamente. Uma permissão estática aceita somente `$self` ou `actor_scope`, nunca um `selector`.

`SELF`, `OPPONENT` e `ANY` nos escopos são interpretados em relação ao controlador da habilidade que criou a permissão. Para permissões temporárias, esse controlador é registrado na resolução da operação; para permissões estáticas, é o controlador atual da fonte.

Uma permissão não anula `forbid`, `restriction`, restrições de outros efeitos ou requisitos do Comprehensive Rules que não sejam o aspecto de elegibilidade explicitamente coberto por sua `permission_action`.

### 16. Validação

A validação possui duas etapas obrigatórias.

### 16.1 JSON Schema

O objeto precisa obedecer integralmente ao JSON Schema da seção 25.

O schema verifica:

* tipos;

* campos obrigatórios;

* enums;

* estrutura das operações;

* parâmetros de custos;

* estrutura de condições;

* estrutura dos seletores;

* tipos de habilidades;

* modificadores;

* regras de deck;

* propriedades adicionais não permitidas.

### 16.2 Validação semântica

O schema não consegue verificar todas as referências e relações entre objetos. A validação semântica deve verificar:

* bindings declarados antes do uso;

* referências de habilidades existentes;

* validade das propriedades utilizadas em expressões, filtros e somatórios, incluindo propriedades impressas e dinâmicas;

* validade de `activate_ability.ref` como referência a uma habilidade existente na própria carta;

* declaração prévia do binding utilizado por `activate_ability.source`;

* compatibilidade entre o binding de `activate_ability.source` e uma referência a uma única instância de carta, admitindo um conjunto vazio quando a seleção de origem permitir zero resultados;

* validade estrutural de `activate_ability.ability`, incluindo `kind` e `timing` obrigatórios e `id` opcional;

* utilização de `triggered` ou `activated` como valores de `activate_ability.ability.kind`;

* correspondência entre `activate_ability.ability` e a habilidade existente na carta referenciada;

* ausência de ambiguidade na identificação da habilidade externa, exigindo `id` quando mais de uma habilidade corresponder à combinação de `kind` e `timing`.

* compatibilidade entre timing e tipo de habilidade;

* compatibilidade entre zona e operação;

* validade de `active_zones`;

* validade dos alvos;

* compatibilidade entre custos e fonte;

* coerência entre `status` e `unsupported_reason`;

* compatibilidade entre `card_type` e propriedades impressas;

* consistência de `once_per_turn_key`;

* uso correto de `ATTACK_TARGET`;

* validade das operações que manipulam conjuntos olhados ou revelados;

* validade de `search.chooser`;

* validade de `search.reveal`;

* validade de `search.rest_order`;

* validade dos conjuntos examinados, selecionados e não selecionados em `search`;

* compatibilidade entre `search.to`, `search.rest_to` e as zonas envolvidas;

* validade dos bindings produzidos por `search`;

* exclusividade entre `select` e `select_groups` em `place_on_deck`;

* validade individual dos seletores em `select_groups`;

* ausência de seleção duplicada entre grupos;

* validade da ordenação conjunta em `place_on_deck`;

* compatibilidade entre `order` e a quantidade de cartas movimentadas;

* validade de `filter` como alvo de `forbid`;

* validade de `filter` como alvo de modificadores `restriction`;

* avaliação dinâmica das restrições sobre ações futuras;

* validade de `permission_action` e compatibilidade entre a ação e os campos de ator e escopo;

* declaração prévia e tipo dos bindings utilizados por `grant_permission.actor`;

* resolução única de `grant_permission.actor` quando utilizar `selector`;

* uso de `$self` ou `actor_scope` em `permission.actor` estática, sem seleção ou decisão pendente;

* validade de `actor_scope` e `target_scope`, incluindo zonas, proprietário e filtros;

* obrigatoriedade de `target_scope` para `ATTACK_TARGET` e sua ausência para `ATTACK` e `BLOCK`;

* interpretação de `SELF`, `OPPONENT` e `ANY` em relação ao controlador da fonte da permissão;

* obrigatoriedade de `event.actor` para `BLOCKER_ACTIVATED` e rejeição desse campo nos demais tipos de evento;

* validade de `event.owner`, `event.actor` e `event.filter` conforme a semântica do tipo de evento;

* validade de `game_result`, incluindo jogador, resultado e uso exclusivo como operação de efeito;

* validade de `draw_up_to`, incluindo a expressão numérica utilizada como quantidade máxima;

* validade de `set_power_to_zero`, incluindo seletor e duração;

* validade de `set_base_cost` como operação e como modificador estático;

* validade de `current_base_cost` em expressões, filtros e campos `total`;

* validade de `deck_rule.rule.max_in_deck`, incluindo filtro e quantidade máxima;

* utilização de filtros de construção de deck somente sobre características da definição das cartas que possam ser avaliadas durante a construção;

* compatibilidade entre `once_per_turn`, `once_per_turn_key`, custos e a interrupção do pagamento conforme as regras oficiais;

* preservação das condições de ativação registradas em eventos sem ignorar as regras de validade da fonte e de movimentação de cartas antes da ativação;

* ausência de operações não reconhecidas.

Códigos de erro:

* `E_SCHEMA`

* `E_UNKNOWN_OP`

* `E_UNBOUND_REF`

* `E_UNKNOWN_ABILITY`

* `E_BAD_DURATION`

* `E_BAD_ZONE`

* `E_BAD_ACTION`

* `E_BAD_ACTIVE_ZONE`

* `E_BAD_ATTACK_TARGET`

* `E_BAD_COUNTER_FILTER`

* `E_INVALID_COST`

* `E_INVALID_TIMING`

* `E_INVALID_CARD`

* `E_UNSUPPORTED`

Uma carta com erro é rejeitada integralmente.

### 17. Regras que a engine implementa

A engine implementa as regras gerais do One Piece Card Game segundo o Comprehensive Rules adotado.

Inclui:

* preparação da partida;

* validação dos decks;

* aplicação de efeitos e regras de construção do deck, incluindo limites máximos, proibições e exceções de quantidade;

* sorteio e escolha de primeiro jogador;

* distribuição de Vida;

* fases e turnos;

* DON!!;

* custo e jogo de cartas;

* efeitos de cartas;

* resolução de habilidades de outras instâncias de cartas referenciadas por bindings através de `activate_ability`;

* identificação da habilidade externa pelos atributos declarados e execução de seu efeito segundo as regras aplicáveis;

* preservação do contexto da habilidade de origem e estabelecimento do contexto da carta referenciada durante a execução externa;

* batalha;

* declaração de ataques;

* Counter Step;

* Blocker;

* validação de que o jogador sendo atacado somente pode ativar Blocker uma vez durante aquela batalha;

* validação de que `UNBLOCKABLE` impede a ativação de Blocker e não pode ser ignorado por permissões `BLOCK`;

* registro único de `BLOCKER_ACTIVATED`, preservando a identidade da instância utilizada, o jogador que realizou a ação e o proprietário original da carta;

* identificação, a partir da mesma ocorrência, das habilidades `ON_BLOCK` da fonte e das habilidades `ON_EVENT` que correspondam ao evento.

* dano;

* Trigger;

* procedimento completo de ativação de Trigger durante dano na Vida, incluindo a impossibilidade de ativar Trigger quando a carta não puder ser adicionada à mão, a ausência temporária da carta em qualquer área durante a resolução e sua movimentação posterior para a Lixeira;

* distinção entre o procedimento normal de Trigger por dano na Vida e a ativação externa de uma habilidade `TRIGGER` por `activate_ability`;

* K.O.;

* procedimento especial de `[On K.O.]`, incluindo a ativação enquanto a carta ainda está na área de Personagem, sua movimentação posterior para a Lixeira e a resolução do efeito com a fonte nessa zona;

* movimentação entre zonas;

* substituições;

* efeitos contínuos;

* restrições;

* permissões de ações, incluindo elegibilidade de atores e ampliação de alvos legais;

* condições de vitória;

* processamento imediato das condições de derrota quando o evento correspondente ocorre;

* derrota simultânea de todos os jogadores que satisfaçam as condições de derrota quando o processamento de derrota começa;

* vitória imediata do jogador atacante quando, no momento em que o dano de um ataque ao Líder é determinado, o oponente já possui zero cartas na Vida, conforme a regra 7-1-4-1-1-1;

* empate quando nenhum jogador puder interromper um loop infinito, conforme a regra 11-1-1-1;

* concessão voluntária como procedimento externo de encerramento, que não pode ser imposta, alterada ou substituída por um efeito de carta;

* distinção entre vitória ou derrota determinada por efeito de carta, derrota processada pelas regras, vitória determinada pelo procedimento de batalha, concessão e empate por loop infinito;

* informação pública e privada;

* RNG.

A DSL não deve duplicar essas regras em cada carta. Ela declara somente as instruções específicas do texto da carta.

### 18. Estado e ações da engine

O estado da partida deve representar, no mínimo:

* jogadores;

* jogador ativo;

* fase atual;

* turno;

* Líderes;

* Personagens;

* Stages;

* decks;

* mãos;

* Vidas;

* Lixeiras;

* DON!! Decks;

* DON!! na área de custo;

* DON!! anexados;

* cartas descansadas e ativas;

* ataques e batalhas em andamento;

* identidade da ocorrência de Blocker em andamento, incluindo a instância utilizada, o jogador que realizou a ativação e o proprietário original da carta;

* habilidades pendentes;

* decisões pendentes;

* modificadores ativos;

* restrições ativas;

* flags;

* estado do RNG.

O estado da partida também deve representar seu encerramento e resultado final. No mínimo, deve ser possível identificar:

* se a partida está ativa ou encerrada;
* o vencedor, quando existir;
* o conjunto de jogadores derrotados;
* o motivo do encerramento, distinguindo pelo menos resultado determinado por efeito, processamento de derrota, vitória determinada por regra de batalha, concessão e empate por loop infinito.

Uma derrota simultânea pode resultar em nenhum vencedor e em ambos os jogadores derrotados. Esse resultado não é um empate. Um empate por loop infinito tem nenhum vencedor e nenhum jogador derrotado. A engine deve preservar essa distinção no estado final.

Cada carta em jogo precisa possuir uma identidade de instância independente do ID impresso. Duas cópias da mesma carta são instâncias distintas.

Modificadores ativos devem registrar:

* fonte;

* alvo;

* tipo;

* valor;

* jogador afetado;

* duração;

* condição;

* timing, quando aplicável.

Restrições globais baseadas em filtros também devem manter:

* fonte;

* filtro;

* ação restringida;

* jogador afetado;

* duração;

* origem da restrição, quando aplicável.

A engine deve preservar essas restrições até sua expiração, avaliando os filtros dinamicamente quando novas ações forem propostas.

### API conceitual

* `createGame(decks, seed)`: cria uma partida.

* `legalActions(player)`: retorna ações legais do jogador.

* `apply(player, action)`: aplica uma ação válida.

* `concede(player)`: registra a concessão voluntária do jogador e encerra a partida conforme as regras. Essa operação pertence à API externa da partida, não à DSL de cartas.

* `playerView(player)`: retorna o estado que aquele jogador pode conhecer.

Quando a partida estiver encerrada, `legalActions(player)` não oferece ações e `apply(player, action)` rejeita qualquer nova ação. `playerView(player)` continua retornando o estado terminal e o resultado final, sem expor informações ocultas às quais aquele jogador não tenha direito.

A engine não deve expor cartas ocultas na visão do oponente.

### 19. Exemplos de cartas representadas

Os exemplos abaixo demonstram estruturas da DSL. Os valores impressos e textos devem ser conferidos com a base oficial de cartas antes da aprovação definitiva.

Os exemplos preservam o valor histórico de `rules_version` sob o qual foram originalmente preparados. A atualização de `dsl_version` para 1.11 não atualiza automaticamente a versão das regras utilizada para sua aprovação. Cada exemplo e cada carta existente devem ser reavaliados conforme o Comprehensive Rules 1.2.2 antes de serem considerados dados aprovados para uma base atualizada.

### 19.1 Rocks D. Xebec — OP17-039

Exemplo de habilidade de Líder que revela a carta do topo e verifica seu trait:

```json
{
  "dsl_version": "1.11",
  "rules_version": "1.2.1",
  "id": "OP17-039",
  "name": "Rocks D. Xebec",
  "status": "implemented",
  "card_type": "LEADER",
  "colors": ["BLACK", "PURPLE"],
  "attributes": ["SPECIAL"],
  "power": 5000,
  "life": 4,
  "traits": ["Rocks Pirates"],
  "abilities": [
    {
      "id": "a1",
      "kind": "triggered",
      "timing": "ON_YOUR_LEADER_ATTACK",
      "optional": true,
      "effect": {
        "op": "sequence",
        "steps": [
          {
            "op": "reveal",
            "select": {
              "zone": "DECK",
              "owner": "SELF",
              "count": {"exactly": 1},
              "chooser": "SELF",
              "bind": "$revealed"
            }
          },
          {
            "op": "if",
            "cond": {
              "all": [
                {"has_trait": {"ref": "$revealed", "trait": "Rocks Pirates"}},
                {"is": {"ref": "$revealed", "property": "card_type", "value": "CHARACTER"}}
              ]
            },
            "then": {
              "op": "choose",
              "chooser": "SELF",
              "options": [
                {
                  "label": "ADD_TO_HAND",
                  "effect": {
                    "op": "move",
                    "select": {
                      "zone": "DECK",
                      "owner": "SELF",
                      "filter": {"is_self": true},
                      "count": {"exactly": 1}
                    },
                    "to": "HAND"
                  }
                },
                {
                  "label": "TRASH",
                  "effect": {
                    "op": "move",
                    "select": {
                      "zone": "DECK",
                      "owner": "SELF",
                      "filter": {"is_self": true},
                      "count": {"exactly": 1}
                    },
                    "to": "TRASH"
                  }
                }
              ]
            }
          }
        ]
      }
    }
  ]
}
```

### 19.2 Captain John — OP17-044

Exemplo de restrição de alvo de ataque enquanto a carta está descansada:

```json
{
  "dsl_version": "1.11",
  "rules_version": "1.2.1",
  "id": "OP17-044",
  "name": "Captain John",
  "status": "implemented",
  "card_type": "CHARACTER",
  "colors": ["BLACK", "PURPLE"],
  "attributes": ["SLASH"],
  "cost": 4,
  "power": 5000,
  "counter": 1000,
  "traits": ["Rocks Pirates"],
  "abilities": [
    {
      "id": "a1",
      "kind": "static",
      "condition": {"is_rested": "$self"},
      "modifiers": [
        {
          "type": "restriction",
          "target": {
            "zone": "FIELD",
            "owner": "SELF",
            "count": "all",
            "filter": {"not": {"is_self": true}}
          },
          "action": "ATTACK_TARGET",
          "player": "OPPONENT"
        }
      ]
    }
  ]
}
```

### 19.3 Charlotte Linlin — OP17-049

Exemplo de escolha feita pelo oponente:

```json
{
  "dsl_version": "1.11",
  "rules_version": "1.2.1",
  "id": "OP17-049",
  "name": "Charlotte Linlin",
  "status": "implemented",
  "card_type": "CHARACTER",
  "colors": ["BLACK", "PURPLE"],
  "attributes": ["SPECIAL"],
  "cost": 10,
  "power": 12000,
  "traits": ["The Four Emperors", "Big Mom Pirates"],
  "abilities": [
    {
      "id": "a1",
      "kind": "triggered",
      "timing": "ON_PLAY",
      "effect": {
        "op": "choose",
        "chooser": "OPPONENT",
        "options": [
          {
            "label": "DRAW",
            "effect": {
              "op": "draw",
              "player": "SELF",
              "count": 2
            }
          },
          {
            "label": "TRASH",
            "effect": {
              "op": "trash",
              "select": {
                "zone": "HAND",
                "owner": "SELF",
                "count": {"exactly": 2},
                "chooser": "SELF"
              }
            }
          }
        ]
      }
    }
  ]
}
```

### 19.4 Rocks D. Xebec — OP17-118

Exemplo de Counter condicional aplicado na mão.

A condição exige que exista pelo menos um Personagem próprio na área de Personagens e que nenhum desses Personagens possua Counter impresso maior que zero.

```json
{
  "dsl_version": "1.11",
  "rules_version": "1.2.1",
  "id": "OP17-118",
  "name": "Rocks D. Xebec",
  "status": "implemented",
  "card_type": "EVENT",
  "colors": ["BLACK", "PURPLE"],
  "cost": 1,
  "counter": 2000,
  "traits": ["Rocks Pirates"],
  "abilities": [
    {
      "id": "a1",
      "kind": "static",
      "active_zones": ["HAND"],
      "condition": {
        "all": [
          {
            "exists": {
              "zone": "FIELD",
              "owner": "SELF",
              "filter": {"card_type": "CHARACTER"}
            }
          },
          {
            "not": {
              "exists": {
                "zone": "FIELD",
                "owner": "SELF",
                "filter": {
                  "all": [
                    {"card_type": "CHARACTER"},
                    {
                      "counter": {
                        "cmp": "gt",
                        "value": 0
                      }
                    }
                  ]
                }
              }
            }
          }
        ]
      },
      "modifiers": [
        {
          "type": "counter",
          "target": "$self",
          "amount": 2000
        }
      ]
    }
  ]
}
```

A condição não considera Líder, Stage, Vida ou Lixeira. O filtro `counter` consulta o valor impresso, não o Counter efetivo.

### 19.5 Kyo — OP17-045

Exemplo de substituição de K.O. com custo de descarte:

```json
{
  "dsl_version": "1.11",
  "rules_version": "1.2.1",
  "id": "OP17-045",
  "name": "Kyo",
  "status": "implemented",
  "card_type": "CHARACTER",
  "colors": ["BLACK", "PURPLE"],
  "cost": 3,
  "power": 4000,
  "counter": 1000,
  "traits": ["Rocks Pirates"],
  "abilities": [
    {
      "id": "a1",
      "kind": "replacement",
      "replaces": {
        "event": "KO",
        "owner": "SELF",
        "cause": "OPPONENT_EFFECT",
        "filter": {"is_self": true}
      },
      "with": {
        "op": "optional_cost",
        "cost": [
          {
            "op": "trash",
            "select": {
              "zone": "HAND",
              "owner": "SELF",
              "count": {"exactly": 2}
            }
          }
        ],
        "effect": {
          "op": "move",
          "select": {
            "zone": "FIELD",
            "owner": "SELF",
            "filter": {"is_self": true},
            "count": {"exactly": 1}
          },
          "to": "TRASH"
        }
      }
    }
  ]
}
```

O evento original de K.O. é substituído. A engine não deve aplicar um segundo K.O. à mesma instância.

### 19.6 Streusen — OP17-050

Exemplo de olhar e reorganizar cartas do topo:

```json
{
  "dsl_version": "1.11",
  "rules_version": "1.2.1",
  "id": "OP17-050",
  "name": "Streusen",
  "status": "implemented",
  "card_type": "CHARACTER",
  "colors": ["BLACK", "PURPLE"],
  "cost": 3,
  "power": 4000,
  "counter": 1000,
  "traits": ["Big Mom Pirates"],
  "abilities": [
    {
      "id": "a1",
      "kind": "triggered",
      "timing": "ON_PLAY",
      "effect": {
        "op": "sequence",
        "steps": [
          {
            "op": "look",
            "player": "SELF",
            "zone": "DECK",
            "count": 3,
            "bind": "$looked"
          },
          {
            "op": "reorder",
            "ref": "$looked",
            "destination": "DECK_TOP",
            "chooser": "SELF"
          }
        ]
      }
    }
  ]
}
```

### 19.7 Usopp — EB02-022

Exemplo de condição por quantidade de Personagens e seleção de um Personagem sem efeito base na mão:

```json
{
  "dsl_version": "1.11",
  "rules_version": "1.2.1",
  "id": "EB02-022",
  "name": "Usopp",
  "status": "implemented",
  "card_type": "CHARACTER",
  "colors": ["BLUE"],
  "attributes": ["RANGED"],
  "cost": 4,
  "power": 5000,
  "counter": 1000,
  "traits": ["East Blue", "Straw Hat Crew"],
  "abilities": [
    {
      "id": "a1",
      "kind": "triggered",
      "timing": "ON_PLAY",
      "condition": {
        "cmp": {
          "left": {
            "count": {
              "zone": "FIELD",
              "owner": "SELF",
              "filter": {
                "all": [
                  {"card_type": "CHARACTER"},
                  {"power": {"cmp": "ge", "value": 5000}}
                ]
              },
              "count": {"all": true}
            }
          },
          "operator": "le",
          "right": 2
        }
      },
      "effect": {
        "op": "play_card",
        "select": {
          "zone": "HAND",
          "owner": "SELF",
          "filter": {
            "all": [
              {"card_type": "CHARACTER"},
              {"power": {"cmp": "le", "value": 6000}},
              {"no_base_effect": true}
            ]
          },
          "count": {"up_to": 1},
          "chooser": "SELF"
        },
        "pay_cost": false
      }
    }
  ]
}
```

O Personagem EB02-022 recém-jogado participa da contagem da condição `[On Play]`. A seleção da mão aceita até 1 Personagem com poder efetivo de até 6000 e sem efeito base. O jogo da carta selecionada não paga seu custo normal.

### 19.8 Ativação de habilidade de outra carta

Exemplo de ativação de uma habilidade Trigger pertencente a uma carta previamente selecionada e identificada por binding:

```json
{
  "op": "sequence",
  "steps": [
    {
      "op": "reveal",
      "select": {
        "zone": "HAND",
        "owner": "SELF",
        "count": {
          "exactly": 1
        },
        "chooser": "SELF",
        "bind": "$revealed"
      }
    },
    {
      "op": "activate_ability",
      "source": "$revealed",
      "ability": {
        "kind": "triggered",
        "timing": "TRIGGER"
      }
    }
  ]
}
```

A operação não joga a carta revelada. Ela identifica e ativa a habilidade Trigger da instância vinculada. O efeito da habilidade é executado conforme sua representação estruturada e as regras aplicáveis.

Quando a seleção de origem permitir zero resultados, a ausência de carta no binding não gera uma ativação. Quando necessário, um filtro `has_ability` pode restringir a seleção às cartas que possuem a habilidade requerida.

### 21. Testes de aceitação

Os cenários devem ser executados pela engine após a implementação. A aprovação do schema, isoladamente, não prova que o efeito está correto.

### 21.1 Imu

| #  | Situação                                                         | Resultado esperado                                                                       |
|----|------------------------------------------------------------------|------------------------------------------------------------------------------------------|
| 1  | Início de jogo com Imu                                           | A habilidade de preparação oferece o Stage válido e embaralha o deck depois da operação. |
| 2  | Imu ativa a habilidade uma vez no turno                          | A habilidade pode ser ativada se os custos forem pagáveis.                               |
| 3  | Imu tenta ativá-la novamente no mesmo turno                      | A segunda ativação é recusada por once_per_turn.                                         |
| 4  | The Empty Throne com 19 cartas na Lixeira                        | O modificador de poder aplica-se durante o turno correto.                                |
| 5  | Mary Geoise está em campo                                        | Personagens Celestial Dragons elegíveis recebem a redução de custo.                      |
| 6  | Five Elders ativa seu efeito com os alvos necessários na Lixeira | A seleção respeita trait, poder e nomes diferentes.                                      |
| 7  | Um Five Elder protegido sofre efeito de K.O. do oponente         | A restrição impede o K.O. quando aplicável.                                              |
| 8  | Ju Peter tem condição de Lixeira satisfeita                      | O poder base dos alvos elegíveis é definido corretamente.                                |
| 9  | Killingham sofre K.O. com duas cartas na mão                     | O custo opcional pode ser pago e a habilidade executa.                                   |
| 10 | Killingham sofre K.O. com uma carta na mão                       | O custo não é pagável e a habilidade não é oferecida.                                    |
| 11 | Evento com Trigger é revelado                                    | O efeito Trigger é executado sem pagar o custo normal do Evento.                         |
| 12 | Condição de Líder Imu não é satisfeita                           | O efeito condicionado não executa sua operação interna.                                  |

### 21.2 Teach

| #  | Situação                                                | Resultado esperado                                             |
|----|---------------------------------------------------------|----------------------------------------------------------------|
| 13 | Teach está em campo e um Personagem entra com On Play   | O timing On Play do oponente é negado conforme o efeito ativo. |
| 14 | O oponente joga uma carta depois da negação             | A negação também se aplica à nova carta.                       |
| 15 | O oponente declara um ataque com When Attacking         | O timing When Attacking continua funcionando.                  |
| 16 | A duração da negação termina                            | On Play volta a funcionar para o jogador afetado.              |
| 17 | Jesus Burgess seria K.O. por efeito do oponente         | A restrição impede esse K.O.                                   |
| 18 | Jesus Burgess tem a condição de Lixeira satisfeita      | O modificador de poder é calculado corretamente.               |
| 19 | Shiryu ataca sem o DON!! exigido                        | A habilidade não é oferecida.                                  |
| 20 | Avalo Pizarro tenta pagar um custo com Stage descansado | O custo não é pagável.                                         |
| 21 | Sanjuan Wolf tem a condição de Lixeira satisfeita       | O custo efetivo e Blocker são aplicados corretamente.          |
| 22 | Kuzan sofre K.O.                                        | O efeito de saída joga a carta válida descansada.              |

### 21.3 Rocks D. Xebec

| #  | Situação                                                                          | Resultado esperado                                                                                          |
|----|-----------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|
| 23 | Líder declara ataque                                                              | O timing específico do Líder dispara, sem confundir com ataque de Personagem.                               |
| 24 | A carta revelada pelo Líder possui Rocks Pirates                                  | A condição de trait é satisfeita.                                                                           |
| 25 | A carta revelada não possui Rocks Pirates                                         | A operação condicional não executa.                                                                         |
| 26 | Captain John está descansado                                                      | A restrição de alvo de ataque é aplicada.                                                                   |
| 27 | Captain John está ativo                                                           | A restrição condicionada deixa de existir.                                                                  |
| 28 | O oponente tenta atacar outro Personagem enquanto Captain John está descansado    | O alvo é recusado.                                                                                          |
| 29 | O oponente tenta atacar Captain John                                              | O ataque continua permitido, respeitadas as demais regras.                                                  |
| 30 | O efeito de Linlin oferece duas opções                                            | A decisão é apresentada ao oponente, mas os efeitos continuam sendo controlados pelo jogador da habilidade. |
| 31 | Kyo seria K.O. por efeito do oponente                                             | A substituição é oferecida e o descarte de duas cartas é pago uma única vez.                                |
| 32 | Kyo não possui duas cartas disponíveis na mão                                     | A substituição com esse custo não pode ser paga.                                                            |
| 33 | Streusen olha três cartas                                                         | Todas permanecem identificadas no binding.                                                                  |
| 34 | Streusen coloca as cartas olhadas no topo                                         | Todas as cartas são colocadas, com a ordem definida pela decisão aplicável.                                 |
| 35 | OP17-118 está na mão e existe Personagem próprio sem Counter impresso             | O modificador de Counter é aplicado.                                                                        |
| 36 | OP17-118 está na mão e todos os Personagens próprios possuem Counter impresso     | O modificador não é aplicado.                                                                               |
| 37 | Não existe Personagem próprio no campo                                            | O modificador não é aplicado.                                                                               |
| 38 | Existe Líder, mas nenhum Personagem próprio                                       | O modificador não é aplicado.                                                                               |
| 39 | Existe Personagem próprio com Counter efetivo concedido, mas sem Counter impresso | A condição considera o Counter impresso, conforme o texto da carta.                                         |
| 40 | Personagem sem Counter impresso está somente na Vida ou Lixeira                   | A carta não participa da verificação.                                                                       |

### 21.4 Buggy e seleção de cartas

Os seguintes cenários adicionais verificam os recursos introduzidos na versão 1.3.

| #  | Situação                                                                          | Resultado esperado                                                                    |
|----|-----------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| 41 | Mr.3 examina quatro cartas e encontra cartas elegíveis                            | A seleção respeita o filtro e o limite de uma carta.                                  |
| 42 | Mr.3 não encontra nenhuma carta elegível                                          | Nenhuma carta é adicionada à mão; todas as examinadas seguem para o destino definido. |
| 43 | Mr.3 seleciona uma carta elegível                                                 | A carta selecionada é revelada quando reveal é TAKEN.                                 |
| 44 | Mr.3 não seleciona uma carta                                                      | Nenhuma carta é revelada por TAKEN.                                                   |
| 45 | Mr.3 utiliza reveal: ALL                                                          | Todas as cartas examinadas são reveladas.                                             |
| 46 | Mr.3 coloca cartas restantes no fundo com rest_order: CHOOSER                     | O jogador responsável determina a ordem final das cartas não selecionadas.            |
| 47 | Mr.3 coloca cartas restantes no fundo com rest_order: RULES                       | A engine aplica a ordem determinada pelas regras, sem oferecer escolha não prevista.  |
| 48 | Uma restrição de jogo impede jogar Personagens                                    | O jogador não pode jogar Personagens durante a duração da restrição.                  |
| 49 | Uma carta de Personagem entra na mão depois da criação da restrição               | A restrição também se aplica à nova carta.                                            |
| 50 | O jogador tenta jogar um Evento durante uma restrição exclusiva a Personagens     | O Evento continua podendo ser jogado, respeitadas as demais regras.                   |
| 51 | Mr.4 & Miss.MerryChristmas seleciona um Personagem em cada grupo                  | Cada seleção respeita seu próprio filtro e limite.                                    |
| 52 | Uma mesma carta satisfaz os filtros dos dois grupos                               | A mesma instância não pode ser selecionada duas vezes.                                |
| 53 | O primeiro grupo seleciona uma carta que também satisfaz o segundo grupo          | A carta fica indisponível para uma segunda seleção.                                   |
| 54 | As cartas dos dois grupos são movimentadas ao fundo do deck                       | Todas são movimentadas como um único conjunto.                                        |
| 55 | A operação utiliza order: CHOOSER                                                 | O jogador determina a ordem conjunta de todas as cartas selecionadas.                 |
| 56 | Uma resposta de ordenação omite uma das cartas selecionadas                       | A resposta é rejeitada.                                                               |
| 57 | Uma resposta de ordenação inclui uma carta que não pertence ao conjunto           | A resposta é rejeitada.                                                               |
| 58 | Uma resposta de ordenação repete uma instância                                    | A resposta é rejeitada.                                                               |
| 59 | Uma operação de place_on_deck utiliza select e select_groups simultaneamente      | O JSON é rejeitado pelo schema.                                                       |
| 60 | Uma operação de place_on_deck não possui nenhum dos dois campos de seleção        | O JSON é rejeitado pelo schema.                                                       |
| 61 | Uma restrição global é aplicada antes de uma carta correspondente entrar no campo | A restrição continua válida quando a carta entra.                                     |
| 62 | A duração da restrição global termina                                             | A restrição deixa de impedir a ação.                                                  |

### 21.5 Efeito base — EB02-022 Usopp

| #  | Situação                                                                 | Resultado esperado                                                            |
|----|--------------------------------------------------------------------------|-------------------------------------------------------------------------------|
| 63 | Personagem sem `abilities` e `keywords` impressas, mas com Counter +1000 | Satisfaz `no_base_effect: true`.                                              |
| 64 | Personagem cujo único texto de efeito impresso é `[Trigger]`             | Não satisfaz `no_base_effect: true`.                                          |
| 65 | Personagem com texto de efeito impresso recebe uma negação de efeitos    | Não passa a satisfazer `no_base_effect: true`.                                |
| 66 | Personagem sem efeito base recebe um efeito concedido durante a partida  | Continua satisfazendo `no_base_effect: true`.                                 |
| 67 | Usopp resolve seu `[On Play]` com poder 5000                             | O próprio Usopp é incluído na contagem de Personagens com poder 5000 ou mais. |
| 68 | Usopp encontra na mão um Personagem com poder até 6000 e sem efeito base | Pode jogar até 1 Personagem sem pagar seu custo normal.                       |

### 21.6 Ativação de habilidade de outra carta

| #  | Situação                                                                                                   | Resultado esperado                                                                                               |
|----|------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|
| 69 | Uma habilidade utiliza `activate_ability.ref` para ativar outra habilidade da própria carta                | A habilidade identificada é ativada normalmente, preservando a compatibilidade com a forma anterior da operação. |
| 70 | Uma habilidade utiliza `activate_ability.source` com um binding que contém uma única carta com `[Trigger]` | A habilidade `triggered` com `timing: "TRIGGER"` da carta referenciada é ativada.                                |
| 71 | A seleção que produz o binding de `source` permite até uma carta, mas nenhuma carta é selecionada          | Nenhuma habilidade é ativada e a resolução continua conforme as regras aplicáveis.                               |
| 72 | O binding utilizado por `source` contém mais de uma instância de carta                                     | A referência é considerada inválida, pois a operação exige uma única fonte.                                      |
| 73 | A carta referenciada não possui habilidade correspondente aos campos `kind` e `timing`                     | Nenhuma habilidade é ativada. A engine não inventa uma habilidade alternativa.                                   |
| 74 | Duas habilidades da carta referenciada possuem o mesmo `kind` e `timing`                                   | A referência exige `id` para identificar inequivocamente a habilidade pretendida.                                |
| 75 | A habilidade externa referenciada possui `id`, `kind` e `timing` compatíveis                               | Somente a habilidade identificada é ativada.                                                                     |
| 76 | Uma operação tenta ativar uma habilidade `static`, `replacement` ou `deck_rule`                            | A estrutura é rejeitada, pois esses tipos não são ativáveis por `activate_ability`.                              |
| 77 | Uma operação externa ativa um Trigger de uma carta que está na mão                                         | O Trigger é executado sem jogar a carta, pagar seu custo normal ou disparar `ON_PLAY`.                           |
| 78 | A habilidade externa possui condição ou custo próprio                                                      | A condição e o custo declarados na habilidade referenciada são respeitados pela engine.                          |
| 79 | A habilidade externa utiliza `$self` em uma expressão ou seletor                                           | `$self` identifica a instância da carta referenciada por `source`.                                               |
| 80 | A habilidade externa termina e a operação de origem possui operações posteriores                           | O contexto original da habilidade que chamou `activate_ability` é restaurado.                                    |
| 81 | A operação externa utiliza simultaneamente `ref` e `source`                                                | O JSON é rejeitado pelo schema.                                                                                  |
| 82 | A operação utiliza `source`, mas não informa `ability`                                                     | O JSON é rejeitado pelo schema.                                                                                  |
| 83 | A operação utiliza `ability`, mas não informa `source`                                                     | O JSON é rejeitado pelo schema.                                                                                  |

### 21.7 Poder base atual, habilidades efetivas e mudanças na Vida

| #  | Situação                                                                                                | Resultado esperado                                                                                                                               |
|----|---------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| 84 | Uma carta possui `base_power: 4000` e ainda não recebeu efeitos que definam seu poder base              | `base_power` e `current_base_power` são ambos avaliados como 4000.                                                                               |
| 85 | Um efeito define o poder base atual da carta como 8000                                                  | `current_base_power` torna-se 8000; `power` é recalculado a partir desse valor e dos modificadores aplicáveis; `base_power` continua sendo 4000. |
| 86 | Um modificador estático seleciona cartas com `current_base_power: 4000` e define o valor como 8000      | A elegibilidade é verificada antes da aplicação do próprio modificador, sem auto-referência ou alternância recursiva.                            |
| 87 | Dois ou mais modificadores estáticos definem poder base ou dependem de `current_base_power`             | A engine aplica e avalia os modificadores na ordem determinada pelas Comprehensive Rules, sem acumular avaliações anteriores.                    |
| 88 | Uma carta com habilidade `[Trigger]` tem seus efeitos negados                                           | `has_ability` sem `effective: true` ainda identifica a habilidade declarada; com `effective: true`, não a identifica enquanto estiver negada.    |
| 89 | A quantidade de cartas na Vida muda e, após a mudança, é zero                                           | Um evento `LIFE_COUNT_CHANGED` com `owner` correspondente é registrado e a condição baseada na contagem de `LIFE` é avaliada nesse estado.       |
| 90 | Outro efeito altera novamente a Vida depois que uma habilidade `ON_EVENT` foi registrada                | Uma condição satisfeita no registro do evento permanece satisfeita para a ativação pendente e não é invalidada pela alteração posterior.         |
| 91 | A quantidade de cartas na Vida muda, mas o resultado não satisfaz a condição declarada                  | A habilidade não é colocada como ativação pendente.                                                                                              |
| 92 | A fonte de um modificador `set_base_power` deixa de estar ativa ou sua condição deixa de ser satisfeita | `current_base_power` é recalculado a partir do valor impresso e dos demais modificadores ainda aplicáveis.                                       |

### 21.8 Counter efetivo — Portgas.D.Ace OP16-118

| #  | Situação                                                                                     | Resultado esperado                                                  |
|----|----------------------------------------------------------------------------------------------|---------------------------------------------------------------------|
| 93 | Uma carta com Counter impresso de 1000 recebe `counter` com `mode: "SET"` e `amount: 2000`   | `effective_counter` passa a ser 2000, sem somar o Counter impresso. |
| 94 | Uma carta com Counter impresso de 1000 recebe `counter` com `mode: "ADD"` e `amount: 2000`   | `effective_counter` passa a ser 3000.                               |
| 95 | Uma carta com Counter impresso de 1000 recebe `counter` sem informar `mode` e `amount: 2000` | O padrão `ADD` é aplicado e `effective_counter` passa a ser 3000.   |

### 21.9 Permissões de ações

| #   | Situação                                                                                             | Resultado esperado                                                                                       |
|-----|------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|
| 96  | `grant_permission` concede `ATTACK_TARGET` ao próprio Personagem para Personagens ativos do oponente | Os Personagens ativos correspondentes passam a ser alvos adicionais legais para ataques do ator.         |
| 97  | A duração de uma permissão `grant_permission` termina                                                | A permissão temporária deixa de ampliar a elegibilidade da ação.                                         |
| 98  | Uma habilidade estática declara `permission` com `ATTACK_TARGET`                                     | A permissão permanece válida enquanto a habilidade estática estiver ativa e sua condição for satisfeita. |
| 99  | Uma fonte estática sai de suas zonas ativas ou sua condição deixa de ser satisfeita                  | A permissão estática deixa de ser aplicada.                                                              |
| 100 | `grant_permission.actor` utiliza um `selector`                                                       | A seleção é resolvida uma única vez e as instâncias selecionadas recebem a permissão.                    |
| 101 | `grant_permission.actor` utiliza um binding que contém várias cartas                                 | Todas as instâncias do conjunto recebem a permissão.                                                     |
| 102 | `grant_permission.actor` utiliza `actor_scope` e uma carta correspondente entra posteriormente       | A carta passa a receber a permissão quando satisfaz o escopo no momento da ação.                         |
| 103 | Uma seleção de atores retorna um conjunto vazio                                                      | Nenhum ator recebe a permissão e nenhuma instância é inventada.                                          |
| 104 | Uma carta deixa de corresponder a `actor_scope`                                                      | Ela deixa de receber a permissão dinâmica.                                                               |
| 105 | Uma carta correspondente entra na zona de `target_scope` depois da concessão                         | Ela passa a ser um alvo adicional elegível quando satisfaz o filtro.                                     |
| 106 | Um alvo deixa de satisfazer o filtro de `target_scope`                                               | Ele deixa de ser elegível por essa permissão.                                                            |
| 107 | Uma permissão `ATTACK` é concedida a um Personagem recém-jogado                                      | O ator pode declarar ataque, respeitando estado, janela de batalha e demais restrições independentes.    |
| 108 | Uma permissão `BLOCK` é concedida a uma carta sem `BLOCKER`                                          | O ator pode ser declarado como Blocker, respeitando estado e demais restrições independentes.            |
| 109 | Um atacante descansado possui permissão `ATTACK_TARGET`                                              | A permissão não permite declarar ataque enquanto o ator estiver descansado.                              |
| 110 | Uma carta é alvo básico e também corresponde a `target_scope`                                        | A carta aparece uma única vez no conjunto de alvos legais.                                               |
| 111 | Dois escopos de permissões incluem a mesma carta como alvo                                           | A carta aparece uma única vez no conjunto de alvos legais.                                               |
| 112 | Um alvo adicional permitido também está sujeito a `forbid` ou `restriction`                          | A proibição ou restrição continua impedindo a ação quando aplicável.                                     |
| 113 | Uma permissão `ATTACK_TARGET` é aplicada sem informar `target_scope`                                 | O JSON é rejeitado pelo schema.                                                                          |
| 114 | Uma permissão `ATTACK` ou `BLOCK` informa `target_scope`                                             | O JSON é rejeitado pelo schema.                                                                          |
| 115 | Um modificador estático `permission` utiliza um `selector` como `actor`                              | O JSON é rejeitado pelo schema.                                                                          |
| 116 | Uma permissão estática utiliza `actor_scope`                                                         | O conjunto de atores é reavaliado sem criar decisões pendentes.                                          |
| 117 | Uma permissão `ATTACK_TARGET` é concedida ao atacante                                                | Os alvos normalmente legais pelas regras básicas continuam legais.                                       |
| 118 | Uma permissão `ATTACK` é concedida a uma carta sem `RUSH`                                            | A carta recebe a permissão de ataque, mas `has_keyword: RUSH` continua falso.                            |
| 119 | Uma permissão `BLOCK` é concedida a uma carta sem `BLOCKER`                                          | A carta recebe a permissão de bloquear, mas `has_keyword: BLOCKER` continua falso.                       |
| 120 | `owner: "SELF"` ou `owner: "OPPONENT"` é utilizado em um escopo de permissão                         | A referência é interpretada em relação ao controlador da fonte da permissão.                             |
| 121 | Um ator possui permissões `ATTACK` e `ATTACK_TARGET` simultaneamente                                 | Pode atacar os alvos adicionais se todos os demais requisitos de ataque forem satisfeitos.               |

### 21.10 Eventos, resultados terminais e regras gerais da versão 1.11

Os cenários abaixo verificam as semânticas gerais adicionadas ou esclarecidas na versão 1.11. Não dependem de IDs de cartas específicos.

| #   | Situação                                                                                                    | Resultado esperado                                                                                                                                               |
|-----|-------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 122 | O jogador sendo atacado ativa validamente um Blocker                                                        | O evento `BLOCKER_ACTIVATED` é registrado uma única vez e o timing `ON_BLOCK` da própria carta é identificado.                                                   |
| 123 | O jogador sendo atacado já ativou um Blocker durante a batalha e tenta utilizar outro                       | A segunda ativação é recusada, mesmo que a outra carta possua `BLOCKER` ou permissão `BLOCK`.                                                                    |
| 124 | Um ataque possui `UNBLOCKABLE`                                                                              | A engine não permite a ativação de Blocker contra esse ataque, mesmo que a carta possua permissão `BLOCK`.                                                       |
| 125 | O oponente ativa validamente um Blocker e a habilidade observadora utiliza `actor: "OPPONENT"`              | O evento corresponde ao filtro de ator.                                                                                                                          |
| 126 | O controlador ativa um Blocker e a habilidade observadora utiliza `actor: "OPPONENT"`                       | O evento não corresponde ao filtro de ator.                                                                                                                      |
| 127 | Uma carta recebe permissão `BLOCK`, mas não é efetivamente utilizada como Blocker                           | Nenhum evento `BLOCKER_ACTIVATED` é registrado.                                                                                                                  |
| 128 | Uma tentativa de Blocker é inválida e não é aceita                                                          | Nenhum evento `BLOCKER_ACTIVATED` é registrado.                                                                                                                  |
| 129 | O proprietário da carta utilizada como Blocker não corresponde ao jogador que a ativou                      | `owner` e `actor` identificam corretamente os dois conceitos, sem confusão.                                                                                      |
| 130 | Uma ativação válida de Blocker satisfaz uma habilidade `ON_BLOCK` e uma habilidade observadora `ON_EVENT`   | Ambas são identificadas a partir da mesma ocorrência, sem registrar duas ativações de Blocker.                                                                   |
| 131 | A carta que satisfez o timing de um efeito automático sai de sua área antes da ativação desse efeito        | O efeito automático não é ativado nem resolvido, conforme a regra 8-1-3-1-3.                                                                                     |
| 132 | Um personagem sofre K.O. e possui habilidade `[On K.O.]` válida                                             | O efeito é ativado enquanto a carta ainda está na área de Personagem, a carta é enviada à Lixeira e o efeito é resolvido na Lixeira.                             |
| 133 | Uma carta com `[Trigger]` na Vida não pode ser adicionada à mão devido a efeito ou substituição             | O Trigger não pode ser ativado pelo procedimento normal de dano na Vida.                                                                                         |
| 134 | Um Trigger é ativado pelo procedimento normal de dano na Vida                                               | A carta não pertence a nenhuma área durante a resolução e é enviada à Lixeira depois, salvo indicação contrária.                                                 |
| 135 | Uma habilidade é ativada e, durante o pagamento de seus custos, um custo restante se torna impossível       | Os custos ainda possíveis são pagos, os já pagos não são desfeitos e o efeito posterior aos custos não é resolvido.                                              |
| 136 | A situação anterior ocorre em uma habilidade com `once_per_turn`                                            | O limite permanece consumido e a habilidade não pode ser ativada novamente no mesmo turno.                                                                       |
| 137 | Um custo obrigatório já é impossível antes da ativação                                                      | A habilidade não é ativada, nenhum custo é pago e nenhum limite de ativação é consumido.                                                                         |
| 138 | Uma habilidade está totalmente invalidada antes de sua ativação                                             | A habilidade não é ativada, nenhuma escolha é apresentada e nenhum custo de ativação é pago.                                                                     |
| 139 | Apenas uma parte de um efeito está invalidada                                                               | A parte inválida não ocorre, mas as demais partes válidas continuam sujeitas às regras normais.                                                                  |
| 140 | Uma carta possui efeito invalidado                                                                          | A carta não passa a satisfazer `no_base_effect: true` por causa da invalidação.                                                                                  |
| 141 | Um efeito automático ou ativado já foi ativado e resolvido e outro efeito tenta invalidá-lo retroativamente | A resolução já concluída não é invalidada retroativamente.                                                                                                       |
| 142 | Uma carta cujo efeito foi invalidado recebe uma nova habilidade                                             | A nova habilidade não é automaticamente invalidada, salvo indicação contrária.                                                                                   |
| 143 | Uma operação `if` representa uma condição não satisfeita da qual dependem cláusulas posteriores             | As operações dependentes são colocadas dentro de `then` e não são resolvidas quando a condição não é satisfeita.                                                 |
| 144 | Uma cláusula `then` anterior não pode ser executada, mas sua condição `if` foi satisfeita                   | As cláusulas posteriores permitidas pelo texto continuam podendo ser resolvidas.                                                                                 |
| 145 | Uma operação `draw_up_to` tem máximo maior que zero                                                         | O jogador pode encerrar a ação ou comprar uma carta em cada etapa, até atingir o máximo ou encerrar.                                                             |
| 146 | O jogador escolhe encerrar uma operação `draw_up_to`                                                        | Nenhuma carta adicional é comprada e a operação termina.                                                                                                         |
| 147 | Uma operação `draw_up_to` possui máximo zero ou negativo                                                    | Nenhuma carta é comprada.                                                                                                                                        |
| 148 | Uma operação `draw_up_to` continua quando o deck está sem cartas                                            | A engine aplica imediatamente a condição normal de derrota por deck vazio.                                                                                       |
| 149 | `set_power_to_zero` é aplicado a uma carta com poder positivo                                               | O poder é reduzido pelo valor que possuía no momento da ativação durante a duração indicada.                                                                     |
| 150 | `set_power_to_zero` é aplicado a uma carta com poder negativo                                               | Nenhuma alteração de poder é produzida por essa operação.                                                                                                        |
| 151 | Um efeito posterior aumenta o poder de uma carta afetada por `set_power_to_zero`                            | O modificador posterior é aplicado normalmente; o efeito não funciona como um limite permanente de zero.                                                         |
| 152 | Dois efeitos `set_base_power` definem valores diferentes para a mesma carta                                 | O maior valor é aplicado, independentemente da ordem de declaração dos efeitos.                                                                                  |
| 153 | Dois efeitos `set_base_cost` definem valores diferentes para a mesma carta                                  | O maior valor é aplicado, independentemente da ordem de declaração dos efeitos.                                                                                  |
| 154 | Uma operação ou modificador `set_base_cost` é aplicado                                                      | `current_base_cost` é alterado sem modificar o valor impresso `base_cost`.                                                                                       |
| 155 | Uma expressão, filtro ou total consulta `current_base_cost`                                                 | O valor base atual é utilizado e não confundido com o custo impresso ou o custo efetivo final.                                                                   |
| 156 | Uma regra `max_in_deck` limita cartas que correspondem a determinado filtro                                 | O deck é aceito somente quando a quantidade total correspondente não ultrapassa o limite declarado.                                                              |
| 157 | Uma regra `forbid_in_deck` corresponde a uma carta incluída no deck                                         | A composição do deck é rejeitada.                                                                                                                                |
| 158 | Uma regra `unlimited_copies` está ativa                                                                     | O limite padrão de quatro cópias do número de carta abrangido é removido, mas as demais regras de construção continuam sendo aplicadas.                          |
| 159 | Uma carta possui mais de uma regra de construção de deck aplicável                                          | Todas as restrições e exceções são avaliadas em conjunto conforme o escopo de cada efeito.                                                                       |
| 160 | Um evento `BLOCKER_ACTIVATED` não informa `actor`                                                           | O JSON é rejeitado pelo schema.                                                                                                                                  |
| 161 | Um evento de outro tipo informa `actor`                                                                     | O JSON é rejeitado pelo schema da versão 1.11.                                                                                                                   |
| 162 | `game_result` determina `player: "SELF"` com `result: "WIN"`                                                | O controlador da habilidade é declarado vencedor e a partida termina imediatamente.                                                                              |
| 163 | `game_result` determina `player: "OPPONENT"` com `result: "LOSE"`                                           | O oponente é declarado perdedor, o controlador da habilidade vence e a partida termina imediatamente.                                                            |
| 164 | `game_result` é executada dentro de uma operação aninhada ou sequência                                      | A partida termina e nenhuma operação posterior, interna ou externa à operação aninhada, é executada.                                                             |
| 165 | Existem habilidades ou decisões pendentes quando `game_result` é resolvida                                  | A partida termina e as habilidades e decisões pendentes deixam de poder ser processadas.                                                                         |
| 166 | Ambos os jogadores satisfazem condições de derrota quando o processamento de derrota começa                 | Ambos perdem; não existe vencedor e o resultado não é classificado como empate.                                                                                  |
| 167 | O oponente possui zero cartas na Vida quando o dano de um ataque ao Líder é determinado                     | O jogador atacante vence imediatamente conforme a regra de batalha, sem depender de `game_result`.                                                               |
| 168 | Nenhum jogador consegue interromper um loop infinito                                                        | A partida termina em empate, sem vencedor ou perdedor, conforme a regra 11-1-1-1.                                                                                |
| 169 | Um jogador concede a partida                                                                                | A concessão é registrada pela API externa, o jogador perde imediatamente e nenhum efeito de carta pode forçá-la ou substituí-la.                                 |
| 170 | A partida já está encerrada e um jogador consulta `legalActions`                                            | Nenhuma ação legal é oferecida.                                                                                                                                  |
| 171 | A partida já está encerrada e um jogador tenta utilizar `apply`                                             | A ação é rejeitada.                                                                                                                                              |
| 172 | A partida termina por qualquer procedimento reconhecido                                                     | O estado terminal preserva o vencedor, os jogadores derrotados e o motivo do encerramento, permitindo distinguir derrota simultânea de empate por loop infinito. |

### 22. Prompt de tradução

O prompt utilizado para converter cartas em JSON deve impor as seguintes regras:

* Retornar somente JSON válido.

* Utilizar exclusivamente propriedades e operações definidas nesta especificação.

* Preservar identificador, nome, tipo, cores, atributos, custo, poder, Counter, Vida e traits impressos.

* Não traduzir nem modificar nomes próprios e identificadores.

* Separar habilidades de acordo com seus timings.

* Representar custos separadamente dos efeitos.

* Representar condições explicitamente.

* Identificar quem escolhe cada opção.

* Distinguir cartas reveladas de cartas movimentadas.

* Distinguir Counter impresso de Counter efetivo. Utilizar `mode: "SET"` quando o texto definir um valor absoluto de Counter e `mode: "ADD"` quando adicionar ou reduzir o Counter. Omitir `mode` somente quando se aplicar o comportamento padrão `ADD`.

* Utilizar `no_base_effect: true` em filtros que exijam cartas sem efeito base, considerando o texto de efeito impresso originalmente e não efeitos concedidos ou negados durante a partida.

* Utilizar `search.chooser` para declarar quem escolhe as cartas encontradas.

* Utilizar `search.reveal` para declarar quais cartas examinadas são reveladas.

* Utilizar `search.rest_order` para declarar quem determina a ordem das cartas não selecionadas.

* Utilizar `select_groups` quando o texto exigir seleções independentes com critérios diferentes e movimentação conjunta.

* Utilizar `order: "CHOOSER"` quando o texto permitir ao jogador escolher a ordem final das cartas movimentadas.

* Utilizar `filter` como alvo de restrições quando a restrição se aplicar a cartas que satisfaçam critérios, inclusive cartas que entrem posteriormente.

* Utilizar `has_ability` quando a seleção depender da existência de uma habilidade com determinado tipo ou timing. Para identificar cartas com `[Trigger]`, utilizar `kind: "triggered"` e `timing: "TRIGGER"`, nunca tratar `TRIGGER` como keyword.

* Utilizar `activate_ability.ref` exclusivamente quando a habilidade ativada pertencer à própria carta que contém a operação.

* Utilizar `activate_ability.source` e `activate_ability.ability` quando o texto instruir a ativação de uma habilidade pertencente a outra carta. `source` deve referenciar um binding previamente declarado que identifique no máximo uma instância de carta.

* Preencher `activate_ability.ability.kind` e `activate_ability.ability.timing` com os atributos da habilidade existente na carta referenciada. Utilizar `activate_ability.ability.id` somente quando necessário para desambiguar habilidades com o mesmo tipo e timing.

* Utilizar somente habilidades `triggered` ou `activated` como destino de `activate_ability` externa. Habilidades `static`, `replacement` e `deck_rule` não são ativáveis por essa operação.

* Não representar a ativação de uma habilidade externa como `play_card`. A ativação não significa jogar a carta referenciada nem pagar seu custo normal de jogo. Não adicionar um efeito `ON_PLAY` que não esteja expresso no texto original.

* Quando a seleção que produz o binding de `source` permitir zero resultados, representar a ausência de ativação sem inventar uma carta ou habilidade.

* Utilizar `has_ability` nos filtros de seleção quando o texto exigir que a carta selecionada possua determinada habilidade, por exemplo, uma habilidade `triggered` com `timing: "TRIGGER"`.

* Utilizar `forbid.by: "BATTLE"` quando uma restrição se aplicar especificamente a K.O. em batalha.

* Utilizar `optional: true` em habilidades `replacement` opcionais quando o texto permitir recusar a substituição.

* Utilizar `grant_permission` para permissões concedidas por efeitos e `permission` para permissões contínuas de habilidades estáticas.

* Utilizar somente valores declarados em `permission_action`; não tratar `$defs/action` como uma lista automaticamente permissível.

* Separar o ator (`actor`) dos alvos adicionais (`target_scope`). Para ações sem alvo, omitir `target_scope`; para `ATTACK_TARGET`, informá-lo obrigatoriamente.

* Utilizar referências ou bindings para instâncias já identificadas, `selector` para selecionar atores durante `grant_permission` e `actor_scope` para conjuntos dinâmicos de atores.

* Nunca utilizar `selector` em `permission` estática. Para uma habilidade estática que afete um conjunto variável, utilizar `actor_scope`.

* Tratar `actor_scope` e `target_scope` como critérios dinâmicos avaliados no momento da ação, não como escolhas ou bindings.

* Interpretar `SELF`, `OPPONENT` e `ANY` dos escopos em relação ao controlador da fonte da permissão.

* Não representar permissões de ação como concessão de keywords. `ATTACK` não equivale a `RUSH`, e `BLOCK` não equivale a `BLOCKER`.

* Não presumir que uma permissão anule proibições, restrições ou requisitos independentes das regras do jogo.

* Não criar operações, keywords ou timings.

* Não presumir comportamento que não esteja no texto ou nas regras oficiais.

* Marcar a carta como `unimplemented` quando não for possível representar integralmente seu texto.

* Não omitir habilidades para fazer o JSON passar pelo schema.

* Conferir todas as referências e bindings.

* Usar `dsl_version: "1.11"`.

* Utilizar `rules_version: "1.2.2"` para novas traduções baseadas na versão normativa atual do Comprehensive Rules.

* Utilizar `draw_up_to` quando o texto determinar a compra de até uma quantidade máxima de cartas, permitindo ao jogador encerrar a ação após cada compra individual. Utilizar `draw` para quantidades fixas.

* Utilizar `set_power_to_zero` quando o texto determinar a redução do poder do alvo pelo valor de seu poder atual no momento da ativação, respeitando a duração e a semântica definida nesta especificação.

* Utilizar `set_base_cost` quando o texto determinar um valor para o custo base atual. Diferenciar `base_cost`, `current_base_cost` e `cost`.

* Utilizar `BLOCKER_ACTIVATED` em `ON_EVENT` para observar uma ativação válida de Blocker. Informar obrigatoriamente `actor`, distinguindo o jogador que realizou a ação do proprietário da carta identificado por `owner`.

* Utilizar `ON_BLOCK` para a habilidade própria da carta efetivamente ativada como Blocker. Não utilizar esse timing como substituto de um evento global.

* Utilizar `game_result` somente quando o texto de uma carta determinar diretamente que um jogador vence ou perde a partida. Não utilizar essa operação para representar derrota normal, derrota simultânea, empate por loop infinito ou concessão.

* Utilizar `deck_rule.rule.max_in_deck` quando o texto estabelecer um limite máximo de cartas que satisfaçam determinado filtro durante a construção do deck. Utilizar `forbid_in_deck` para proibição e `unlimited_copies` somente para a exceção ao limite padrão de cópias.

* Não representar efeitos invalidados por meio de `may`, escolhas artificiais ou condições que não estejam no texto da carta. Um efeito totalmente invalidado não pode ser ativado, escolhido ou ter seus custos pagos.

* Aninhar em `if.then` todas as operações que dependam de uma cláusula condicional anterior. Preservar a distinção entre a condição `if` não satisfeita e uma operação `then` que não pôde ser executada.

* Distinguir o procedimento normal de ativação de `[Trigger]` durante dano na Vida de uma ativação externa realizada por `activate_ability`.

* Preservar a semântica especial de `[On K.O.]`: ativação enquanto a carta ainda está na área de Personagem, movimentação para a Lixeira após a ativação e resolução na Lixeira.

* Preservar o texto original em `source_text` quando disponível.

### 23. Versionamento e aprovação

Uma carta somente pode entrar no banco aprovado quando:

* Seu JSON passa pelo schema.

* Suas referências passam pela validação semântica.

* Seu texto estruturado corresponde ao texto oficial e às erratas.

* Seus custos e condições estão representados corretamente.

* Seus cenários de aceitação passam.

* Sua situação de implementação está correta.

Uma alteração no schema ou na semântica exige revalidação das cartas existentes.

A atualização de `dsl_version` não altera automaticamente `rules_version`. Cada carta deve preservar a versão das regras sob a qual foi efetivamente revisada e aprovada. Para migrar uma carta para a versão normativa 1.2.2, é necessário reavaliar seu texto, suas habilidades, suas condições, seus custos e seus efeitos conforme as regras atualizadas. Somente após essa revisão o campo `rules_version` deve ser alterado para `1.2.2`.

### 24. Limites

* A DSL não substitui as Comprehensive Rules.

* A engine não interpreta texto natural.

* A LLM não participa da partida.

* Não existem exceções específicas por ID de carta na engine.

* Recursos não representáveis exigem evolução da especificação.

* Toda carta precisa passar por validação estrutural, semântica e revisão.

* O schema valida a estrutura, não a correção das regras de jogo.

* Os exemplos são modelos de representação e precisam ser confrontados com o texto oficial antes de aprovação definitiva.

### 25. JSON Schema

O schema abaixo é parte normativa desta especificação. Um JSON de carta só é estruturalmente válido quando satisfaz este documento.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://fl-op-cl.example/schemas/one-piece-card-1.11.schema.json",
  "title": "One Piece TCG Card DSL 1.11",
  "type": "object",
  "properties": {
    "dsl_version": {
      "const": "1.11"
    },
    "rules_version": {
      "type": "string",
      "minLength": 1
    },
    "id": {
      "type": "string",
      "minLength": 1
    },
    "name": {
      "type": "string",
      "minLength": 1
    },
    "status": {
      "enum": ["implemented", "unimplemented"]
    },
    "card_type": {
      "enum": ["LEADER", "CHARACTER", "EVENT", "STAGE", "DON"]
    },
    "colors": {
      "type": "array",
      "items": {
        "enum": ["RED", "GREEN", "BLUE", "PURPLE", "BLACK", "YELLOW"]
      },
      "uniqueItems": true
    },
    "attributes": {
      "type": "array",
      "items": {
        "enum": ["SLASH", "STRIKE", "RANGED", "WISDOM", "SPECIAL", "UNKNOWN"]
      },
      "uniqueItems": true
    },
    "cost": {
      "type": ["integer", "null"],
      "minimum": 0
    },
    "power": {
      "type": ["integer", "null"]
    },
    "counter": {
      "type": ["integer", "null"]
    },
    "life": {
      "type": "integer",
      "minimum": 0
    },
    "traits": {
      "type": "array",
      "items": {
        "type": "string",
        "minLength": 1
      },
      "uniqueItems": true
    },
    "keywords": {
      "type": "array",
      "items": {
        "$ref": "#/$defs/keyword"
      },
      "uniqueItems": true
    },
    "abilities": {
      "type": "array",
      "items": {
        "$ref": "#/$defs/ability"
      }
    },
    "errata": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "rule": {"type": "string", "minLength": 1},
          "source": {"type": "string", "minLength": 1},
          "applies_to": {"type": "string", "minLength": 1}
        },
        "required": ["rule", "source"],
        "additionalProperties": false
      }
    },
    "source_text": {
      "type": "string"
    },
    "also_names": {
      "type": "array",
      "items": {
        "type": "string",
        "minLength": 1
      },
      "uniqueItems": true
    },
    "unsupported_reason": {
      "type": "string",
      "minLength": 1
    }
  },
  "required": [
    "dsl_version",
    "rules_version",
    "id",
    "name",
    "status",
    "card_type",
    "colors",
    "abilities"
  ],
  "allOf": [
    {
      "if": {
        "properties": {"card_type": {"const": "LEADER"}},
        "required": ["card_type"]
      },
      "then": {
        "required": ["life", "power"]
      },
      "else": {
        "not": {"required": ["life"]}
      }
    },
    {
      "if": {
        "properties": {"status": {"const": "unimplemented"}},
        "required": ["status"]
      },
      "then": {
        "required": ["unsupported_reason"],
        "properties": {
          "abilities": {"maxItems": 0}
        }
      },
      "else": {
        "not": {"required": ["unsupported_reason"]}
      }
    }
  ],
  "additionalProperties": false,
  "$defs": {
    "player": {
      "enum": ["SELF", "OPPONENT"]
    },
    "owner": {
      "enum": ["SELF", "OPPONENT", "ANY"]
    },
    "event_actor": {
      "enum": ["SELF", "OPPONENT", "ANY"]
    },
    "zone": {
      "enum": [
        "DECK",
        "HAND",
        "TRASH",
        "LIFE",
        "LEADER",
        "FIELD",
        "STAGE",
        "DON_DECK",
        "DON_COST",
        "BOARD"
      ]
    },
    "don_source": {
      "type": "object",
      "properties": {
        "zone": {"enum": ["DON_COST", "DON_DECK"]},
        "state": {"enum": ["ACTIVE", "RESTED", "ANY"]}
      },
      "required": ["zone", "state"],
      "additionalProperties": false
    },
    "source_zone": {
      "enum": [
        "LEADER",
        "FIELD",
        "STAGE",
        "HAND",
        "LIFE",
        "DECK",
        "TRASH"
      ]
    },
    "keyword": {
      "enum": [
        "RUSH",
        "RUSH_CHARACTER",
        "BLOCKER",
        "DOUBLE_ATTACK",
        "BANISH",
        "UNBLOCKABLE"
      ]
    },
    "timing": {
      "enum": [
        "START_OF_GAME",
        "ON_PLAY",
        "WHEN_ATTACKING",
        "ON_OPPONENT_ATTACK",
        "ON_YOUR_LEADER_ATTACK",
        "ON_YOUR_LEADER_ATTACKED",
        "BLOCK_STEP",
        "ON_BLOCK",
        "ON_K_O",
        "ON_LIFE_DAMAGE",
        "ON_DON_ATTACHED",
        "ON_REMOVED_FROM_FIELD",
        "ON_YOUR_ACTIVATES_EVENT",
        "ON_OPPONENT_ACTIVATES_EVENT",
        "START_OF_YOUR_TURN",
        "END_OF_YOUR_TURN",
        "END_OF_OPPONENT_TURN",
        "MAIN",
        "COUNTER",
        "TRIGGER",
        "ON_EVENT"
      ]
    },
    "duration": {
      "enum": [
        "THIS_BATTLE",
        "THIS_TURN",
        "UNTIL_YOUR_NEXT_TURN",
        "UNTIL_OPPONENT_NEXT_TURN",
        "UNTIL_OPPONENT_NEXT_REFRESH",
        "UNTIL_OPPONENT_NEXT_END_PHASE",
        "UNTIL_YOUR_NEXT_REFRESH",
        "PERMANENT",
        "WHILE"
      ]
    },
    "comparison": {
      "enum": ["eq", "ne", "lt", "le", "gt", "ge"]
    },
    "expr": {
      "anyOf": [
        {"type": "integer"},
        {
          "type": "object",
          "properties": {
            "ref": {"type": "string", "minLength": 1}
          },
          "required": ["ref"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "count": {"$ref": "#/$defs/selector"}
          },
          "required": ["count"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "don_on_field": {"$ref": "#/$defs/player"}
          },
          "required": ["don_on_field"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "don_attached": {"type": "string", "minLength": 1}
          },
          "required": ["don_attached"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "add": {
              "type": "array",
              "items": {"$ref": "#/$defs/expr"},
              "minItems": 2
            }
          },
          "required": ["add"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "sub": {
              "type": "array",
              "items": {"$ref": "#/$defs/expr"},
              "minItems": 2,
              "maxItems": 2
            }
          },
          "required": ["sub"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "mul": {
              "type": "array",
              "items": {"$ref": "#/$defs/expr"},
              "minItems": 2
            }
          },
          "required": ["mul"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "div": {
              "type": "array",
              "items": {"$ref": "#/$defs/expr"},
              "minItems": 2,
              "maxItems": 2
            }
          },
          "required": ["div"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "min": {
              "type": "array",
              "items": {"$ref": "#/$defs/expr"},
              "minItems": 2
            }
          },
          "required": ["min"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "max": {
              "type": "array",
              "items": {"$ref": "#/$defs/expr"},
              "minItems": 2
            }
          },
          "required": ["max"],
          "additionalProperties": false
        }
      ]
    },
    "count_spec": {
      "oneOf": [
        {
          "type": "object",
          "properties": {
            "exactly": {"type": "integer", "minimum": 0}
          },
          "required": ["exactly"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "up_to": {"type": "integer", "minimum": 0}
          },
          "required": ["up_to"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "at_least": {"type": "integer", "minimum": 0}
          },
          "required": ["at_least"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "all": {"const": true}
          },
          "required": ["all"],
          "additionalProperties": false
        }
      ]
    },
    "numeric_filter": {
      "type": "object",
      "properties": {
        "cmp": {"$ref": "#/$defs/comparison"},
        "value": {"$ref": "#/$defs/expr"}
      },
      "required": ["cmp", "value"],
      "additionalProperties": false
    },
    "filter": {
      "anyOf": [
        {
          "type": "object",
          "properties": {
            "all": {
              "type": "array",
              "items": {"$ref": "#/$defs/filter"},
              "minItems": 1
            }
          },
          "required": ["all"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "any": {
              "type": "array",
              "items": {"$ref": "#/$defs/filter"},
              "minItems": 1
            }
          },
          "required": ["any"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "not": {"$ref": "#/$defs/filter"}
          },
          "required": ["not"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "card_type": {
              "enum": ["LEADER", "CHARACTER", "EVENT", "STAGE", "DON"]
            }
          },
          "required": ["card_type"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "name": {"type": "string", "minLength": 1}
          },
          "required": ["name"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "traits": {
              "type": "string",
              "minLength": 1
            }
          },
          "required": ["traits"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "trait_contains": {
              "type": "string",
              "minLength": 1
            }
          },
          "required": ["trait_contains"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "name_contains": {"type": "string", "minLength": 1}
          },
          "required": ["name_contains"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "colors": {
              "type": "array",
              "items": {
                "enum": ["RED", "GREEN", "BLUE", "PURPLE", "BLACK", "YELLOW"]
              },
              "minItems": 1,
              "uniqueItems": true
            }
          },
          "required": ["colors"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "attributes": {
              "type": "array",
              "items": {
                "enum": ["SLASH", "STRIKE", "RANGED", "WISDOM", "SPECIAL", "UNKNOWN"]
              },
              "minItems": 1,
              "uniqueItems": true
            }
          },
          "required": ["attributes"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "keyword": {"$ref": "#/$defs/keyword"}
          },
          "required": ["keyword"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "has_ability": {
              "type": "object",
              "properties": {
                "kind": {
                  "enum": [
                    "triggered",
                    "activated",
                    "static",
                    "replacement",
                    "deck_rule"
                  ]
                },
                "timing": {
                  "$ref": "#/$defs/timing"
                },
                "effective": {"type": "boolean"}
              },
              "minProperties": 1,
              "anyOf": [
                {"required": ["kind"]},
                {"required": ["timing"]}
              ],
              "additionalProperties": false
            }
          },
          "required": ["has_ability"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "is_self": {"const": true}
          },
          "required": ["is_self"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "is_rested": {"type": "boolean"}
          },
          "required": ["is_rested"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "is_attacking": {"type": "boolean"}
          },
          "required": ["is_attacking"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "is_face_up": {"type": "boolean"}
          },
          "required": ["is_face_up"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "has_attached_don": {"type": "boolean"}
          },
          "required": ["has_attached_don"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "don_attached": {"$ref": "#/$defs/numeric_filter"}
          },
          "required": ["don_attached"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "played_this_turn": {"type": "boolean"}
          },
          "required": ["played_this_turn"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "is": {
              "type": "object",
              "properties": {
                "ref": {"type": "string", "minLength": 1},
                "property": {"type": "string", "minLength": 1},
                "value": {}
              },
              "required": ["ref", "property", "value"],
              "additionalProperties": false
            }
          },
          "required": ["is"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "cost": {"$ref": "#/$defs/numeric_filter"}
          },
          "required": ["cost"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "base_cost": {"$ref": "#/$defs/numeric_filter"}
          },
          "required": ["base_cost"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "current_base_cost": {"$ref": "#/$defs/numeric_filter"}
          },
          "required": ["current_base_cost"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "power": {"$ref": "#/$defs/numeric_filter"}
          },
          "required": ["power"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "base_power": {"$ref": "#/$defs/numeric_filter"}
          },
          "required": ["base_power"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "current_base_power": {"$ref": "#/$defs/numeric_filter"}
          },
          "required": ["current_base_power"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "counter": {"$ref": "#/$defs/numeric_filter"}
          },
          "required": ["counter"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "no_base_effect": {"const": true}
          },
          "required": ["no_base_effect"],
          "additionalProperties": false
        }
      ]
    },
    "selector": {
      "type": "object",
      "properties": {
        "zone": {
          "oneOf": [
            {"$ref": "#/$defs/zone"},
            {
              "type": "array",
              "items": {"$ref": "#/$defs/zone"},
              "minItems": 1,
              "uniqueItems": true
            }
          ]
        },
        "owner": {"$ref": "#/$defs/owner"},
        "filter": {"$ref": "#/$defs/filter"},
        "count": {"$ref": "#/$defs/count_spec"},
        "chooser": {"enum": ["SELF", "OPPONENT", "RANDOM"]},
        "distinct": {"enum": ["name", "id"]},
        "total": {
          "type": "object",
          "properties": {
            "field": {
              "enum": ["cost", "base_cost", "current_base_cost", "power", "base_power", "current_base_power"]
            },
            "operator": {"$ref": "#/$defs/comparison"},
            "value": {"$ref": "#/$defs/expr"}
          },
          "required": ["field", "operator", "value"],
          "additionalProperties": false
        },
        "bind": {"type": "string", "minLength": 1},
        "bind_count": {"type": "string", "minLength": 1},
        "from": {"enum": ["TOP", "BOTTOM"]}
      },
      "required": ["zone", "owner", "count"],
      "additionalProperties": false
    },
    "card_scope": {
      "type": "object",
      "properties": {
        "zone": {
          "oneOf": [
            {"$ref": "#/$defs/zone"},
            {
              "type": "array",
              "items": {"$ref": "#/$defs/zone"},
              "minItems": 1,
              "uniqueItems": true
            }
          ]
        },
        "owner": {"$ref": "#/$defs/owner"},
        "filter": {"$ref": "#/$defs/filter"}
      },
      "required": ["zone", "owner"],
      "additionalProperties": false
    },
    "actor_scope": {
      "$ref": "#/$defs/card_scope"
    },
    "target_scope": {
      "$ref": "#/$defs/card_scope"
    },
    "permission_actor": {
      "anyOf": [
        {
          "type": "string",
          "minLength": 1
        },
        {"$ref": "#/$defs/selector"},
        {"$ref": "#/$defs/actor_scope"}
      ]
    },
    "static_permission_actor": {
      "anyOf": [
        {"const": "$self"},
        {"$ref": "#/$defs/actor_scope"}
      ]
    },
    "permission_action": {
      "enum": ["ATTACK", "ATTACK_TARGET", "BLOCK"]
    },
    "cond": {
      "anyOf": [
        {
          "type": "object",
          "properties": {
            "all": {
              "type": "array",
              "items": {"$ref": "#/$defs/cond"},
              "minItems": 1
            }
          },
          "required": ["all"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "any": {
              "type": "array",
              "items": {"$ref": "#/$defs/cond"},
              "minItems": 1
            }
          },
          "required": ["any"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "not": {"$ref": "#/$defs/cond"}
          },
          "required": ["not"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "cmp": {
              "type": "object",
              "properties": {
                "left": {"$ref": "#/$defs/expr"},
                "operator": {"$ref": "#/$defs/comparison"},
                "right": {"$ref": "#/$defs/expr"}
              },
              "required": ["left", "operator", "right"],
              "additionalProperties": false
            }
          },
          "required": ["cmp"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "exists": {"$ref": "#/$defs/selector"}
          },
          "required": ["exists"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "is_turn_of": {"$ref": "#/$defs/player"}
          },
          "required": ["is_turn_of"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "has_keyword": {
              "type": "object",
              "properties": {
                "ref": {"type": "string", "minLength": 1},
                "keyword": {"$ref": "#/$defs/keyword"}
              },
              "required": ["ref", "keyword"],
              "additionalProperties": false
            }
          },
          "required": ["has_keyword"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "has_trait": {
              "type": "object",
              "properties": {
                "ref": {"type": "string", "minLength": 1},
                "trait": {"type": "string", "minLength": 1}
              },
              "required": ["ref", "trait"],
              "additionalProperties": false
            }
          },
          "required": ["has_trait"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "in_zone": {
              "type": "object",
              "properties": {
                "ref": {"type": "string", "minLength": 1},
                "zone": {"$ref": "#/$defs/zone"}
              },
              "required": ["ref", "zone"],
              "additionalProperties": false
            }
          },
          "required": ["in_zone"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "is_attacking": {"type": "string", "minLength": 1}
          },
          "required": ["is_attacking"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "is_rested": {"type": "string", "minLength": 1}
          },
          "required": ["is_rested"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "flag": {"type": "string", "minLength": 1}
          },
          "required": ["flag"],
          "additionalProperties": false
        }
      ]
    },
    "cost": {
      "anyOf": [
        {
          "type": "object",
          "properties": {"op": {"const": "rest_self"}},
          "required": ["op"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {"op": {"const": "trash_self"}},
          "required": ["op"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "ko"},
            "select": {"$ref": "#/$defs/selector"}
          },
          "required": ["op", "select"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "pay_don"},
            "count": {"type": "integer", "minimum": 0}
          },
          "required": ["op", "count"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "return_don"},
            "count": {"type": "integer", "minimum": 0},
            "to": {"enum": ["DON_DECK", "DON_COST"]},
            "select": {"$ref": "#/$defs/selector"}
          },
          "required": ["op", "count", "to"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "trash"},
            "select": {"$ref": "#/$defs/selector"}
          },
          "required": ["op", "select"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "return_to_hand"},
            "select": {"$ref": "#/$defs/selector"}
          },
          "required": ["op", "select"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "rest"},
            "select": {"$ref": "#/$defs/selector"}
          },
          "required": ["op", "select"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "trash_life"},
            "count": {"type": "integer", "minimum": 0}
          },
          "required": ["op", "count"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "life_to_hand"},
            "count": {"type": "integer", "minimum": 0}
          },
          "required": ["op", "count"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "place_on_deck"},
            "select": {"$ref": "#/$defs/selector"},
            "position": {"enum": ["TOP", "BOTTOM"]}
          },
          "required": ["op", "select", "position"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "one_of"},
            "options": {
              "type": "array",
              "items": {"$ref": "#/$defs/cost"},
              "minItems": 2
            }
          },
          "required": ["op", "options"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "reveal"},
            "select": {"$ref": "#/$defs/selector"}
          },
          "required": ["op", "select"],
          "additionalProperties": false
        }
      ]
    },
    "effect": {
      "anyOf": [
        {
          "type": "object",
          "properties": {
            "op": {"const": "sequence"},
            "steps": {
              "type": "array",
              "items": {"$ref": "#/$defs/effect"},
              "minItems": 1
            }
          },
          "required": ["op", "steps"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "if"},
            "cond": {"$ref": "#/$defs/cond"},
            "then": {"$ref": "#/$defs/effect"},
            "else": {"$ref": "#/$defs/effect"}
          },
          "required": ["op", "cond", "then"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "may"},
            "effect": {"$ref": "#/$defs/effect"}
          },
          "required": ["op", "effect"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "choose"},
            "chooser": {"enum": ["SELF", "OPPONENT"]},
            "options": {
              "type": "array",
              "items": {
                "type": "object",
                "properties": {
                  "label": {"type": "string", "minLength": 1},
                  "effect": {"$ref": "#/$defs/effect"}
                },
                "required": ["label", "effect"],
                "additionalProperties": false
              },
              "minItems": 2
            }
          },
          "required": ["op", "chooser", "options"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "for_each"},
            "ref": {"type": "string", "minLength": 1},
            "effect": {"$ref": "#/$defs/effect"}
          },
          "required": ["op", "ref", "effect"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "repeat"},
            "count": {"$ref": "#/$defs/expr"},
            "effect": {"$ref": "#/$defs/effect"}
          },
          "required": ["op", "count", "effect"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "optional_cost"},
            "cost": {
              "type": "array",
              "items": {"$ref": "#/$defs/cost"},
              "minItems": 1
            },
            "effect": {"$ref": "#/$defs/effect"}
          },
          "required": ["op", "cost", "effect"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "activate_ability"},
            "ref": {"type": "string", "minLength": 1}
          },
          "required": ["op", "ref"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "activate_ability"},
            "source": {"type": "string", "minLength": 1},
            "ability": {
              "type": "object",
              "properties": {
                "id": {"type": "string", "minLength": 1},
                "kind": {"enum": ["triggered", "activated"]},
                "timing": {"$ref": "#/$defs/timing"}
              },
              "required": ["kind", "timing"],
              "additionalProperties": false
            }
          },
          "required": ["op", "source", "ability"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "delayed"},
            "until": {"type": "string", "minLength": 1},
            "effect": {"$ref": "#/$defs/effect"}
          },
          "required": ["op", "until", "effect"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "move"},
            "select": {"$ref": "#/$defs/selector"},
            "to": {"$ref": "#/$defs/zone"}
          },
          "required": ["op", "select", "to"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "trash"},
            "select": {"$ref": "#/$defs/selector"}
          },
          "required": ["op", "select"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "return_to_hand"},
            "select": {"$ref": "#/$defs/selector"}
          },
          "required": ["op", "select"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "place_on_deck"},
            "properties": {
              "select": {"$ref": "#/$defs/selector"},
              "select_groups": {
                "type": "array",
                "items": {"$ref": "#/$defs/selector"},
                "minItems": 1
              },
              "position": {"enum": ["TOP", "BOTTOM"]},
              "order": {"enum": ["RULES", "CHOOSER"]}
            },
            "required": ["op", "position"],
            "allOf": [
              {
                "oneOf": [
                  {"required": ["select"]},
                  {"required": ["select_groups"]}
                ]
              }
            ],
            "additionalProperties": false
          }
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "add_to_life"},
            "select": {"$ref": "#/$defs/selector"},
            "position": {"enum": ["TOP", "BOTTOM"]}
          },
          "required": ["op", "select", "position"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "draw"},
            "player": {"$ref": "#/$defs/player"},
            "count": {"$ref": "#/$defs/expr"}
          },
          "required": ["op", "player", "count"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "draw_up_to"},
            "player": {"$ref": "#/$defs/player"},
            "count": {"$ref": "#/$defs/expr"}
          },
          "required": ["op", "player", "count"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "mill"},
            "player": {"$ref": "#/$defs/player"},
            "count": {"$ref": "#/$defs/expr"}
          },
          "required": ["op", "player", "count"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "play_card"},
            "select": {"$ref": "#/$defs/selector"},
            "pay_cost": {"type": "boolean"},
            "rested": {"type": "boolean"}
          },
          "required": ["op", "select", "pay_cost"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "look"},
            "player": {"$ref": "#/$defs/player"},
            "zone": {"$ref": "#/$defs/zone"},
            "count": {"$ref": "#/$defs/expr"},
            "bind": {"type": "string", "minLength": 1}
          },
          "required": ["op", "player", "zone", "count", "bind"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "reveal"},
            "select": {"$ref": "#/$defs/selector"},
            "bind": {"type": "string", "minLength": 1}
          },
          "required": ["op", "select"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "search"},
            "player": {"$ref": "#/$defs/player"},
            "zone": {"$ref": "#/$defs/zone"},
            "count": {"$ref": "#/$defs/expr"},
            "filter": {"$ref": "#/$defs/filter"},
            "take": {"$ref": "#/$defs/count_spec"},
            "to": {"$ref": "#/$defs/zone"},
            "rest_to": {"enum": ["DECK_BOTTOM", "DECK_TOP", "TRASH"]},
            "chooser": {"$ref": "#/$defs/player"},
            "reveal": {"enum": ["NONE", "TAKEN", "ALL"]},
            "rest_order": {"enum": ["RULES", "CHOOSER"]}
          },
          "required": ["op", "player", "zone", "count", "take", "to", "rest_to"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "shuffle"},
            "player": {"$ref": "#/$defs/player"},
            "zone": {"$ref": "#/$defs/zone"}
          },
          "required": ["op", "player", "zone"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "reorder"},
            "ref": {"type": "string", "minLength": 1},
            "destination": {"enum": ["DECK_TOP", "DECK_BOTTOM"]},
            "chooser": {"enum": ["SELF", "OPPONENT"]}
          },
          "required": ["op", "ref", "destination", "chooser"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "rest"},
            "select": {"$ref": "#/$defs/selector"}
          },
          "required": ["op", "select"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "activate"},
            "select": {"$ref": "#/$defs/selector"}
          },
          "required": ["op", "select"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "set_flag"},
            "target": {"type": "string", "minLength": 1},
            "flag": {"type": "string", "minLength": 1},
            "value": {}
          },
          "required": ["op", "target", "flag", "value"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "give_don"},
            "from": {"$ref": "#/$defs/don_source"},
            "select": {"$ref": "#/$defs/selector"},
            "count": {"type": "integer", "minimum": 1}
          },
          "required": ["op", "select", "count"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "add_don"},
            "player": {"$ref": "#/$defs/player"},
            "count": {"type": "integer", "minimum": 1},
            "state": {"enum": ["ACTIVE", "RESTED"]}
          },
          "required": ["op", "player", "count"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "return_don"},
            "player": {"$ref": "#/$defs/player"},
            "count": {"type": "integer", "minimum": 1},
            "to": {"enum": ["DON_DECK", "DON_COST"]}
          },
          "required": ["op", "player", "count", "to"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "modify_power"},
            "select": {"$ref": "#/$defs/selector"},
            "amount": {"$ref": "#/$defs/expr"},
            "duration": {"$ref": "#/$defs/duration"}
          },
          "required": ["op", "select", "amount", "duration"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "set_power_to_zero"},
            "select": {"$ref": "#/$defs/selector"},
            "duration": {"$ref": "#/$defs/duration"}
          },
          "required": ["op", "select", "duration"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "modify_cost"},
            "select": {"$ref": "#/$defs/selector"},
            "amount": {"$ref": "#/$defs/expr"},
            "duration": {"$ref": "#/$defs/duration"}
          },
          "required": ["op", "select", "amount", "duration"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "set_base_power"},
            "select": {"$ref": "#/$defs/selector"},
            "value": {"$ref": "#/$defs/expr"},
            "duration": {"$ref": "#/$defs/duration"}
          },
          "required": ["op", "select", "value", "duration"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "set_base_cost"},
            "select": {"$ref": "#/$defs/selector"},
            "value": {"$ref": "#/$defs/expr"},
            "duration": {"$ref": "#/$defs/duration"}
          },
          "required": ["op", "select", "value", "duration"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "grant_keyword"},
            "select": {"$ref": "#/$defs/selector"},
            "keyword": {"$ref": "#/$defs/keyword"},
            "duration": {"$ref": "#/$defs/duration"}
          },
          "required": ["op", "select", "keyword", "duration"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "grant_permission"},
            "action": {"$ref": "#/$defs/permission_action"},
            "actor": {"$ref": "#/$defs/permission_actor"},
            "target_scope": {"$ref": "#/$defs/target_scope"},
            "duration": {"$ref": "#/$defs/duration"}
          },
          "required": ["op", "action", "actor", "duration"],
          "allOf": [
            {
              "if": {
                "properties": {"action": {"const": "ATTACK_TARGET"}},
                "required": ["action"]
              },
              "then": {"required": ["target_scope"]},
              "else": {"not": {"required": ["target_scope"]}}
            }
          ],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "forbid"},
            "action": {"$ref": "#/$defs/action"},
            "player": {"$ref": "#/$defs/player"},
            "target": {
              "anyOf": [
                {"$ref": "#/$defs/selector"},
                {"$ref": "#/$defs/filter"}
              ]
            },
            "by": {
              "enum": ["OPPONENT_EFFECT", "BATTLE"]
            },
            "duration": {"$ref": "#/$defs/duration"}
          },
          "required": ["op", "action", "player", "target", "duration"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "negate_effects"},
            "select": {"$ref": "#/$defs/selector"},
            "duration": {"$ref": "#/$defs/duration"}
          },
          "required": ["op", "select", "duration"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "negate_timing"},
            "player": {"$ref": "#/$defs/player"},
            "timing": {"$ref": "#/$defs/timing"},
            "duration": {"$ref": "#/$defs/duration"}
          },
          "required": ["op", "player", "timing", "duration"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "ko"},
            "select": {"$ref": "#/$defs/selector"}
          },
          "required": ["op", "select"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "deal_damage"},
            "player": {"$ref": "#/$defs/player"},
            "count": {"$ref": "#/$defs/expr"}
          },
          "required": ["op", "player", "count"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "change_attack_target"},
            "select": {"$ref": "#/$defs/selector"}
          },
          "required": ["op", "select"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "op": {"const": "end_battle"}
          },
          "required": ["op"],
          "additionalProperties": false
        }
      ]
        {
          "type": "object",
          "properties": {
            "op": {"const": "game_result"},
            "player": {"$ref": "#/$defs/player"},
            "result": {"enum": ["WIN", "LOSE"]}
          },
          "required": ["op", "player", "result"],
          "additionalProperties": false
        },
    },
    "action": {
      "enum": [
        "ATTACK",
        "ATTACK_TARGET",
        "BLOCK",
        "PLAY",
        "BECOME_ACTIVE",
        "BECOME_RESTED",
        "ACTIVATE",
        "BE_REMOVED",
        "BE_KOED"
      ]
    },
    "modifier": {
      "anyOf": [
        {
          "type": "object",
          "properties": {
            "type": {"const": "power"},
            "target": {
              "anyOf": [
                {"const": "$self"},
                {"$ref": "#/$defs/selector"}
              ]
            },
            "amount": {"$ref": "#/$defs/expr"}
          },
          "required": ["type", "target", "amount"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "type": {"const": "cost"},
            "target": {
              "anyOf": [
                {"const": "$self"},
                {"$ref": "#/$defs/selector"}
              ]
            },
            "amount": {"$ref": "#/$defs/expr"}
          },
          "required": ["type", "target", "amount"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "type": {"const": "set_base_power"},
            "target": {
              "anyOf": [
                {"const": "$self"},
                {"$ref": "#/$defs/selector"}
              ]
            },
            "value": {"$ref": "#/$defs/expr"}
          },
          "required": ["type", "target", "value"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "type": {"const": "set_base_cost"},
            "target": {
              "anyOf": [
                {"const": "$self"},
                {"$ref": "#/$defs/selector"}
              ]
            },
            "value": {"$ref": "#/$defs/expr"}
          },
          "required": ["type", "target", "value"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "type": {"const": "keyword"},
            "target": {
              "anyOf": [
                {"const": "$self"},
                {"$ref": "#/$defs/selector"}
              ]
            },
            "keyword": {"$ref": "#/$defs/keyword"}
          },
          "required": ["type", "target", "keyword"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "type": {"const": "permission"},
            "action": {"$ref": "#/$defs/permission_action"},
            "actor": {"$ref": "#/$defs/static_permission_actor"},
            "target_scope": {"$ref": "#/$defs/target_scope"}
          },
          "required": ["type", "action", "actor"],
          "allOf": [
            {
              "if": {
                "properties": {"action": {"const": "ATTACK_TARGET"}},
                "required": ["action"]
              },
              "then": {"required": ["target_scope"]},
              "else": {"not": {"required": ["target_scope"]}}
            }
          ],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "type": {"const": "restriction"},
            "target": {
              "anyOf": [
                {"const": "$self"},
                {"$ref": "#/$defs/selector"},
                {"$ref": "#/$defs/filter"}
              ]
            },
            "action": {"$ref": "#/$defs/action"},
            "player": {"$ref": "#/$defs/player"},
            "by": {"enum": ["OPPONENT_EFFECT", "BATTLE"]}
          },
          "required": ["type", "target", "action", "player"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "type": {"const": "negate"},
            "target": {
              "anyOf": [
                {"const": "$self"},
                {"$ref": "#/$defs/selector"}
              ]
            }
          },
          "required": ["type", "target"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "type": {"const": "counter"},
            "mode": {
              "enum": ["ADD", "SET"],
              "default": "ADD"
            },
            "target": {
              "anyOf": [
                {"const": "$self"},
                {"$ref": "#/$defs/selector"}
              ]
            },
            "amount": {"$ref": "#/$defs/expr"}
          },
          "required": ["type", "target", "amount"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "type": {"const": "negate_timing"},
            "player": {"$ref": "#/$defs/player"},
            "timing": {"$ref": "#/$defs/timing"}
          },
          "required": ["type", "player", "timing"],
          "additionalProperties": false
        }
      ]
    },
    "event": {
      "type": "object",
      "properties": {
        "type": {
          "enum": [
            "KO",
            "REMOVED",
            "PLAYED",
            "TRASHED_FROM_HAND",
            "EVENT_ACTIVATED",
            "DAMAGE_TAKEN",
            "LIFE_COUNT_CHANGED",
            "DON_RETURNED_TO_DECK",
            "BLOCKER_ACTIVATED"
          ]
        },
        "owner": {"$ref": "#/$defs/owner"},
        "actor": {"$ref": "#/$defs/event_actor"},
        "filter": {"$ref": "#/$defs/filter"},
        "from": {"$ref": "#/$defs/zone"},
        "cause": {
          "enum": [
            "ANY",
            "OPPONENT_EFFECT",
            "EFFECT",
            "BATTLE"
          ]
        },
        "source": {"$ref": "#/$defs/filter"},
        "count": {"$ref": "#/$defs/numeric_filter"}
      },
      "required": ["type", "owner"],
      "allOf": [
        {
          "if": {
            "properties": {"type": {"const": "BLOCKER_ACTIVATED"}},
            "required": ["type"]
          },
          "then": {"required": ["actor"]},
          "else": {"not": {"required": ["actor"]}}
        }
      ],
      "additionalProperties": false
    },
    "ability": {
      "anyOf": [
        {
          "type": "object",
          "properties": {
            "id": {"type": "string", "minLength": 1},
            "condition": {"$ref": "#/$defs/cond"},
            "cost": {
              "type": "array",
              "items": {"$ref": "#/$defs/cost"},
              "minItems": 1
            },
            "optional": {"type": "boolean"},
            "once_per_turn": {"type": "boolean"},
            "once_per_turn_key": {"type": "string", "minLength": 1},
            "don_requirement": {"type": "integer", "minimum": 1},
            "kind": {"const": "triggered"},
            "timing": {"$ref": "#/$defs/timing"},
            "effect": {"$ref": "#/$defs/effect"},
            "event": {"$ref": "#/$defs/event"}
          },
          "required": ["kind", "timing", "effect"],
          "additionalProperties": false,
          "allOf": [
            {
              "if": {
                "properties": {"timing": {"const": "ON_EVENT"}},
                "required": ["timing"]
              },
              "then": {"required": ["event"]}
            },
            {
              "if": {
                "not": {
                  "properties": {"timing": {"const": "ON_EVENT"}},
                  "required": ["timing"]
                }
              },
              "then": {"not": {"required": ["event"]}}
            },
            {
              "if": {"required": ["once_per_turn_key"]},
              "then": {
                "properties": {"once_per_turn": {"const": true}},
                "required": ["once_per_turn"]
              }
            }
          ]
        },
        {
          "type": "object",
          "properties": {
            "id": {"type": "string", "minLength": 1},
            "condition": {"$ref": "#/$defs/cond"},
            "cost": {
              "type": "array",
              "items": {"$ref": "#/$defs/cost"},
              "minItems": 1
            },
            "optional": {"type": "boolean"},
            "once_per_turn": {"type": "boolean"},
            "once_per_turn_key": {"type": "string", "minLength": 1},
            "don_requirement": {"type": "integer", "minimum": 1},
            "kind": {"const": "activated"},
            "timing": {"$ref": "#/$defs/timing"},
            "effect": {"$ref": "#/$defs/effect"}
          },
          "required": ["kind", "timing", "effect"],
          "additionalProperties": false,
          "allOf": [
            {
              "if": {"required": ["once_per_turn_key"]},
              "then": {
                "properties": {"once_per_turn": {"const": true}},
                "required": ["once_per_turn"]
              }
            }
          ]
        },
        {
          "type": "object",
          "properties": {
            "kind": {"const": "static"},
            "id": {"type": "string", "minLength": 1},
            "active_zones": {
              "type": "array",
              "items": {"$ref": "#/$defs/source_zone"},
              "minItems": 1,
              "uniqueItems": true
            },
            "condition": {"$ref": "#/$defs/cond"},
            "modifiers": {
              "type": "array",
              "items": {"$ref": "#/$defs/modifier"},
              "minItems": 1
            }
          },
          "required": ["kind", "modifiers"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "id": {"type": "string", "minLength": 1},
            "condition": {"$ref": "#/$defs/cond"},
            "cost": {
              "type": "array",
              "items": {"$ref": "#/$defs/cost"},
              "minItems": 1
            },
            "optional": {"type": "boolean"},
            "once_per_turn": {"type": "boolean"},
            "once_per_turn_key": {"type": "string", "minLength": 1},
            "don_requirement": {"type": "integer", "minimum": 1},
            "kind": {"const": "replacement"},
            "active_zones": {
              "type": "array",
              "items": {"$ref": "#/$defs/source_zone"},
              "minItems": 1,
              "uniqueItems": true
            },
            "replaces": {
              "type": "object",
              "properties": {
                "event": {"enum": ["KO", "REMOVED"]},
                "owner": {"$ref": "#/$defs/owner"},
                "cause": {
                  "enum": [
                    "ANY",
                    "OPPONENT_EFFECT",
                    "EFFECT",
                    "BATTLE"
                  ]
                },
                "filter": {"$ref": "#/$defs/filter"},
                "from": {"$ref": "#/$defs/zone"}
              },
              "required": ["event", "owner", "cause"],
              "additionalProperties": false
            },
            "with": {
              "anyOf": [
                {"$ref": "#/$defs/effect"},
                {"const": null}
              ]
            }
          },
          "required": ["kind", "replaces", "with"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "properties": {
            "kind": {"const": "deck_rule"},
            "id": {"type": "string", "minLength": 1},
            "rule": {
              "anyOf": [
                {
                  "type": "object",
                  "properties": {
                    "forbid_in_deck": {"$ref": "#/$defs/filter"}
                  },
                  "required": ["forbid_in_deck"],
                  "additionalProperties": false
                },
                {
                  "type": "object",
                  "properties": {
                    "unlimited_copies": {"const": true}
                  },
                  "required": ["unlimited_copies"],
                  "additionalProperties": false
                },
                {
                  "type": "object",
                  "properties": {
                    "max_in_deck": {
                      "type": "object",
                      "properties": {
                        "filter": {"$ref": "#/$defs/filter"},
                        "count": {"type": "integer", "minimum": 0}
                      },
                      "required": ["filter", "count"],
                      "additionalProperties": false
                    }
                  },
                  "required": ["max_in_deck"],
                  "additionalProperties": false
                }
              ]
            }
          },
          "required": ["kind", "rule"],
          "additionalProperties": false
        }
      ]
    }
  }
}
```
