# Diagrama de Casos de Uso — Ciclo Azul

[← Casos de Uso](Casos-de-Uso)

O diagrama tem uma fronteira chamada "Ciclo Azul", com 4 pacotes dentro e 8 atores fora, e usa 5 tipos de relação. O código PlantUML no fim da página já foi renderizado e validado. Quem preferir desenhar à mão, no StarUML ou no draw.io, pode seguir o roteiro abaixo.
![Diagrama de Casos de Uso do Ciclo Azul](https://github.com/user-attachments/assets/7a0b49eb-7cbd-41b9-be37-860502512952)

> A imagem foi gerada pelo layout automático do PlantUML, que cruza algumas linhas do Gestor Ambiental. Para a entrega final, vale reorganizar o desenho seguindo o roteiro.

## Roteiro para desenhar

1. **Fronteira:** desenhe um retângulo grande com "Ciclo Azul" no topo. Dentro dele vão 4 pacotes lado a lado: Conformidade e Indicadores, Monitoramento de Água, Resíduos e Acesso.
2. **Atores acima da fronteira:** coloque o Usuário no topo e, logo abaixo, Operador, Administrador e Tempo. Ligue Operador, Administrador, Gestor Ambiental e Diretoria ao Usuário com uma seta de triângulo vazado que aponta para o Usuário (generalização).
3. **Atores nas laterais:** Sensor IoT e Diretoria ficam à esquerda; Keycloak e Gestor Ambiental, à direita. Posicione o Gestor embaixo, à direita, porque ele recebe o maior número de linhas.
4. **Elipses por pacote:**
   - Acesso: UC01 e UC02.
   - Monitoramento de Água: UC03, UC07, UC08, UC09 e UC11 na parte de cima. Embaixo, UC04 no centro, com UC05 e UC06 abaixo dele, e UC10 à direita de UC04.
   - Resíduos: UC13, UC16, UC17 e UC18 em cima. UC12 e UC14 no meio, com UC15 abaixo de UC14.
   - Conformidade e Indicadores: UC19 e UC20.
5. **Associações:** linha cheia, sem seta, conforme a tabela abaixo.
6. **Relações entre casos de uso:** use seta tracejada com o estereótipo escrito sobre a linha, e triângulo vazado para a generalização.

## Associações ator — caso de uso

| Ator | Casos de uso |
| --- | --- |
| Usuário | UC01 |
| Administrador | UC02, UC03 |
| Operador | UC03, UC06, UC07, UC09 |
| Gestor Ambiental | UC07, UC08, UC09, UC10, UC12, UC13, UC14, UC16, UC17, UC18, UC19 |
| Diretoria | UC17, UC20 |
| Sensor IoT | UC05 |
| Tempo | UC18 |
| Keycloak | UC01, UC02 |

## Relações entre elementos

| Tipo | De (origem) | Para (destino, onde fica a ponta da seta) | Por quê |
| --- | --- | --- | --- |
| Generalização de atores | Administrador, Operador, Gestor Ambiental, Diretoria | Usuário | Todos são usuários e herdam "Autenticar-se" |
| Generalização de casos de uso | UC05 Enviar Leitura Automática | UC04 Registrar Leitura de Consumo | São duas formas de fazer a mesma coisa (R04: sensor ou manual) |
| Generalização de casos de uso | UC06 Registrar Leitura Manual | UC04 Registrar Leitura de Consumo | Idem |
| «include» | UC14 Registrar Destinação | UC15 Anexar Comprovante | Sempre acontece: sem comprovante não há destinação (RN01) |
| «extend» | UC09 Alertar Limite | UC04 Registrar Leitura | Só ocorre se a leitura passar do limite (RN03) |
| «extend» | UC11 Aplicar Oportunidade | UC10 Consultar Oportunidades | É opcional: o gestor decide se aplica |
| «extend» | UC16 Confirmar Destinação Perigosa | UC14 Registrar Destinação | Só ocorre se o resíduo for perigoso (RN04) |
| Dependência simples | UC13 Registrar Lote | UC12 Cadastrar Tipo de Resíduo | Um lote precisa de um tipo já cadastrado |

> **Atenção ao sentido das setas:** no «include», a seta sai do caso base para o caso incluído; no «extend», ela sai da extensão para o caso base.

## Código PlantUML

Cole o código em [plantuml.com/plantuml](https://www.plantuml.com/plantuml) ou use a extensão PlantUML do VS Code. O mesmo código está no arquivo `ciclo-azul-casos-de-uso.puml`.

```plantuml
@startuml ciclo-azul-casos-de-uso
top to bottom direction
skinparam packageStyle rectangle
skinparam nodesep 30
skinparam ranksep 60
skinparam usecase {
  BackgroundColor #EAF4FB
  BorderColor #2B6CB0
}

' ---------- Linha de cima: perfis humanos ----------
actor "Usuário" as Usuario
actor "Administrador" <<admin>> as Admin
actor "Operador" as Operador
actor "Gestor Ambiental" as Gestor
actor "Diretoria" as Diretoria

Usuario <|-- Admin
Usuario <|-- Operador
Usuario <|-- Gestor
Usuario <|-- Diretoria

' ordem horizontal dos perfis
Operador -[hidden]right- Gestor
Gestor -[hidden]right- Diretoria
Diretoria -[hidden]right- Admin

rectangle "Ciclo Azul" {
  package "Acesso" as PA {
    usecase "UC01 Autenticar-se" as UC01
    usecase "UC02 Gerenciar Usuários\ne Perfis" <<CRUD>> as UC02
  }
  package "Monitoramento de Água" as PM {
    usecase "UC03 Vincular Sensor IoT" as UC03
    usecase "UC04 Registrar Leitura\nde Consumo" as UC04
    usecase "UC05 Enviar Leitura\nAutomática" as UC05
    usecase "UC06 Registrar Leitura\nManual" as UC06
    usecase "UC07 Monitorar Consumo\nem Tempo Real" as UC07
    usecase "UC08 Definir Limites\nde Consumo" <<CRUD>> as UC08
    usecase "UC09 Alertar Limite\nUltrapassado" as UC09
    usecase "UC10 Consultar Oportunidades\nde Reuso" <<relatório>> as UC10
    usecase "UC11 Aplicar Oportunidade\nde Reuso" as UC11
  }
  package "Resíduos" as PR {
    usecase "UC12 Cadastrar Tipo\nde Resíduo" <<CRUD>> as UC12
    usecase "UC13 Registrar Lote\nde Resíduo" as UC13
    usecase "UC14 Registrar Destinação\nde Lote" as UC14
    usecase "UC15 Anexar Comprovante" as UC15
    usecase "UC16 Confirmar Destinação\nde Resíduo Perigoso" as UC16
    usecase "UC17 Consultar Destinações" as UC17
    usecase "UC18 Verificar Prazos\nde Destinação" as UC18
  }
  package "Conformidade e Indicadores" as PC {
    usecase "UC19 Gerar Relatório\nde Conformidade" <<relatório>> as UC19
    usecase "UC20 Visualizar Dashboard\nde KPIs" <<relatório>> as UC20
  }
}

' ---------- Linha de baixo: atores não humanos ----------
actor "Keycloak" <<service>> as Keycloak
actor "Sensor IoT" <<system>> as Sensor
actor "Tempo" <<system>> as Tempo

' Associações: perfis (em cima) --> casos de uso (embaixo)
Usuario -- UC01
Admin -- UC02
Admin -- UC03
Operador -- UC03
Operador -- UC06
Operador -- UC07
Operador -- UC09
Gestor -- UC07
Gestor -- UC08
Gestor -- UC09
Gestor -- UC10
Gestor -- UC12
Gestor -- UC13
Gestor -- UC14
Gestor -- UC16
Gestor -- UC17
Gestor -- UC18
Gestor -- UC19
Diretoria -- UC17
Diretoria -- UC20

' Associações: casos de uso --> atores não humanos (embaixo)
UC01 -- Keycloak
UC02 -- Keycloak
UC05 -- Sensor
UC18 -- Tempo

' Generalização e dependências
UC04 <|-- UC05
UC04 <|-- UC06
UC14 ..> UC15 : <<include>>
UC09 ..> UC04 : <<extend>>
UC11 ..> UC10 : <<extend>>
UC16 ..> UC14 : <<extend>>
UC13 ..> UC12
@enduml
```