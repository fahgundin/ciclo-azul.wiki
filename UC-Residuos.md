# Pacote Resíduos (UC11–UC17)

[← Casos de Uso](Casos-de-Uso) · [Diagrama](Diagramas-de-Caso-de-Uso)

As descrições seguem o template da disciplina. Em cada fluxo alternativo (FA) estão indicados o passo de origem e o passo de retorno.

## UC11 — Cadastrar Tipo de Resíduo

- **Ator:** Gestor Ambiental.
- **Gatilho:** a operação passa a gerar um resíduo que ainda não está cadastrado.
- **Pré-condição:** Gestor Ambiental autenticado.
- **Fluxo principal:**
  1. O Gestor seleciona "Resíduos" e depois "Novo tipo".
  2. O sistema pede o nome e a classificação (ex.: Metal pesado, Químico).
  3. O Gestor informa os dados e confirma.
  4. O sistema valida os campos obrigatórios.
  5. O sistema salva o tipo e o disponibiliza para o registro de lotes.
- **Pós-condição:** tipo de resíduo disponível para UC12 e UC13.
- **Fluxos alternativos:**
  - FA1 – Classificação não informada (passo 4): o sistema bloqueia o cadastro e exibe "A classificação do resíduo é obrigatória"; retorna ao passo 3.
  - FA2 – Nome não informado (passo 4): o sistema exibe "O nome do resíduo é obrigatório"; retorna ao passo 3.
  - FA3 – Listar tipos (a partir do passo 1): o sistema exibe os tipos cadastrados; encerra.
- **Estereótipo:** «CRUD».
- **Referências:** R07, HU06; `POST/GET /waste-types`; tela `/residuos` (pronta).

## UC12 — Registrar Lote de Resíduo

- **Ator:** Gestor Ambiental.
- **Gatilho:** um lote de resíduo foi gerado e armazenado na unidade.
- **Pré-condição:** o tipo de resíduo está cadastrado (UC11).
- **Fluxo principal:**
  1. O Gestor seleciona "Lotes" e depois "Novo lote".
  2. O sistema pede o tipo de resíduo, a unidade, a quantidade e a data de geração.
  3. O Gestor informa os dados e confirma.
  4. O sistema valida os dados.
  5. O sistema registra o lote com status "Pendente de destinação" e calcula o prazo de destinação.
- **Pós-condição:** lote pendente, disponível para UC13 e monitorado por UC17.
- **Fluxos alternativos:**
  - FA1 – Quantidade menor ou igual a zero (passo 4): o sistema informa o erro; retorna ao passo 3.
- **Referências:** R06, R08, HU08. É um caso de uso derivado: o R08 só faz sentido se o lote existir antes da destinação.

## UC13 — Registrar Destinação de Lote

- **Ator:** Gestor Ambiental.
- **Gatilho:** um lote foi entregue a uma empresa receptora.
- **Pré-condição:** o lote está registrado e pendente (UC12).
- **Fluxo principal:**
  1. O Gestor seleciona um lote pendente e escolhe "Registrar destinação".
  2. O sistema exibe o formulário com local, empresa receptora, nº e validade da licença ambiental, data e quantidade.
  3. O Gestor preenche os dados.
  4. O Gestor anexa o comprovante («include» UC14).
  5. O Gestor confirma.
  6. O sistema valida os campos e verifica se a licença está válida na data da destinação.
  7. O sistema registra a destinação e marca o lote como "Destinado".
- **Pós-condição:** lote "Destinado" e incluído nos relatórios (UC18). O registro não pode ser excluído (RNF02).
- **Fluxos alternativos:**
  - FA1 – Comprovante ausente (passo 6): o sistema exibe "O comprovante de destinação é obrigatório"; retorna ao passo 4.
  - FA2 – Campo obrigatório em branco (passo 6): o sistema destaca o campo; retorna ao passo 3.
  - FA3 – Licença vencida (passo 6): o sistema bloqueia o registro e informa o vencimento; retorna ao passo 3.
  - FA4 – Resíduo perigoso (passo 7): o sistema marca o lote como "Aguardando confirmação", em vez de "Destinado", e notifica os demais Gestores. Este é o ponto de extensão "resíduo perigoso": o fluxo segue para UC15, que conclui a destinação.
  - FA5 – Cancelar (antes do passo 5): nada é gravado; encerra.
- **Include:** UC14 Anexar Comprovante (passo 4).
- **Extend:** recebe UC15 no ponto de extensão "resíduo perigoso" (FA4).
- **Regras:** RN01, RN02, RN04, RNF02.
- **Referências:** R06, HU07; `POST /waste-lots` (no `main`); tela #41.

## UC14 — Anexar Comprovante

- **Ator:** nenhum próprio; é incluído em UC13 e executado pelo Gestor Ambiental.
- **Fluxo principal:**
  1. O Gestor seleciona "Anexar comprovante".
  2. O sistema pede o arquivo (PDF ou imagem) ou o número do documento (ex.: MTR).
  3. O Gestor envia o comprovante.
  4. O sistema valida o formato e associa o comprovante à destinação.
- **Fluxos alternativos:**
  - FA1 – Formato não aceito (passo 4): o sistema informa os formatos aceitos; retorna ao passo 3.
- **Include:** incluído por UC13.
- **Regras:** RN01.
- **Referências:** o backend do R06 aceita hoje apenas uma referência em texto (`proofReference`), sem upload de arquivo.

## UC15 — Confirmar Destinação de Resíduo Perigoso

- **Ator:** Gestor Ambiental (diferente de quem fez o registro).
- **Gatilho:** um lote de resíduo perigoso ficou "Aguardando confirmação" (FA4 de UC13).
- **Fluxo principal:**
  1. O Gestor abre a lista de destinações aguardando confirmação.
  2. O sistema exibe os dados da destinação e o comprovante.
  3. O Gestor confere as informações e seleciona "Confirmar".
  4. O sistema verifica que o Gestor não é o autor do registro.
  5. O sistema marca o lote como "Destinado" e registra quem confirmou.
- **Pós-condição:** lote perigoso "Destinado", com dupla conferência.
- **Fluxos alternativos:**
  - FA1 – Mesmo usuário que registrou (passo 4): o sistema bloqueia a ação e informa que a confirmação exige outro Gestor; encerra.
  - FA2 – Recusar (passo 3): o Gestor informa o motivo e o lote volta a "Pendente de destinação"; encerra.
- **Extend:** estende UC13 no ponto FA4, sob a condição "resíduo classificado como perigoso".
- **Regras:** RN04.
- **Referências:** permissão `waste.confirm` no frontend.

## UC16 — Consultar Destinações

- **Ator:** Gestor Ambiental, Diretoria.
- **Gatilho:** o ator quer conferir para onde foram os resíduos.
- **Pré-condição:** ator autenticado com perfil de Gestor Ambiental ou de Diretoria.
- **Fluxo principal:**
  1. O ator seleciona "Destinações".
  2. O sistema lista os lotes com tipo, status, data, empresa receptora e licença.
  3. O ator filtra por período, tipo ou status.
  4. O ator abre um lote e vê o comprovante.
- **Fluxos alternativos:**
  - FA1 – Operador tenta acessar: o sistema nega o acesso; encerra (RN05).
  - FA2 – Nenhum lote no filtro (passo 3): o sistema informa que não há registros; retorna ao passo 3.
- **Regras:** RN05.
- **Referências:** R06; `GET /waste-lots` (no `main`).

## UC17 — Verificar Prazos de Destinação

- **Ator:** Tempo (inicia); Gestor Ambiental (recebe o alerta).
- **Gatilho:** chega o horário agendado da verificação diária.
- **Fluxo principal:**
  1. O Tempo dispara a verificação.
  2. O sistema busca os lotes com status "Pendente de destinação".
  3. O sistema identifica os lotes com prazo vencido.
  4. O sistema gera um alerta de lote pendente para cada um deles.
  5. O sistema notifica o Gestor Ambiental responsável.
- **Pós-condição:** alertas registrados.
- **Fluxos alternativos:**
  - FA1 – Nenhum lote vencido (passo 3): o sistema não gera alerta; encerra.
- **Referências:** R08, HU08; tela #43. O valor do prazo ainda não foi definido.
