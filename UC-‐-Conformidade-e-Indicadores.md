# Pacote Conformidade e Indicadores (UC19–UC20)

[← Casos de Uso](Casos-de-Uso) · [Diagrama](Diagramas-de-Casos-de-Uso)

As descrições seguem o template da disciplina. Cada fluxo alternativo (FA) indica o passo de origem e o passo de retorno.

## UC19 — Gerar Relatório de Conformidade

- **Ator:** Gestor Ambiental.
- **Gatilho:** prazo de prestação de contas a um órgão fiscalizador.
- **Pré-condição:** Gestor Ambiental autenticado.
- **Fluxo principal:**
  1. O Gestor seleciona "Relatórios".
  2. O sistema pede o período, as unidades e o formato (PDF ou CSV).
  3. O Gestor informa os filtros e confirma.
  4. O sistema reúne o consumo de água e as destinações do período.
  5. O sistema gera o arquivo e o disponibiliza para download.
- **Pós-condição:** relatório gerado e registrado no histórico.
- **Fluxos alternativos:**
  - FA1 – Período sem dados (passo 4): o sistema informa que não há registros no período e retorna ao passo 3.
  - FA2 – Período inválido (passo 3): o sistema informa o erro e retorna ao passo 3.
- **Estereótipo:** «relatório».
- **Referências:** R09, HU09; tela #42.

## UC20 — Visualizar Dashboard de KPIs

- **Ator:** Diretoria.
- **Gatilho:** acompanhamento periódico dos resultados ambientais.
- **Pré-condição:** Diretoria autenticada.
- **Fluxo principal:**
  1. A Diretoria seleciona "Painel".
  2. O sistema exibe os KPIs: % de reuso, água economizada e % de resíduos destinados corretamente.
  3. A Diretoria escolhe um período (ex.: último trimestre).
  4. O sistema recalcula os KPIs considerando apenas os dados desse período.
- **Fluxos alternativos:**
  - FA1 – Sem dados no período (passo 4): o sistema exibe os KPIs zerados, com um aviso, e retorna ao passo 3.
- **Estereótipo:** «relatório».
- **Referências:** R10, HU10; tela #45.
