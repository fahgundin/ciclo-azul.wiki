# Pacote Monitoramento de Água (UC03–UC11)

[← Casos de Uso](Casos-de-Uso) · [Diagrama](Diagrama-de-Casos-de-Uso)

As descrições seguem o template da disciplina. Os fluxos alternativos (FA) indicam o passo de origem e o de retorno.

## UC03 — Vincular Sensor IoT

- **Ator:** Operador, Administrador.
- **Gatilho:** um sensor novo foi instalado em uma unidade de refrigeração.
- **Pré-condição:** ator autenticado.
- **Fluxo principal:**
  1. O ator seleciona "Sensores" e depois "Vincular sensor".
  2. O sistema pede o identificador do sensor e a unidade.
  3. O ator informa os dados e confirma.
  4. O sistema valida o identificador.
  5. O sistema registra o sensor como "Conectado" e passa a aceitar as leituras dele.
- **Pós-condição:** sensor vinculado à unidade.
- **Fluxos alternativos:**
  - FA1 – Identificador inválido (passo 4): o sistema informa o erro; retorna ao passo 3.
  - FA2 – Sensor já vinculado (passo 4): o sistema informa a unidade atual do sensor; encerra.
- **Referências:** R04, HU02; `POST /sensors`; tela #39.

## UC04 — Registrar Leitura de Consumo (abstrato)

Caso de uso geral que registra um valor de consumo de água (litros) associado a uma unidade e a um instante. Ele não é executado diretamente: quem o realiza são suas especializações, UC05 e UC06. Todas as leituras alimentam o histórico, o tempo real (UC07) e os relatórios.

- **Pós-condição:** leitura gravada no histórico, sem possibilidade de exclusão (RNF02).
- **Ponto de extensão:** "após gravar a leitura", usado por UC09.
- **Generalização:** supercaso de UC05 e UC06.
- **Referências:** R04.

## UC05 — Enviar Leitura Automática

- **Ator:** Sensor IoT.
- **Gatilho:** o intervalo de medição do sensor é atingido.
- **Pré-condição:** sensor vinculado a uma unidade (UC03).
- **Fluxo principal:**
  1. O Sensor IoT publica a leitura (unidade, valor, data e hora) no tópico MQTT da unidade.
  2. O sistema valida o formato da mensagem.
  3. O sistema descarta mensagens repetidas.
  4. O sistema grava a leitura.
  5. O sistema envia a leitura aos painéis abertos, em tempo real.
- **Pós-condição:** leitura gravada e exibida.
- **Fluxos alternativos:**
  - FA1 – Mensagem inválida (passo 2): o sistema descarta a mensagem e registra o erro em log; encerra.
  - FA2 – Leitura duplicada (passo 3): o sistema ignora a mensagem; encerra.
- **Generalização:** especializa UC04.
- **Referências:** R04; `docs/contrato-iot.md`; ADR 0003 (MQTT).

## UC06 — Registrar Leitura Manual

- **Ator:** Operador.
- **Gatilho:** a unidade não tem sensor e o operador fez a leitura do hidrômetro.
- **Pré-condição:** Operador autenticado.
- **Fluxo principal:**
  1. O Operador seleciona "Registrar leitura manual".
  2. O sistema pede a unidade, a data e o consumo em litros.
  3. O Operador informa os dados e confirma.
  4. O sistema valida os dados.
  5. O sistema grava a leitura como "manual" e a exibe no histórico da unidade.
- **Pós-condição:** leitura gravada no histórico.
- **Fluxos alternativos:**
  - FA1 – Valor inválido ou data futura (passo 4): o sistema destaca o campo; retorna ao passo 3.
- **Generalização:** especializa UC04.
- **Referências:** R04, HU02; `POST /water-readings/manual`; tela #39.

## UC07 — Monitorar Consumo em Tempo Real

- **Ator:** Operador, Gestor Ambiental.
- **Gatilho:** o ator quer acompanhar o consumo das unidades.
- **Pré-condição:** ator autenticado.
- **Fluxo principal:**
  1. O ator seleciona "Água".
  2. O sistema exibe as unidades com o consumo atual e o horário da última leitura.
  3. O ator seleciona uma unidade.
  4. O sistema exibe o painel da unidade e atualiza o valor a cada nova leitura recebida.
- **Fluxos alternativos:**
  - FA1 – Unidade sem leitura há mais de 15 minutos (passos 2 e 4): o sistema sinaliza a unidade como "Sem dados recentes" e o fluxo continua.
  - FA2 – Nenhuma unidade com leituras (passo 2): o sistema informa que não há dados; encerra.
- **Referências:** R05, HU03; `GET /water-status` + WebSocket; tela #40.

## UC08 — Definir Limites de Consumo

- **Ator:** Gestor Ambiental.
- **Gatilho:** o gestor quer controlar o consumo de uma unidade ou o consumo total.
- **Pré-condição:** Gestor Ambiental autenticado.
- **Fluxo principal:**
  1. O Gestor seleciona "Limites" e depois "Novo limite".
  2. O sistema pede o escopo (geral ou uma unidade), o valor em litros e o período.
  3. O Gestor informa os dados e confirma.
  4. O sistema valida e salva o limite.
  5. O sistema passa a comparar as novas leituras com o limite.
- **Pós-condição:** limite ativo.
- **Fluxos alternativos:**
  - FA1 – Editar limite (a partir do passo 1): o Gestor altera o valor; o sistema salva e encerra.
  - FA2 – Remover limite (a partir do passo 1): o sistema pede confirmação, desativa o limite e encerra.
  - FA3 – Valor menor ou igual a zero (passo 4): o sistema informa o erro; retorna ao passo 3.
  - FA4 – Já existe limite para o mesmo escopo e período (passo 4): o sistema pergunta se deve substituí-lo; se a resposta for não, retorna ao passo 3.
- **Estereótipo:** «CRUD».
- **Referências:** R03, HU04; tela #43.

## UC09 — Alertar Limite Ultrapassado

- **Ator:** Gestor Ambiental e Operador da unidade (recebem o alerta).
- **Gatilho:** uma leitura é gravada (ponto de extensão de UC04).
- **Pré-condição:** existe um limite ativo, geral ou para a unidade (UC08).
- **Fluxo principal:**
  1. O sistema soma o consumo da unidade no período do limite.
  2. O sistema verifica que o total ultrapassou o limite.
  3. O sistema gera um alerta com a unidade, o consumo, o limite e o excedente.
  4. O sistema notifica o Gestor Ambiental e o Operador responsável pela unidade.
- **Pós-condição:** alerta registrado e visível aos dois perfis.
- **Fluxos alternativos:**
  - FA1 – Alerta já emitido no mesmo período (passo 3): o sistema atualiza o alerta existente em vez de criar outro; encerra.
- **Extend:** estende UC04 Registrar Leitura de Consumo, sob a condição "consumo acima do limite".
- **Regras:** RN03.
- **Referências:** R03, HU04; tela #43.

## UC10 — Consultar Oportunidades de Reuso

- **Ator:** Gestor Ambiental.
- **Gatilho:** o gestor quer reduzir o consumo de água potável.
- **Pré-condição:** Gestor Ambiental autenticado.
- **Fluxo principal:**
  1. O Gestor seleciona "Reuso" e escolhe uma unidade.
  2. O sistema analisa o histórico de consumo da unidade.
  3. O sistema lista as oportunidades de redução ou reuso, cada uma com a economia estimada.
  4. O Gestor consulta os detalhes de uma oportunidade.
- **Fluxos alternativos:**
  - FA1 – Histórico insuficiente (passo 2): o sistema informa que não há histórico suficiente para gerar recomendações; encerra.
- **Estereótipo:** «relatório».
- **Ponto de extensão:** "ao consultar uma oportunidade" (passo 4), usado por UC11.
- **Referências:** R02, HU05; tela #44.

## UC11 — Aplicar Oportunidade de Reuso

- **Ator:** Gestor Ambiental.
- **Gatilho:** o gestor decide adotar uma das oportunidades sugeridas.
- **Fluxo principal:**
  1. O Gestor seleciona "Aplicar" na oportunidade aberta.
  2. O sistema pede a data de início e uma observação.
  3. O Gestor confirma.
  4. O sistema marca a oportunidade como "Aplicada" e passa a acompanhar a economia real.
- **Pós-condição:** oportunidade aplicada; a economia passa a contar nos KPIs (UC20).
- **Fluxos alternativos:**
  - FA1 – Descartar oportunidade (passo 1): o Gestor informa o motivo; o sistema marca a oportunidade como "Descartada" e encerra.
- **Extend:** estende UC10, no ponto "ao consultar uma oportunidade".
- **Referências:** R02; permissão `insights.apply` no frontend.
