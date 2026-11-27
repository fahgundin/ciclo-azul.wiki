# Diagrama de Classes — Ciclo Azul

[← Casos de Uso](Casos-de-Uso)

Modelo **conceitual** do domínio, derivado dos 19 casos de uso desta wiki (UC01–UC19). Segue a página [Diagrama de Classes Conceitual](https://sites.google.com/ic.ufmt.br/aps/temas/dclasses1) da disciplina. O código PlantUML no fim da página gera o desenho.

![Diagrama de Classes do Ciclo Azul](images/diagrama-de-classes.png)

## Convenções

- **Nível conceitual:** só nome e atributos. Sem métodos, sem visibilidade e sem nomes técnicos (DAO, Controller, Repository), sem termos de tela.
- **Nomes:** classes no singular, em PascalCase; atributos em camelCase, sem acento.
- **Tipos:** `String`, `Integer`, `Real`, `Boolean`, `Date` e `Time`, mais os Data Types e Enumerações do pacote **Tipos**.
- **Atributo derivado:** começa com `/`, porque é calculado a partir das leituras e não informado por alguém.
- **Papéis:** usados onde há duas associações entre as mesmas classes (`Usuario`–`Destinacao`: *registrante* e *confirmador*) e onde o nome da associação não basta (*destinatario*, *autor*). Nas demais associações há um nome com a seta de leitura (▸).
- **Composição:** o lado do todo tem sempre multiplicidade `1`, como pede o material.

## Classes por pacote

Os pacotes são os mesmos do diagrama de casos de uso.

| Pacote | Classe | De onde veio |
| --- | --- | --- |
| Acesso | `Usuario` | UC01, UC02 (nome, e-mail, perfil; FA2 desativar) |
| Monitoramento de Água | `UnidadeDataCenter` | UC03, UC06, UC07 (consumo atual, última leitura, "Sem dados recentes") |
| | `SensorIoT` | UC03, UC05 |
| | `LeituraConsumo` {abstract}, `LeituraAutomatica`, `LeituraManual` | UC04 (abstrato), UC05, UC06 |
| | `LimiteConsumo` | UC08 (escopo, valor em litros, período; FA2 desativar) |
| | `Alerta` {abstract}, `AlertaLimite`, `AlertaPrazoDestinacao` | UC09, UC17 |
| | `OportunidadeReuso` | UC10 (economia estimada por unidade) |
| Resíduos | `TipoResiduo` | UC11 (nome, classificação) e UC15 (resíduo perigoso) |
| | `LoteResiduo` | UC12 (tipo, unidade, quantidade, data de geração, prazo, status) |
| | `Destinacao` | UC13, UC15 (confirmação ou recusa) |
| | `Comprovante` | UC14 (arquivo ou número, ex.: MTR) |
| | `EmpresaReceptora`, `LicencaAmbiental` | UC13 (empresa, nº e validade da licença; RN02) |
| Conformidade e Indicadores | `RelatorioConformidade` | UC18 ("registrado no histórico") |

## Generalizações e composições

| Tipo | Relação | Por quê |
| --- | --- | --- |
| Generalização | `LeituraAutomatica`, `LeituraManual` → `LeituraConsumo` | Espelha UC05/UC06 → UC04. As subclasses se diferenciam pelas associações: a automática vem de um `SensorIoT`; a manual é registrada por um `Usuario` e guarda quando foi lançada (`registradaEm`). |
| Generalização | `AlertaLimite`, `AlertaPrazoDestinacao` → `Alerta` | Os dois alertas têm data, mensagem e destinatários em comum. O de limite liga-se a `LimiteConsumo` e, quando o limite é por unidade, à unidade (UC09); o de prazo, a um `LoteResiduo` (UC17). |
| Composição | `Destinacao` 1 ◆— 1..* `Comprovante` | Sem comprovante não há destinação (RN01, UC13 «include» UC14), e o comprovante não existe fora dela. |
| Composição | `EmpresaReceptora` 1 ◆— 1..* `LicencaAmbiental` | A licença pertence à empresa que a detém. |

## Associações

| De | Mult. | Para | Mult. | Nome / papel | Origem |
| --- | --- | --- | --- | --- | --- |
| SensorIoT | 0..* | UnidadeDataCenter | 1 | vinculado a | UC03 |
| LeituraConsumo | 0..* | UnidadeDataCenter | 1 | refere-se a | UC04 |
| SensorIoT | 1 | LeituraAutomatica | 0..* | envia | UC05 |
| Usuario | 1 | LeituraManual | 0..* | registra | UC06 |
| Usuario | 0..* | UnidadeDataCenter | 0..* | responsável por | UC09, RN03 (Operador da unidade) |
| Usuario | 1 | LimiteConsumo | 0..* | define | UC08 |
| LimiteConsumo | 0..* | UnidadeDataCenter | 0..1 | aplica-se a | UC08 (vazio quando o escopo é geral) |
| LimiteConsumo | 1 | AlertaLimite | 0..* | dispara | UC09 |
| AlertaLimite | 0..* | UnidadeDataCenter | 0..1 | refere-se a | UC09 (vazio quando o limite é geral) |
| Alerta | 0..* | Usuario | 1..* | papel *destinatario* | UC09, UC17, RN03 |
| OportunidadeReuso | 0..* | UnidadeDataCenter | 1 | refere-se a | UC10 |
| TipoResiduo | 1 | LoteResiduo | 0..* | classifica | UC11, UC12 |
| LoteResiduo | 0..* | UnidadeDataCenter | 1 | gerado em | UC12 |
| LoteResiduo | 1 | Destinacao | 0..* | recebe | UC13; 0..* porque uma destinação recusada (UC15 FA2) fica no histórico (RNF02) |
| Destinacao | 0..* | EmpresaReceptora | 1 | realizada por | UC13 |
| Destinacao | 0..* | LicencaAmbiental | 1 | amparada por | UC13, RN02 |
| Usuario | 1 | Destinacao | 0..* | papel *registrante* | UC13 |
| Usuario | 0..1 | Destinacao | 0..* | papel *confirmador* | UC15, RN04 |
| LoteResiduo | 1 | AlertaPrazoDestinacao | 0..* | origina | UC17 |
| Usuario | 1 | RelatorioConformidade | 0..* | papel *autor* | UC18 |
| RelatorioConformidade | 0..* | UnidadeDataCenter | 1..* | abrange | UC18 |

## Tipos

- **Data Types:** `Email`, `CNPJ`, `Quantidade` (valor + `UnidadeMedida`), `Periodo` (início e fim), `Arquivo`, `DateTime` (data e hora).
- **Enumerações:** `Perfil`, `StatusSensor`, `SituacaoMonitoramento`, `EscopoLimite`, `PeriodoLimite`, `TipoOportunidade`, `ClassificacaoResiduo`, `UnidadeMedida`, `StatusLote`, `TipoComprovante`, `FormatoRelatorio`.

## Decisões de modelagem

- **Perfil é enumeração, não generalização de `Usuario`.** São quatro valores fixos (UC02), e Administrador e Diretoria não têm atributos nem associações próprias. O material pede para evitar generalização sem diferença real entre as subclasses. O que diferencia os perfis no modelo são os papéis nas associações.
- **`LoteResiduo` existe antes da `Destinacao`**, como pede o UC12. Depende da pendência "Lote antes da destinação" da página [Casos de Uso](Casos-de-Uso).
- **KPIs (UC19) não viraram classe.** São calculados na hora a partir de leituras, oportunidades e lotes, para o período escolhido, e não são registrados. Se o R10 passar a guardar metas ou histórico de KPIs, entra uma classe para isso.
- **Fora do diagrama por não aparecerem nos casos de uso:** permissões detalhadas (ficam no Keycloak), retificação de leituras (RNF02) e a aplicação de oportunidades de reuso (removida do diagrama de casos de uso).
- **Valores ainda sem definição** (mesma pendência dos casos de uso): os literais de `PeriodoLimite` (`DIARIO` e `MENSAL` são provisórios) e o prazo usado em `LoteResiduo.prazoDestinacao`.

## Código PlantUML

Cole o código em [plantuml.com/plantuml](https://www.plantuml.com/plantuml) ou use a extensão PlantUML do VS Code. O mesmo código está no arquivo [ciclo-azul-classes.puml](https://raw.githubusercontent.com/wiki/fahgundin/ciclo-azul/ciclo-azul-classes.puml).

> As ligações `-[hidden]-` no fim do código só posicionam o pacote Tipos embaixo, em linhas; elas não aparecem no desenho.

```plantuml
@startuml ciclo-azul-classes
' Ciclo Azul (ODS 6) - Diagrama de Classes Conceitual
' Base: casos de uso UC01-UC19 da wiki e material "Diagrama de Classes Conceitual" (APS/UFMT)
' Nivel conceitual: sem metodos, sem visibilidade, sem nomes tecnicos.

skinparam shadowing false
skinparam minClassWidth 170
skinparam defaultFontName Arial
skinparam classAttributeIconSize 0
skinparam nodesep 90
skinparam ranksep 100
skinparam class {
  BackgroundColor #EAF4FB
  BorderColor #2B6CB0
  ArrowColor #2D3748
  FontSize 13
  AttributeFontSize 12
}
skinparam package {
  BorderColor #2B6CB0
  FontSize 13
}
hide circle
hide methods
hide <<enumeration>> empty members
hide <<dataType>> empty members

title Ciclo Azul (ODS 6) - Diagrama de Classes Conceitual

package "Acesso" {
  class Usuario {
    nome: String
    email: Email
    perfil: Perfil
    ativo: Boolean
  }
}

package "Monitoramento de Água" {
  class UnidadeDataCenter {
    codigo: String
    nome: String
    /consumoAtualLitros: Real [0..1]
    /ultimaLeituraEm: DateTime [0..1]
    /situacao: SituacaoMonitoramento
  }
  class SensorIoT {
    identificador: String
    status: StatusSensor
    vinculadoEm: DateTime
  }
  abstract class LeituraConsumo {
    dataHora: DateTime
    consumoLitros: Real
  }
  class LeituraAutomatica
  class LeituraManual {
    registradaEm: DateTime
  }
  class LimiteConsumo {
    escopo: EscopoLimite
    valorLitros: Real
    periodo: PeriodoLimite
    ativo: Boolean
  }
  abstract class Alerta {
    geradoEm: DateTime
    mensagem: String
  }
  class AlertaLimite {
    consumoLitros: Real
    excedenteLitros: Real
  }
  class AlertaPrazoDestinacao {
    diasEmAtraso: Integer
  }
  class OportunidadeReuso {
    tipo: TipoOportunidade
    descricao: String
    economiaEstimadaLitros: Real
    identificadaEm: DateTime
  }
}

package "Resíduos" {
  class TipoResiduo {
    nome: String
    classificacao: ClassificacaoResiduo
    perigoso: Boolean
  }
  class LoteResiduo {
    quantidade: Quantidade
    dataGeracao: Date
    prazoDestinacao: Date
    status: StatusLote
  }
  class Destinacao {
    local: String
    data: Date
    quantidade: Quantidade
    registradaEm: DateTime
    confirmadaEm: DateTime [0..1]
    motivoRecusa: String [0..1]
  }
  class Comprovante {
    tipo: TipoComprovante
    numero: String [0..1]
    arquivo: Arquivo [0..1]
  }
  class EmpresaReceptora {
    razaoSocial: String
    cnpj: CNPJ
  }
  class LicencaAmbiental {
    numero: String
    validade: Date
  }
}

package "Conformidade e Indicadores" {
  class RelatorioConformidade {
    periodo: Periodo
    formato: FormatoRelatorio
    geradoEm: DateTime
  }
}

package "Tipos" {
  class Email <<dataType>> {
    endereco: String
  }
  class CNPJ <<dataType>> {
    numero: String
  }
  class Quantidade <<dataType>> {
    valor: Real
    unidade: UnidadeMedida
  }
  class Periodo <<dataType>> {
    inicio: Date
    fim: Date
  }
  class DateTime <<dataType>> {
    data: Date
    hora: Time
  }
  class Arquivo <<dataType>> {
    nome: String
    formato: String
    tamanhoBytes: Integer
  }

  enum Perfil <<enumeration>> {
    ADMINISTRADOR
    GESTOR_AMBIENTAL
    OPERADOR
    DIRETORIA
  }
  enum StatusSensor <<enumeration>> {
    CONECTADO
    DESCONECTADO
  }
  enum SituacaoMonitoramento <<enumeration>> {
    AO_VIVO
    SEM_DADOS_RECENTES
    SEM_DADOS
  }
  enum EscopoLimite <<enumeration>> {
    GERAL
    UNIDADE
  }
  enum PeriodoLimite <<enumeration>> {
    DIARIO
    MENSAL
  }
  enum TipoOportunidade <<enumeration>> {
    REUSO
    REDUCAO
  }
  enum ClassificacaoResiduo <<enumeration>> {
    METAL_PESADO
    QUIMICO
    OLEO
    OUTRO
  }
  enum UnidadeMedida <<enumeration>> {
    KG
    L
    T
  }
  enum StatusLote <<enumeration>> {
    PENDENTE_DESTINACAO
    AGUARDANDO_CONFIRMACAO
    DESTINADO
  }
  enum TipoComprovante <<enumeration>> {
    MTR
    CDF
    NOTA_FISCAL
    OUTRO
  }
  enum FormatoRelatorio <<enumeration>> {
    PDF
    CSV
  }
}

' ---------- Generalizações
LeituraAutomatica -up-|> LeituraConsumo
LeituraManual -up-|> LeituraConsumo
AlertaLimite -up-|> Alerta
AlertaPrazoDestinacao -up-|> Alerta

' ---------- Composições (o todo tem multiplicidade 1)
Destinacao "1" *-- "1..*" Comprovante : comprova <
EmpresaReceptora "1" *-- "1..*" LicencaAmbiental : detém >

' ---------- Monitoramento de Água
SensorIoT "0..*" -- "1" UnidadeDataCenter : vinculado a >
LeituraConsumo "0..*" -- "1" UnidadeDataCenter : refere-se a >
SensorIoT "1" -- "0..*" LeituraAutomatica : envia >
Usuario "1" -- "0..*" LeituraManual : registra >
Usuario "1" -- "0..*" LimiteConsumo : define >
LimiteConsumo "0..*" -- "0..1" UnidadeDataCenter : aplica-se a >
LimiteConsumo "1" -- "0..*" AlertaLimite : dispara >
AlertaLimite "0..*" -- "0..1" UnidadeDataCenter : refere-se a >
Alerta "0..*" -- "1..* destinatario" Usuario
OportunidadeReuso "0..*" -- "1" UnidadeDataCenter : refere-se a >

' ---------- Resíduos
TipoResiduo "1" -- "0..*" LoteResiduo : classifica >
LoteResiduo "0..*" -- "1" UnidadeDataCenter : gerado em >
LoteResiduo "1" -- "0..*" Destinacao : recebe >
Destinacao "0..*" -- "1" EmpresaReceptora : realizada por >
Destinacao "0..*" -- "1" LicencaAmbiental : amparada por >
Usuario "registrante\n1" -left- "0..*" Destinacao
Usuario "confirmador\n0..1" -left- "0..*" Destinacao
LoteResiduo "1" -- "0..*" AlertaPrazoDestinacao : origina >

' ---------- Conformidade
Usuario "autor\n1" -- "0..*" RelatorioConformidade
RelatorioConformidade "0..*" -- "1..*" UnidadeDataCenter : abrange >
Usuario "0..*" -- "0..*" UnidadeDataCenter : responsável por >

' ---------- Layout (ligações ocultas, só posicionam os tipos embaixo)
LeituraManual -[hidden]down- Email
LeituraAutomatica -[hidden]down- Email
Email -[hidden]right- CNPJ
CNPJ -[hidden]right- Quantidade
Quantidade -[hidden]right- Periodo
Periodo -[hidden]right- Arquivo
Arquivo -[hidden]right- DateTime
Email -[hidden]down- Perfil
Perfil -[hidden]right- StatusSensor
StatusSensor -[hidden]right- SituacaoMonitoramento
SituacaoMonitoramento -[hidden]right- EscopoLimite
EscopoLimite -[hidden]right- PeriodoLimite
PeriodoLimite -[hidden]right- TipoOportunidade
Perfil -[hidden]down- ClassificacaoResiduo
ClassificacaoResiduo -[hidden]right- UnidadeMedida
UnidadeMedida -[hidden]right- StatusLote
StatusLote -[hidden]right- TipoComprovante
TipoComprovante -[hidden]right- FormatoRelatorio
@enduml
```
