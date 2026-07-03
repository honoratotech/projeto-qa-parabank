# Projeto de QA: Segurança e Validação de Dados — ParaBank

Este repositório contém o planejamento de testes manuais, regras de negócio e validações de segurança da informação aplicados ao sistema bancário simulado ParaBank.

## 🔒 Abordagem com Foco em Segurança (CIS Controls Básicos)
Tratando-se de um sistema financeiro, a estratégia de testes foi desenhada para mitigar riscos de segurança e garantir a integridade dos dados do usuário. Foram avaliados critérios de autenticação segura, comportamento do sistema diante de acessos inválidos recorrentes e a clareza dos alertas para o cliente sem expor dados sensíveis do servidor.

---

## 📝 Casos de Teste (Test Cases)

### ID: CT-SEC-001 — Bloqueio de Login com Múltiplas Tentativas Incorretas
**Objetivo:** Validar se o sistema possui proteção básica contra ataques de força bruta (tentativas massivas de login).
- **Pré-condição:** Usuário possuir uma conta cadastrada no ParaBank.
- **Passos para execução:**
  1. Inserir o nome de usuário correto no campo *Username*.
  2. Inserir uma senha **incorreta** no campo *Password*.
  3. Clicar no botão *Log In*.
  4. Repetir os passos 2 e 3 por mais 4 vezes seguidas (totalizando 5 tentativas falhas).

- **Resultado Esperado (Segurança & Negócio):** 
  Após a 5ª tentativa inválida, o sistema deve bloquear temporariamente o acesso à conta por segurança, exibir uma mensagem clara orientando o usuário (ex: *"Conta bloqueada temporariamente devido a múltiplas tentativas inválidas. Tente novamente mais tarde"*), e registrar o log de erro no servidor.

---

## 🛠️ Tecnologias e Ferramentas Utilizadas
- **Planejamento:** Casos de teste focados em segurança de autenticação.
- **Plataforma Alvo:** ParaBank (Parasoft).
- **Versionamento:** GitHub para documentação e portfólio de QA.
-
