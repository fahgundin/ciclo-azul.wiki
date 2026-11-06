# Pacote Acesso (UC01–UC02)

[← Casos de Uso](Casos-de-Uso) · [Diagrama](Diagrama-de-Casos-de-Uso)

As descrições seguem o template da disciplina: Nome, Ator, Gatilho, Pré-condição, Fluxo Principal, Pós-condição, Fluxos Alternativos, Estereótipos/Include/Extend/Generalização, Regras e Referências. Os campos opcionais sem conteúdo foram omitidos. Cada fluxo alternativo (FA) indica o passo de origem e o passo de retorno.

## UC01 — Autenticar-se

- **Ator:** Usuário (qualquer perfil); Keycloak (secundário).
- **Gatilho:** o usuário abre o sistema sem sessão ativa.
- **Fluxo principal:**
  1. O Usuário acessa o Ciclo Azul.
  2. O sistema redireciona para a tela de login do Keycloak.
  3. O Usuário informa e-mail e senha.
  4. O Keycloak valida as credenciais e devolve um token com o perfil do usuário.
  5. O sistema exibe o menu apenas com as funcionalidades permitidas ao perfil.
- **Pós-condição:** sessão ativa, com as permissões do perfil.
- **Fluxos alternativos:**
  - FA1 – Credenciais inválidas (passo 4): o Keycloak exibe um erro; volta ao passo 3.
  - FA2 – Perfil sem nenhuma tela disponível (passo 5): o sistema exibe "Em construção"; o caso de uso se encerra.
- **Regras:** RNF01 (autenticação e controle de acesso por perfil).
- **Referências:** ADR 0004 (Keycloak); `frontend/src/core/auth`.

## UC02 — Gerenciar Usuários e Perfis

- **Ator:** Administrador; Keycloak (secundário).
- **Gatilho:** uma pessoa entra na equipe, muda de função ou sai.
- **Pré-condição:** Administrador autenticado.
- **Fluxo principal (cadastrar):**
  1. O Administrador seleciona "Usuários" e depois "Novo usuário".
  2. O sistema exibe o formulário: nome, e-mail e perfil (Administrador, Gestor Ambiental, Operador ou Diretoria).
  3. O Administrador preenche os dados e confirma.
  4. O sistema valida os dados e cria o usuário no Keycloak com o perfil escolhido.
  5. O sistema exibe o novo usuário na lista.
- **Pós-condição:** usuário criado, com acesso apenas às funcionalidades do seu perfil.
- **Fluxos alternativos:**
  - FA1 – Editar o perfil de um usuário (a partir do passo 1): o Administrador escolhe um usuário e altera o perfil; o sistema salva e o caso de uso se encerra.
  - FA2 – Desativar usuário (a partir do passo 1): o sistema pede confirmação e bloqueia o acesso; o caso de uso se encerra. Não há exclusão física (RNF02).
  - FA3 – E-mail já cadastrado (passo 4): o sistema informa a duplicidade; volta ao passo 3.
  - FA4 – Acesso não autorizado: um usuário sem perfil de Administrador tenta abrir a tela; o sistema exibe "Você não tem permissão para acessar esta funcionalidade" e o caso de uso se encerra.
- **Estereótipo:** «CRUD».
- **Regras:** RNF01.
- **Referências:** R01, HU01; tela #46.
