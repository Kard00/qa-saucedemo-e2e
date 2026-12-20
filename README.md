# QA End-to-End: SauceDemo

Projeto de portfólio em **Quality Assurance (QA)** focado na validação completa da aplicação web **SauceDemo**, integrando metodologias ágeis, testes manuais e automação de testes (UI e API).

##  Objetivo do Projeto
Demonstrar na prática o ciclo de vida de testes de software (STLC), garantindo a qualidade das entregas desde o levantamento de requisitos e planejamento no Jira até a execução de suítes automatizadas com JavaScript e Playwright.

---

##  Stack Tecnológica e Ferramentas
* **Gestão Ágil e Bug Tracking:** Jira (Kanban / Scrum)
* **Linguagem:** JavaScript
* **Ambiente de Execução:** Node.js
* **Automação Web (UI):** Playwright
* **Automação e Testes de API:** Postman / Playwright API Testing
* **Inspeção e Evidências Técnicas:** Chrome DevTools (`F12` — Console, Rede e Aplicativo)
* **Versionamento:** Git & GitHub

---

##  Estrutura do Repositório (Branches)
O desenvolvimento deste projeto foi dividido por etapas (Sprints) em branches separadas, consolidando as entregas na branch principal (`main`):

* **`sprint-1-manual`**: Plano de testes, cenários em BDD (Gherkin), casos de teste manuais e relatórios de bugs com evidências técnicas.
* **`sprint-2-automacao-ui`**: Scripts de automação de interface (UI) desenvolvidos com JavaScript e Playwright.
* **`sprint-3-api`**: Testes automatizados de API utilizando Postman e Playwright.

---

##  Gestão de Testes e Bugs (Jira)

O acompanhamento da execução dos testes manuais, rastreabilidade de defeitos e cobertura por perfil de usuário foi gerenciado no Jira utilizando o fluxo:  
`A fazer` → `Pronto para QA` → `Em teste` → `Bug encontrado / Bloqueado` → `Concluído`.

> *Nota: Como o SauceDemo é um ambiente estático de estudos (sem equipe de desenvolvimento para correção de código), as **Histórias de Teste** concluídas foram encerradas após a execução e documentação das evidências, enquanto os **Bugs reais** permanecem abertos em `Bug encontrado / Bloqueado`.*

### Resumo de Cobertura por Usuário

| Card Jira | Perfil Testado | Escopo | Status Final |
| :--- | :--- | :--- | :--- |
| `AQDH-1` | `standard_user` | Autenticação e fluxo principal | Concluído |
| `AQDH-6` | `locked_out_user` | Validação de bloqueio de acesso (comportamento esperado) | Concluído |
| `AQDH-7` | `problem_user` | Imagens, ordenação e fluxo de compra | Concluído (com bugs vinculados) |
| `AQDH-8` | `performance_glitch_user` | Desempenho e tempo de resposta | Concluído (com bugs vinculados) |
| `AQDH-9` | `error_user` | Ações de carrinho, filtros e checkout | Concluído (com bugs vinculados) |
| `AQDH-10` | `visual_user` | Integridade visual e alinhamento de layout | Concluído (com bugs vinculados) |

### Bugs Reportados (Abertos)

| Card Jira | Resumo | Tipo / Prioridade | Impacto / Status |
| :--- | :--- | :--- | :--- |
| `AQDH-2` | `[CATÁLOGO]` Lazy load repete os mesmos produtos indefinidamente no scroll | Bug / Média | Bloqueado |
| `AQDH-3` | `[CATÁLOGO]` Slider não permite clicar ou selecionar o produto exibido | Bug / Média | Bloqueado |
| `AQDH-4` | `[CHECKOUT]` Permite avançar e gerar recibo de `$0.00` com carrinho vazio | Bug / Crítica | Bloqueado |
| `AQDH-5` | `[CATÁLOGO]` Erro de autenticação ao trocar layout para Dynamic Catalog Slider (global) | Bug / Alta | Bloqueado |
| `AQDH-11` | `[SESSÃO]` Carrinho e ações do usuário anterior permanecem salvos no `localStorage` (`cart-contents`) após Logout | Bug / Alta | Bloqueado |
| `AQDH-13` | `[CATÁLOGO]` `Reset App State` zera o carrinho, mas mantém os botões exibindo "Remove" (dessincronia de UI) | Bug / Média | Bloqueado |

### Evidências do Jira

**Quadro (Sprint 1):**
![Quadro Jira - Sprint 1](docs/sprint-1/jira-quadro.png)

**Backlog / Lista de Tickets (12 itens):**
![Backlog Jira - Sprint 1](docs/sprint-1/jira-backlog.png)

* [Relatório exportado do Jira (PDF)](docs/sprint-1/jira.pdf)


---

##  Links e Documentação
* **Quadro Ágil (Jira):** [Acessar Painel do Projeto](https://emprego903.atlassian.net/jira/software/projects/AQDH/boards/2)

* **Sistema Testado:** [SauceDemo](https://www.saucedemo.com/)

