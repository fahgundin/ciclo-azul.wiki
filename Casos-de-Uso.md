# Casos de Uso — Ciclo Azul (ODS 6)

> Modelagem de casos de uso para a disciplina de Análise e Projeto de Sistemas (UFMT).
> Última atualização: 05/11/2026.

O Ciclo Azul tem **20 casos de uso**, organizados em 4 pacotes, que cobrem os 10 requisitos funcionais (R01–R10). O diagrama atende aos mínimos da atividade com folga: são 2 generalizações (uma de atores e outra de casos de uso), 1 «include», 3 «extend» e 1 dependência simples.

## Páginas

| Página | Conteúdo |
| --- | --- |
| [Diagrama de Casos de Uso](Diagrama-de-Casos-de-Uso) | Roteiro para desenhar, associações, relações e código PlantUML |
| [Pacote Acesso](UC-Acesso) | UC01–UC02 |
| [Pacote Monitoramento de Água](UC-Monitoramento-de-Agua) | UC03–UC11 |
| [Pacote Resíduos](UC-Residuos) | UC12–UC18 |
| [Pacote Conformidade e Indicadores](UC-Conformidade-e-Indicadores) | UC19–UC20 |

## Fontes consideradas

- **PRD:** requisitos R01–R10, RNF01–03, regras de negócio RN01–RN05 e perfis.
- **Histórias de usuário:** HU01–HU10 e seus cenários de aceitação.
- **Repositório:** o código da `main` (fe022da), a branch `feat/r06-waste-disposal` e a matriz de permissões do frontend (`frontend/src/core/auth/permissions.ts`).
- **Issues:** números reconstruídos a partir das referências no repositório (`docs/migracao-frontend.md`, commits e PRs).
- **Material da disciplina:** as páginas [Casos de Uso](https://sites.google.com/ic.ufmt.br/aps/temas/casosdeuso), [Diagramas de Casos de Uso](https://sites.google.com/ic.ufmt.br/aps/temas/casosdeuso/dcasosdeuso) e [Descrição de Casos de Uso](https://sites.google.com/ic.ufmt.br/aps/temas/casosdeuso/tdcasosdeuso). As descrições seguem o template desta última.

## Atores

São 8 atores: os 4 perfis do PRD como atores primários, um ator abstrato que generaliza esses perfis e 3 atores não humanos.

| Ator | Tipo | Estereótipo | Papel no sistema |
| --- | --- | --- | --- |
| Usuário | Abstrato (super-ator) | — | Generaliza os 4 perfis. Só ele se associa a "Autenticar-se", e os perfis herdam essa associação. |
| Administrador | Primário, humano | «admin» | Gerencia usuários e perfis. No backend, também pode vincular sensores. |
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

Os itens marcados com * não são requisitos próprios do PRD; foram derivados de regras de negócio, de HUs ou do código. A coluna Situação reflete o repositório em 05/11/2026.

| UC | Nome | Req. | Atores | Estereótipo / relação | Situação no repo |
| --- | --- | --- | --- | --- | --- |
| **Acesso** | | | | | |
| UC01 | Autenticar-se | RNF01* | Usuário; Keycloak | — | Pronto (Keycloak OIDC + login no front) |
| UC02 | Gerenciar Usuários e Perfis | R01 | Administrador; Keycloak | «CRUD» | Parcial: feito no console do Keycloak; tela #46 a fazer |
| **Monitoramento de Água** | | | | | |
| UC03 | Vincular Sensor IoT | R04 | Operador, Administrador | — | Backend pronto (`POST /sensors`); tela #39 |
| UC04 | Registrar Leitura de Consumo | R04 | (abstrato) | supercaso da generalização | — |
| UC05 | Enviar Leitura Automática | R04 | Sensor IoT | especializa UC04 | Pronto (MQTT + mock + WebSocket) |
| UC06 | Registrar Leitura Manual | R04 | Operador | especializa UC04 | Backend pronto (`POST /water-readings/manual`); tela #39 |
| UC07 | Monitorar Consumo em Tempo Real | R05 | Operador, Gestor Ambiental | — | Backend pronto (`/water-status` + WebSocket, PR #51); tela #40 |
| UC08 | Definir Limites de Consumo | R03 | Gestor Ambiental | «CRUD» | Não iniciado; tela #43 |
| UC09 | Alertar Limite Ultrapassado | R03, RN03 | Gestor Ambiental, Operador (recebem) | «extend» UC04 | Não iniciado; tela #43 |
| UC10 | Consultar Oportunidades de Reuso | R02 | Gestor Ambiental | «relatório» | Não iniciado; tela #44 |
| UC11 | Aplicar Oportunidade de Reuso | R02* | Gestor Ambiental | «extend» UC10 | Não iniciado; previsto na permissão `insights.apply` |
| **Resíduos** | | | | | |
| UC12 | Cadastrar Tipo de Resíduo | R07 | Gestor Ambiental | «CRUD» | Pronto (backend + tela `/residuos`) |
| UC13 | Registrar Lote de Resíduo | R06*, R08 | Gestor Ambiental | depende de UC12 | Não existe: hoje o lote nasce já destinado |
| UC14 | Registrar Destinação de Lote | R06 | Gestor Ambiental | inclui UC15 | Backend na branch `feat/r06-waste-disposal` (sem PR); tela #41 |
| UC15 | Anexar Comprovante | R06, RN01 | (incluído) | «include» de UC14 | Na branch R06 (referência em texto, sem upload) |
| UC16 | Confirmar Destinação de Resíduo Perigoso | RN04* | Gestor Ambiental (outro) | «extend» UC14 | Não iniciado; permissão `waste.confirm` prevista |
| UC17 | Consultar Destinações | R06, RN05 | Gestor Ambiental, Diretoria | — | Backend na branch R06 (`GET` liberado a Gestor e Diretoria) |
| UC18 | Verificar Prazos de Destinação | R08 | Tempo; Gestor Ambiental (recebe) | — | Não iniciado; prazo ainda sem valor; tela #43 |
| **Conformidade e Indicadores** | | | | | |
| UC19 | Gerar Relatório de Conformidade | R09 | Gestor Ambiental | «relatório» | Não iniciado; tela #42 |
| UC20 | Visualizar Dashboard de KPIs | R10 | Diretoria | «relatório» | Não iniciado; tela #45 |

### Rastreabilidade por requisito

| Requisito | Casos de uso |
| --- | --- |
| R01 | UC02 |
| R02 | UC10, UC11 |
| R03 | UC08, UC09 |
| R04 | UC03, UC04, UC05, UC06 |
| R05 | UC07 |
| R06 | UC13, UC14, UC15, UC17 |
| R07 | UC12 |
| R08 | UC18 (e UC13) |
| R09 | UC19 |
| R10 | UC20 |

## Pendências e decisões

A modelagem dos casos de uso mostrou alguns pontos em que o PRD, as HUs e o código ainda não batem.

- [ ] **Lote antes da destinação (UC13).** Hoje a branch R06 já cria o lote como "Destinado", então o R08 (lote sem destinação no prazo) não tem como acontecer. É preciso decidir entre manter o UC13 no diagrama e no código ou removê-lo e deixar o R08 fora do escopo.
- [ ] **RN02 e RN04 no R06.** O UC14 valida a licença (FA3) e trata o resíduo perigoso (FA4 + UC16), mas a branch R06 não faz nenhum dos dois. Decidir entre implementar agora ou registrar como próxima iteração.
- [ ] **Ajustar HU04 e HU07.** A HU04 também deve notificar o Operador (RN03). A HU07 deve prever o status "Aguardando confirmação" para resíduo perigoso (RN04).
- [ ] **Valores sem definição.** Ainda faltam o prazo de destinação (UC18), o período do limite (UC08) e o critério de "histórico suficiente" (UC10).
- [ ] **Issues.** Conferir se as telas #39–#47 ainda correspondem aos casos de uso indicados no catálogo.
