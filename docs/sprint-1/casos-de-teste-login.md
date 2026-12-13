Funcionalidade: Login no SauceDemo

  # Referência Jira: AQDH-1 (CA01)
  Cenário: Login com sucesso utilizando usuário padrão
    Dado que estou na página de login do SauceDemo
    Quando preencho o usuário "standard_user" e a senha "secret_sauce"
    E clico no botão "Login"
    Então sou redirecionado para a página de produtos ("inventory.html")

  # Referência Jira: AQDH-1 (CA02)
  Cenário: Tentativa de login com usuário bloqueado
    Dado que estou na página de login do SauceDemo
    Quando preencho o usuário "locked_out_user" e a senha "secret_sauce"
    E clico no botão "Login"
    Então visualizo a mensagem de erro "Epic sadface: Sorry, this user has been locked out."

  # Referência Jira: AQDH-1 (CA03)
  Cenário: Tentativa de login com senha incorreta
    Dado que estou na página de login do SauceDemo
    Quando preencho o usuário "standard_user" e a senha "senha_errada"
    E clico no botão "Login"
    Então visualizo a mensagem de erro "Epic sadface: Username and password do not match any user in this service"

  # Referência Jira: AQDH-1 (CA03)
  Cenário: Tentativa de login com campos obrigatórios vazios
    Dado que estou na página de login do SauceDemo
    Quando clico no botão "Login" sem preencher usuário e senha
    Então visualizo a mensagem de erro "Epic sadface: Username is required"
