# Projeto de QA: Auditoria de Segurança, Usabilidade e Validação — ParaBank

Este repositório documenta a estratégia, o planejamento e os resultados da execução de testes manuais aplicados ao sistema bancário simulado ParaBank. O foco principal da abordagem foi avaliar a resiliência do sistema diante de falhas de segurança, validação de entradas (inputs) e comportamentos induzidos pelo usuário.

---

## 🧠 Abordagem Estratégica e Comportamental
Tratando-se de uma aplicação financeira, o planejamento de testes foi estruturado para avaliar como o sistema lida com o comportamento sob estresse (cliques múltiplos por impulso), integridade de dados na criação de contas e vulnerabilidades críticas de autenticação, alinhando critérios básicos de segurança de dados com as expectativas de usabilidade (UX).

---

## 📝 Casos de Teste Executados e Resultados Reais

### CT-001 — Autenticação Segura e Tentativas de Força Bruta
- **Objetivo:** Verificar se o sistema bloqueia acessos após múltiplas tentativas de login com senhas incorretas consecutivas.
- **Passos:** Inserir um usuário válido e preencher senhas incorretas por 5 vezes consecutivas.
- **Resultado Esperado:** O sistema deveria bloquear temporariamente a conta ou exigir uma validação extra (CAPTCHA).
- **Resultado Obtido:** O sistema reteve visualmente o nome do usuário digitado no campo (boa usabilidade), porém **permitiu tentativas infinitas de login**, sem aplicar travas de segurança.
- **Status:** ❌ REPROVADO (Vulnerabilidade a ataques de força bruta).

### CT-002 — Validação de Campos e Cadastro de Clientes
- **Objetivo:** Avaliar o comportamento do formulário de registro (*Register*) com dados vazios, senhas divergentes ou dados fictícios.
- **Passos:** 
  1. Tentar fazer login sem preencher usuário e senha.
  2. Tentar registrar uma nova conta informando senhas diferentes nos campos *Password* e *Confirm*.
  3. Preencher campos obrigatórios de endereço e documento com dados inválidos/falsos.
- **Resultado Obtido:** O sistema barrou o login em branco solicitando o username e impediu o cadastro com senhas divergentes. No entanto, o sistema **aceitou formatos inválidos de dados (como ruas e números de documentos inexistentes)** devido à ausência de integração com APIs de validação cadastral ou máscaras de dados seguras.
- **Status:** ⚠️ PARCIALMENTE APROVADO (Apresenta travas básicas na interface, mas carece de regras de negócio estritas para validação de identidade).

### CT-003 — Tratamento de Exceções em Transferência de Fundos (Saldo Infinito)
- **Objetivo:** Verificar se o sistema trata de forma segura tentativas de transferência de valores superiores ao saldo disponível em conta.
- **Passos:** Acessar a opção *Transfer Funds* e solicitar uma transferência com valor muito acima do saldo atual da conta.
- **Resultado Obtido:** O sistema impediu a transferência ilegal, porém **o servidor sofreu uma falha interna e exibiu uma página de erro genérica** (`An internal error has occurred and has been logged`), demonstrando falta de tratamento adequado de exceções no back-end.
- **Status:** ❌ REPROVADO (Experiência do usuário prejudicada por erro genérico do servidor).

### CT-004 — Concorrência de Cliques por Impulso (Criação de Contas)
- **Objetivo:** Analisar o comportamento da aplicação quando o usuário clica repetidamente no botão de submissão devido à lentidão ou ansiedade.
- **Passos:** Na aba de criação de conta, clicar de forma rápida e consecutiva (3 a 4 vezes) no botão de confirmação.
- **Resultado Obtido:** O sistema falhou ao tratar a concorrência e **gerou duas contas correntes idênticas duplicadas**, dividindo e transferindo as taxas de saldo mínimo automático para cada uma delas no banco de dados.
- **Status:** ❌ REPROVADO (Falha em travar o botão de submissão na interface para evitar requisições duplicadas).

### CT-005 — Encerramento de Sessão e Segurança de Cache (Log Out)
- **Objetivo:** Garantir que os dados do usuário fiquem inacessíveis após o encerramento manual da sessão.
- **Passos:** Clicar no botão *Log Out* e, ao retornar à tela inicial, utilizar a seta de retroceder (voltar) do navegador de internet.
- **Resultado Obtido:** O navegador **recarregou a área interna da conta logada**, permitindo visualização de saldos e menus sem exigir uma nova autenticação.
- **Status:** ❌ REPROVADO (Falha de segurança crítica; tokens de sessão e cache do navegador não são limpos no encerramento).

---

## 🛠️ Tecnologias e Metodologias Aplicadas
- **Técnica:** Testes Funcionais Manuais, Caixa Preta (Black-box Testing) e Avaliação de Usabilidade (UX).
- **Abordagem de Segurança:** Análise de integridade de sessões e controle de concorrência.
- **Ambiente de Testes:** ParaBank Online Banking Platform.
-
