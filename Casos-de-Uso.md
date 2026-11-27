# Casos de Uso — Ciclo Azul (ODS 6)

> Modelagem de casos de uso para a disciplina de Análise e Projeto de Sistemas (UFMT).
> Última atualização: 06/11/2026.

O Ciclo Azul tem **19 casos de uso**, organizados em 4 pacotes, que cobrem os 10 requisitos funcionais (R01–R10). O diagrama atende aos mínimos da atividade com folga: são 2 generalizações (uma de atores e outra de casos de uso), 1 «include» e 2 «extend».

Os requisitos têm precedência sobre o código. Cada associação ator–caso de uso segue o perfil que o requisito indica; o que existia só no código ficou fora do diagrama e virou pendência (veja o fim da página).

## Páginas

| Página | Conteúdo |
| --- | --- |
| [Diagrama de Casos de Uso](Diagramas-de-Caso-de-Uso) | Roteiro para desenhar, associações, relações e código PlantUML |
| [Pacote Acesso](UC-Acesso) | UC01–UC02 |
| [Pacote Monitoramento de Água](UC-Monitoramento-de-Agua) | UC03–UC10 |
| [Pacote Resíduos](UC-Residuos) | UC11–UC17 |
| [Pacote Conformidade e Indicadores](UC-Conformidade-e-Indicadores) | UC18–UC19 |
| [Diagrama de Classes](Diagrama-de-Classes) | Modelo conceitual: classes, associações, tipos e código PlantUML |
| [Diagrama de Estados](Diagrama-de-Estados) | Estados e transições do atributo `status` de `LoteResiduo`, com código PlantUML |

## Fontes consideradas

- **PRD:** requisitos R01–R10, RNF01–03, regras de negócio RN01–RN05 e perfis.
- **Histórias de usuário:** HU01–HU10 e seus cenários de aceitação.
- **Repositório:** o código da `main` (d87fcf3) e a matriz de permissões do frontend (`frontend/src/core/auth/permissions.ts`). Servem para a coluna "Situação no repo", não para decidir quem executa cada caso de uso.
- **Issues:** números reconstruídos a partir das referências no repositório (`docs/migracao-frontend.md`, commits e PRs).
- **Material da disciplina:** as páginas [Casos de Uso](https://sites.google.com/ic.ufmt.br/aps/temas/casosdeuso), [Diagramas de Casos de Uso](https://sites.google.com/ic.ufmt.br/aps/temas/casosdeuso/dcasosdeuso) e [Descrição de Casos de Uso](https://sites.google.com/ic.ufmt.br/aps/temas/casosdeuso/tdcasosdeuso). As descrições seguem o template desta última.

## Atores

São 8 atores: os 4 perfis do PRD como atores primários, um ator abstrato que generaliza esses perfis e 3 atores não humanos.

| Ator | Tipo | Estereótipo | Papel no sistema |
| --- | --- | --- | --- |
| Usuário | Abstrato (super-ator) | — | Generaliza os 4 perfis. Só ele se associa a "Autenticar-se", e os perfis herdam essa associação. |
| Administrador | Primário, humano | «admin» | Gerencia usuários e perfis (R01). |
| Gestor Ambiental | Primário, humano | «primary» | Cuida de limites, reuso, resíduos, destinação e relatórios. É o ator com mais casos de uso. |
| Operador | Primário, humano | «primary» | Vincula sensores, registra leituras manuais, monitora o consumo e recebe alertas da sua unidade. |
| Diretoria | Primário, humano | «primary» | Consulta destinações (somente leitura) e os dashboards de KPIs. |
| Sensor IoT | Primário, dispositivo externo | «system» | Envia leituras de consumo por MQTT. No MVP é simulado pelo `mock-sensors`. |
| Keycloak | Secundário, sistema externo | «service» | Provedor de identidade (OIDC). Apoia a autenticação e guarda os perfis (roles). |
| Tempo | Primário, temporal | «system» | Dispara a verificação periódica de prazos de destinação (R08). |

Três dessas escolhas pedem explicação:

- **Generalização de atores (Usuário).** Evita desenhar 4 linhas até "Autenticar-se". É a generalização do tipo "é um": cada perfil herda os casos de uso do Usuário.
- **Sensor IoT como ator.** Um ator pode ser um dispositivo externo. O sensor inicia a leitura automática sozinho, sem ação humana, então é o ator primário desse caso de uso.
- **Tempo como ator.** A HU08 diz "quando o sistema executar a verificação de prazos". Ninguém aciona essa verificação: o gatilho é o relógio, e modelar o Tempo como ator é a convenção usual para esse caso.

## Catálogo

Os itens marcados com * não são requisitos próprios do PRD; foram derivados de regras de negócio, de HUs ou do código. A coluna Situação reflete o repositório em 06/11/2026.

| UC | Nome | Req. | Atores | Estereótipo / relação | Situação no repo |
| --- | --- | --- | --- | --- | --- |
| **Acesso** | | | | | |
| UC01 | Autenticar-se | RNF01* | Usuário; Keycloak | — | Pronto (Keycloak OIDC + login no front) |
| UC02 | Gerenciar Usuários e Perfis | R01 | Administrador; Keycloak | «CRUD» | Parcial: feito no console do Keycloak; tela #46 a fazer |
| **Monitoramento de Água** | | | | | |
| UC03 | Vincular Sensor IoT | R04 | Operador | — | Backend pronto (`POST /sensors`); tela #39 |
| UC04 | Registrar Leitura de Consumo | R04 | (abstrato) | supercaso da generalização | — |
| UC05 | Enviar Leitura Automática | R04 | Sensor IoT | especializa UC04 | Pronto (MQTT + mock + WebSocket) |
| UC06 | Registrar Leitura Manual | R04 | Operador | especializa UC04 | Backend pronto (`POST /water-readings/manual`); tela #39 |
| UC07 | Monitorar Consumo em Tempo Real | R05 | Operador | — | Backend pronto (`/water-status` + WebSocket, PR #51); tela #40 |
| UC08 | Definir Limites de Consumo | R03 | Gestor Ambiental | «CRUD» | Não iniciado; tela #43 |
| UC09 | Alertar Limite Ultrapassado | R03, RN03 | Gestor Ambiental, Operador (recebem) | «extend» UC04 | Não iniciado; tela #43 |
| UC10 | Consultar Oportunidades de Reuso | R02 | Gestor Ambiental | «relatório» | Não iniciado; tela #44 |
| **Resíduos** | | | | | |
| UC11 | Cadastrar Tipo de Resíduo | R07 | Gestor Ambiental | «CRUD» | Pronto (backend + tela `/residuos`) |
| UC12 | Registrar Lote de Resíduo | R06*, R08 | Gestor Ambiental | — | Não existe: hoje o lote nasce já destinado |
| UC13 | Registrar Destinação de Lote | R06 | Gestor Ambiental | inclui UC14 | Backend no `main` (`POST /waste-lots`); tela #41 |
| UC14 | Anexar Comprovante | R06, RN01 | (incluído) | «include» de UC13 | No `main` (referência em texto, sem upload) |
| UC15 | Confirmar Destinação de Resíduo Perigoso | RN04* | Gestor Ambiental (outro) | «extend» UC13 (ponto "resíduo perigoso") | Não iniciado; permissão `waste.confirm` prevista |
| UC16 | Consultar Destinações | R06, RN05 | Gestor Ambiental, Diretoria | — | Backend no `main` (`GET /waste-lots`, liberado a Gestor e Diretoria) |
| UC17 | Verificar Prazos de Destinação | R08 | Tempo; Gestor Ambiental (recebe) | — | Não iniciado; prazo ainda sem valor; tela #43 |
| **Conformidade e Indicadores** | | | | | |
| UC18 | Gerar Relatório de Conformidade | R09 | Gestor Ambiental | «relatório» | Não iniciado; tela #42 |
| UC19 | Visualizar Dashboard de KPIs | R10 | Diretoria | «relatório» | Não iniciado; tela #45 |

### Rastreabilidade por requisito

| Requisito | Casos de uso |
| --- | --- |
| R01 | UC02 |
| R02 | UC10 |
| R03 | UC08, UC09 |
| R04 | UC03, UC04, UC05, UC06 |
| R05 | UC07 |
| R06 | UC12, UC13, UC14, UC16 |
| R07 | UC11 |
| R08 | UC17 (e UC12) |
| R09 | UC18 |
| R10 | UC19 |

## Pendências e decisões

A modelagem dos casos de uso mostrou alguns pontos em que o PRD, as HUs e o código ainda não batem.

- [ ] **Lote antes da destinação (UC12).** Hoje o backend do R06 já cria o lote como "Destinado", então o R08 (lote sem destinação no prazo) não tem como acontecer. É preciso decidir entre manter o UC12 no diagrama e no código ou removê-lo e deixar o R08 fora do escopo.
- [ ] **RN02 e RN04 no R06.** O UC13 valida a licença (FA3) e trata o resíduo perigoso (FA4 + UC15), mas o backend do R06 não faz nenhum dos dois. Decidir entre implementar agora ou registrar como próxima iteração.
- [ ] **Ajustar HU04 e HU07.** A HU04 também deve notificar o Operador (RN03). A HU07 deve prever o status "Aguardando confirmação" para resíduo perigoso (RN04).
- [ ] **Código divergente dos requisitos.** O backend aceita o Administrador em `POST /sensors`, mas o R04 é do Operador. O frontend dá `water.monitor` ao Gestor Ambiental, mas o R05 também é do Operador. O diagrama segue os requisitos; é preciso ajustar o código (ou ampliar os perfis nos requisitos, se a equipe preferir).
- [ ] **"Aplicar Oportunidade de Reuso" saiu do diagrama.** O R02 pede apontar oportunidades, não aplicá-las; o caso de uso só existia por causa da permissão `insights.apply` do frontend. Falta decidir como o R10 vai calcular "% de reuso" e "água economizada" sem esse registro.
- [ ] **Operador no alerta de limite (UC09).** A associação vem da RN03. Se a RN03 do PRD não disser que o Operador recebe o alerta, remover a associação e o texto do UC09.
- [ ] **Valores sem definição.** Ainda faltam o prazo de destinação (UC17), o período do limite (UC08) e o critério de "histórico suficiente" (UC10).
- [ ] **Issues.** Conferir se as telas #39–#47 ainda correspondem aos casos de uso indicados no catálogo.
