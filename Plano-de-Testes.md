## 1. Introdução e Objetivo
Este documento define a estratégia, o escopo e os processos de qualidade aplicados à **API de Gerenciamento de Receitas e Cardápios**. 

O objetivo principal deste plano é garantir que a API cumpra seus contratos de comunicação (Swagger/OpenAPI), mantenha a integridade das regras de negócio (como cálculos de calorias) e assegure a proteção dos dados dos usuários através da validação rigorosa de autenticação e autorização (JWT).

## 2. Escopo de Testes

### ✅ O que será testado (In Scope)
*   **Testes de Contrato:** Validação dos schemas de requisição e resposta conforme documentação Swagger.
*   **Testes Funcionais:** Validação das operações de CRUD (Create, Read, Update, Delete) para as entidades `User`, `Recipe` e `Menu`.
*   **Testes de Regras de Negócio:** Cálculos dinâmicos, como a soma de calorias ao montar um cardápio semanal.
*   **Testes de Segurança (Básico):** Validação de autenticação de rotas privadas e verificação de autorização.
*   **Testes de Validação de Input:** Comportamento da API ao receber dados inválidos, nulos ou fora do limite (ex: paginação).

### ❌ O que NÃO será testado (Out of Scope)
*   Testes de Interface Gráfica (Frontend/Mobile).
*   Testes de Carga, Stress ou Performance (fora do escopo da sprint atual).
*   Testes Unitários em nível de código (responsabilidade coberta pelos desenvolvedores backend).

## 3. Estratégia de Testes

A abordagem adotada combina automação para testes de regressão e testes exploratórios manuais para cenários complexos e segurança.

| Tipo de Teste | Ferramenta | Foco Principal |
| :--- | :--- | :--- |
| **Automação de API** | Cypress (`cy.request`) | Caminhos felizes, validação de status code esperados e contratos de payload. |
| **Testes Manuais** | Postman / Insomnia | Fluxos de erro, testes de limite (Boundary Value Analysis) e injeção de falhas. |
| **Exploratório/Segurança**| Swagger UI / Postman | Testes de manipulação de tokens, quebra de isolamento de dados e regras de negócio matemáticas. |

## 4. Ambiente de Testes
*   **Servidor:** Localhost (Node.js) - Porta `3000`

## 5. Gestão de Defeitos (Bug Tracking)
Os defeitos encontrados durante a execução deste plano serão documentados na aba **Issues** deste repositório.

## 6. Critérios de Aceitação (Definition of Done - DoD)
A fase de testes será considerada concluída quando:
1. 100% dos cenários automatizados descritos no mapeamento de testes estiverem implementados e rodando na pipeline (ou localmente).
2. Todos os endpoints documentados no Swagger possuírem ao menos 1 teste positivo e 1 teste negativo.
3. Todos os bugs críticos/altos identificados durante os testes exploratórios estiverem reportados nas Issues com evidências (logs/prints).