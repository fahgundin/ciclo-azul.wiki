# Diagrama de Transição de Estados — Ciclo Azul

[← Diagrama de Classes](Diagrama-de-Classes)

Ciclo de vida de um lote de resíduo, descrito pelo atributo **`status`** da classe **`LoteResiduo`**, do tipo **`StatusLote`** no [Diagrama de Classes](Diagrama-de-Classes). Segue a página [Diagrama de Transição de Estados](https://sites.google.com/ic.ufmt.br/aps/temas/destados) da disciplina. O código PlantUML no fim da página gera o desenho.

![Diagrama de Estados de LoteResiduo.status](images/diagrama-de-estados-lote.png)

## Por que este atributo

- `LoteResiduo` é uma classe crítica: concentra a rastreabilidade dos resíduos (R06) e o alerta de prazo (R08).
- O comportamento muda conforme o estado: só um lote pendente recebe destinação, e só um lote aguardando pode ser confirmado ou recusado.
- `StatusLote` tem três literais, e cada um é um estado do diagrama. Assim, todos os valores possíveis do atributo estão representados.

## Estados

| Estado | Significado | Origem |
| --- | --- | --- |
| `PENDENTE_DESTINACAO` | Lote gerado e armazenado, ainda sem destinação válida | UC12 |
| `AGUARDANDO_CONFIRMACAO` | Destinação de resíduo perigoso registrada, à espera de outro Gestor Ambiental | UC13 (FA4), UC15 |
| `DESTINADO` | Destinação concluída; o lote entra nos relatórios e não pode ser excluído | UC13, UC15, RNF02 |

## Transições

Formato da disciplina: `gatilho [condição de guarda] / efeito`.

| De | Para | Gatilho | Guarda | Efeito | Origem |
| --- | --- | --- | --- | --- | --- |
| Inicial | `PENDENTE_DESTINACAO` | registrar lote | — | — | UC12 |
| `PENDENTE_DESTINACAO` | `PENDENTE_DESTINACAO` | verificar prazo | `prazoDestinacao` vencido | gerar `AlertaPrazoDestinacao` | UC17, R08 |
| `PENDENTE_DESTINACAO` | `AGUARDANDO_CONFIRMACAO` | registrar destinação | comprovante anexado, licença válida e resíduo perigoso | notificar os demais Gestores | UC13 (FA4), RN04 |
| `PENDENTE_DESTINACAO` | `DESTINADO` | registrar destinação | comprovante anexado, licença válida e resíduo não perigoso | — | UC13 |
| `AGUARDANDO_CONFIRMACAO` | `PENDENTE_DESTINACAO` | recusar destinação | motivo informado | gravar `motivoRecusa` | UC15 (FA2) |
| `AGUARDANDO_CONFIRMACAO` | `DESTINADO` | confirmar destinação | confirmador diferente do registrante | registrar `confirmadaEm` | UC15, RN04 |
| `DESTINADO` | Final | encerrar ciclo do lote | — | — | UC13 (pós-condição) |

**Efeito de estado:** `DESTINADO` tem `entry / incluir lote nos relatórios`, executado na chegada ao estado por qualquer um dos dois caminhos.

A licença precisa estar válida na data da destinação (RN02), e o comprovante é obrigatório (RN01).

## Decisões de modelagem

- **Tentativa inválida não vira transição.** Sem comprovante, com campo em branco ou com licença vencida (UC13, FA1 a FA3), o lote continua pendente e nada é gravado.
- **Alerta de prazo é uma autotransição.** A verificação diária (UC17) não muda o `status`; só gera o alerta.
- **Estado final a partir de `DESTINADO`.** Nenhum caso de uso altera um lote destinado, então o ciclo de vida termina nele.
- **Lote antes da destinação.** O diagrama segue os casos de uso. O código atual ainda cria o lote já como "Destinado", pendência registrada na página [Casos de Uso](Casos-de-Uso).

## Código PlantUML

Cole o código em [plantuml.com/plantuml](https://www.plantuml.com/plantuml) ou use a extensão PlantUML do VS Code.

```plantuml
@startuml ciclo-azul-estados-lote
' Ciclo Azul (ODS 6) - Diagrama de Transicao de Estados
' Atributo: LoteResiduo.status (enumeracao StatusLote)
' Base: UC12, UC13, UC15 e UC17 da wiki e material "Diagrama de Transicao de Estados" (APS/UFMT)

skinparam shadowing false
skinparam dpi 160
skinparam defaultFontName Arial
skinparam nodesep 80
skinparam ranksep 60
skinparam state {
  BackgroundColor #EAF4FB
  BorderColor #2B6CB0
  FontSize 13
}
skinparam ArrowColor #2D3748
skinparam ArrowFontSize 12
hide empty description

title Ciclo Azul (ODS 6) - Estados de LoteResiduo.status

state "PENDENTE_DESTINACAO" as Pendente
state "AGUARDANDO_CONFIRMACAO" as Aguardando
state "DESTINADO" as Destinado
Destinado : entry / incluir lote nos relatórios

[*] --> Pendente : registrar lote
Pendente --> Pendente : verificar prazo\n[prazoDestinacao vencido]\n/ gerar AlertaPrazoDestinacao
Pendente --> Aguardando : registrar destinação\n[comprovante anexado, licença válida\ne resíduo perigoso]\n/ notificar os demais Gestores
Aguardando --> Pendente : recusar destinação\n[motivo informado]\n/ gravar motivoRecusa
Pendente --> Destinado : registrar destinação\n[comprovante anexado, licença válida\ne resíduo não perigoso]
Aguardando --> Destinado : confirmar destinação\n[confirmador diferente do registrante]\n/ registrar confirmadaEm
Destinado --> [*] : encerrar ciclo do lote
@enduml
```
