# Diagrama de Casos de Uso — Ciclo Azul

[← Casos de Uso](Casos-de-Uso)

O diagrama tem uma fronteira chamada "Ciclo Azul", com 4 pacotes dentro e 8 atores fora. Usa generalização de atores e de casos de uso, «include» e «extend». O código PlantUML no fim da página gera o desenho. Quem preferir desenhar à mão, no StarUML ou no draw.io, pode seguir o roteiro abaixo.

![Diagrama de Casos de Uso do Ciclo Azul](images/diagrama-casos-de-uso.png)

## Notação

A notação segue a página [Diagramas de Casos de Uso](https://sites.google.com/ic.ufmt.br/aps/temas/casosdeuso/dcasosdeuso) da disciplina.

- **Fronteira do sistema:** retângulo "Ciclo Azul". Os atores ficam fora dele.
- **Pacotes:** desenhados como pasta, com o nome na aba. Cada um agrupa os casos de uso de um assunto.
- **Estereótipos de caso de uso:** «CRUD» (criar, ler, atualizar e apagar dados) e «relatório» (apresentar dados relacionados entre si).
- **Estereótipos de ator:** «admin», «primary», «service» e «system».
- **Caso de uso abstrato:** o nome do UC04 está em itálico, porque ele só é executado por meio do UC05 e do UC06.
- **Dependência simples:** não foi desenhada. O material da disciplina a trata como opcional, e as pré-condições já estão nas descrições dos casos de uso.

## Roteiro para desenhar

1. **Fronteira:** desenhe um retângulo grande com "Ciclo Azul" no topo. Dentro dele vão 4 pacotes (pasta), um embaixo do outro: Monitoramento de Água, Resíduos, Acesso e Conformidade e Indicadores.
2. **Atores humanos à esquerda:** coloque o Usuário na ponta e, ao lado dele, Operador, Gestor Ambiental, Administrador e Diretoria. Ligue os quatro perfis ao Usuário com uma seta de triângulo vazado que aponta para o Usuário (generalização).
3. **Atores não humanos:** Sensor IoT à direita do pacote Monitoramento de Água; Keycloak e Tempo embaixo da fronteira, perto dos pacotes Acesso e Resíduos.
4. **Elipses por pacote:**
   - Acesso: UC01 e UC02.
   - Monitoramento de Água: UC03, UC07, UC08, UC09 e UC10. UC04 (em itálico) com UC05 e UC06 abaixo dele.
   - Resíduos: UC11, UC12, UC13, UC14, UC15, UC16 e UC17.
   - Conformidade e Indicadores: UC18 e UC19.
5. **Associações:** linha cheia, sem seta, conforme a tabela abaixo.
6. **Relações entre casos de uso:** use seta tracejada com o estereótipo escrito sobre a linha, e triângulo vazado para a generalização.

## Associações ator — caso de uso

| Ator | Casos de uso |
| --- | --- |
| Usuário | UC01 |
| Administrador | UC02 |
| Operador | UC03, UC06, UC07, UC09 |
| Gestor Ambiental | UC08, UC09, UC10, UC11, UC12, UC13, UC15, UC16, UC17, UC18 |
| Diretoria | UC16, UC19 |
| Sensor IoT | UC05 |
| Tempo | UC17 |
| Keycloak | UC01, UC02 |

## Relações entre elementos

| Tipo | De (origem) | Para (destino, onde fica a ponta da seta) | Por quê |
| --- | --- | --- | --- |
| Generalização de atores | Administrador, Operador, Gestor Ambiental, Diretoria | Usuário | Todos são usuários e herdam "Autenticar-se" |
| Generalização de casos de uso | UC05 Enviar Leitura Automática | UC04 Registrar Leitura de Consumo | São duas formas de fazer a mesma coisa (R04: sensor ou manual) |
| Generalização de casos de uso | UC06 Registrar Leitura Manual | UC04 Registrar Leitura de Consumo | Idem |
| «include» | UC13 Registrar Destinação de Lote | UC14 Anexar Comprovante | Sempre acontece: sem comprovante não há destinação (RN01) |
| «extend» | UC09 Alertar Limite Ultrapassado | UC04 Registrar Leitura de Consumo | Só ocorre se a leitura passar do limite (RN03) |
| «extend» | UC15 Confirmar Destinação de Resíduo Perigoso | UC13 Registrar Destinação de Lote | Comportamento alternativo esperado: só ocorre se o resíduo for perigoso (RN04). O FA4 do UC13 é o ponto de extensão e leva direto ao UC15 |

> **Atenção ao sentido das setas:** no «include», a seta sai do caso base para o caso incluído; no «extend», ela sai da extensão para o caso base.

## Código PlantUML

Cole o código em [plantuml.com/plantuml](https://www.plantuml.com/plantuml) ou use a extensão PlantUML do VS Code. O mesmo código está no arquivo [ciclo-azul-casos-de-uso.puml](https://raw.githubusercontent.com/wiki/fahgundin/ciclo-azul/ciclo-azul-casos-de-uso.puml).

> **Cuidado ao mexer no layout:** no modo `left to right direction`, o PlantUML gira as dicas de direção (`-up-`, `-down-`, `-left-`, `-right-`). Além disso, em alguns arranjos ele corta as linhas dos atores na borda da fronteira "Ciclo Azul". Se isso acontecer depois de uma mudança, desfaça a mudança e confira a imagem inteira.

```plantuml
@startuml ciclo-azul-casos-de-uso
left to right direction
skinparam shadowing false
skinparam nodesep 14
skinparam ranksep 70
skinparam defaultFontName Arial
skinparam usecase {
  BackgroundColor #EAF4FB
  BorderColor #2B6CB0
  FontSize 12
}
skinparam package {
  BorderColor #2B6CB0
  FontSize 13
}

actor "Usuário" as Usuario
actor "Administrador" <<admin>> as Admin
actor "Operador" <<primary>> as Operador
actor "Gestor Ambiental" <<primary>> as Gestor
actor "Diretoria" <<primary>> as Diretoria

Usuario <|-- Admin
Usuario <|-- Operador
Usuario <|-- Gestor
Usuario <|-- Diretoria

rectangle "Ciclo Azul" {
  package "Acesso" as PA {
    usecase "UC01 Autenticar-se" as UC01
    usecase "UC02 Gerenciar Usuários\ne Perfis" <<CRUD>> as UC02
  }
  package "Monitoramento de Água" as PM {
    usecase "UC03 Vincular Sensor IoT" as UC03
    usecase "//UC04 Registrar Leitura//\n//de Consumo//" as UC04
    usecase "UC05 Enviar Leitura\nAutomática" as UC05
    usecase "UC06 Registrar Leitura\nManual" as UC06
    usecase "UC07 Monitorar Consumo\nem Tempo Real" as UC07
    usecase "UC08 Definir Limites\nde Consumo" <<CRUD>> as UC08
    usecase "UC09 Alertar Limite\nUltrapassado" as UC09
    usecase "UC10 Consultar Oportunidades\nde Reuso" <<relatório>> as UC10
  }
  package "Resíduos" as PR {
    usecase "UC11 Cadastrar Tipo\nde Resíduo" <<CRUD>> as UC11
    usecase "UC12 Registrar Lote\nde Resíduo" as UC12
    usecase "UC15 Confirmar Destinação\nde Resíduo Perigoso" as UC15
    usecase "UC13 Registrar Destinação\nde Lote" as UC13
    usecase "UC14 Anexar Comprovante" as UC14
    usecase "UC16 Consultar Destinações" as UC16
    usecase "UC17 Verificar Prazos\nde Destinação" as UC17
  }
  package "Conformidade e Indicadores" as PC {
    usecase "UC18 Gerar Relatório\nde Conformidade" <<relatório>> as UC18
    usecase "UC19 Visualizar Dashboard\nde KPIs" <<relatório>> as UC19
  }
}

actor "Keycloak" <<service>> as Keycloak
actor "Sensor IoT" <<system>> as Sensor
actor "Tempo" <<system>> as Tempo

Usuario -- UC01
Admin -- UC02
Operador -- UC03
Operador -- UC06
Operador -- UC07
Operador -- UC09
Gestor -- UC08
Gestor -- UC09
Gestor -- UC10
Gestor -- UC11
Gestor -- UC12
Gestor -- UC13
Gestor -- UC15
Gestor -- UC16
Gestor -- UC17
Gestor -- UC18
Diretoria -- UC16
Diretoria -- UC19

UC01 -- Keycloak
UC02 -- Keycloak
UC05 -- Sensor
UC17 -- Tempo

UC06 -down-|> UC04
UC05 -up-|> UC04
UC13 .down.> UC14 : <<include>>
UC09 .down.> UC04 : <<extend>>
UC15 .left.> UC13 : <<extend>>
@enduml
```
