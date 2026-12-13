# Plano de Teste — Sprint 1 (Login)

## 1. Objetivo
Validar manualmente o fluxo de autenticação (Login) da aplicação web SauceDemo (`https://www.saucedemo.com/`), cobrindo os critérios de aceite `CA01`, `CA02` e `CA03` da história `AQDH-1`.

## 2. Escopo
* Login com credenciais válidas (`CA01`)
* Tentativa de login com usuário bloqueado (`CA02`)
* Validação de senha incorreta e campos obrigatórios vazios (`CA03`)

## 3. Ambiente e Ferramentas
* **Aplicação:** SauceDemo Web (`https://www.saucedemo.com/`)
* **Navegador:** Google Chrome (Desktop)
* **Gestão de Testes e Bugs:** Jira (`AQDH`)

## 4. Massa de Dados (Usuários Disponíveis)
* `standard_user` (usuário padrão)
* `locked_out_user` (usuário bloqueado)
* `problem_user` (usuário com defeitos visuais/funcionais)
* `performance_glitch_user` (usuário com lentidão proposital)
* `error_user` e `visual_user`
* **Senha padrão:** `secret_sauce`
