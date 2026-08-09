Este documento lista os casos de teste automatizados desenvolvidos com Cypress. A suíte de automação tem como foco a validação de contratos (JSON Schema), a garantia de funcionamento dos fluxos principais (Happy Paths) e a verificação de tratamentos de erro estruturais.

Conforme estabelecido na estratégia de qualidade deste portfólio, **alguns testes falharão intencionalmente** durante a execução da pipeline. Essas falhas evidenciam a eficácia da automação na captura de defeitos injetados na construção da API.

## 1. Domínio: Autenticação (`/auth`)

Cenários focados na garantia de acesso, geração de tokens e integridade dos dados de registro.

| ID | Endpoint | Cenário | Expectativa | Status de Execução |
| :--- | :--- | :--- | :--- | :--- |
| **AT-01** | `POST /login` | Deve realizar login de sucesso com credenciais válidas | Retorno de status `200 OK`. | Passa |
| **AT-02** | `POST /login` | Deve rejeitar login com senha incorreta | Retorno de status `401 Unauthorized`. | Passa |
| **AT-03** | `POST /login` | Deve rejeitar login ao informar e-mail não cadastrado | Retorno de status `401 Unauthorized`. | Passa |
| **AT-04** | `POST /login` | Deve retornar status 400 ao enviar requisição sem senha | Retorno de status `400 Bad Request`. | Passa |
| **AT-05** | `POST /login` | Deve retornar status 400 ao enviar requisição sem e-mail | Retorno de status `400 Bad Request`. | Passa |
| **AT-06** | `POST /login` | Deve retornar status 400 ao enviar corpo da requisição vazio | Retorno de status `400 Bad Request`. | Passa |
| **AT-07** | `POST /register` | Deve criar novo usuário | Retorno de status `201 Created`. | Passa |
| **AT-08** | `POST /register` | Deve bloquear criação de novo usuário com e-mail em uso | Retorno de status `409 Conflict`. | **Falha Detectada (Bug 01)**<br>*Motivo:* API retorna status `200 OK`, violando o padrão REST para criação de recursos. |
| **AT-09** | `POST /register` | Deve retornar status 400 ao enviar requisição sem nome | Retorno de status `400 Bad Request`. | Passa |
| **AT-10** | `POST /register` | Deve retornar status 400 ao enviar requisição sem e-mail | Retorno de status `400 Bad Request`. | Passa |
| **AT-11** | `POST /register` | Deve retornar status 400 ao enviar requisição sem senha | Retorno de status `400 Bad Request`. | Passa |
| **AT-12** | `POST /register` | Deve rejeitar criação de usuário com nome em branco | Retorno de status `400 Bad Request`. | Passa |
| **AT-13** | `POST /register` | Deve rejeitar criação de usuário com e-mail em branco | Retorno de status `400 Bad Request`. | Passa |
| **AT-14** | `POST /register` | Deve rejeitar criação de usuário com senha em branco | Retorno de status `400 Bad Request`. | Passa |

## 2. Domínio: Receitas (`/recipes`)

Cenários de manutenção do recurso principal do sistema, incluindo testes de permissão e paginação.

| ID | Endpoint | Cenário | Expectativa | Status de Execução |
| :--- | :--- | :--- | :--- | :--- |
| **AT-15** | `POST /recipes` | Criar nova receita enviando payload válido com ingredientes | Retorno de status `201 Created` e validação do schema de `Recipe`. | Passa |
_| **AT-16** | `POST /recipes` | Tentar criar receita sem enviar o array de ingredientes | Retorno de status `400 Bad Request` indicando payload incompleto. | Passa |_
_| **AT-17** | `GET /recipes` | Listar receitas com paginação padrão (sem query params) | Retorno de status `200 OK` validando o array de receitas e o objeto de paginação. | Passa |_
_| **AT-18** | `GET /recipes` | Listar receitas com input inválido de paginação (`?page=-1`) | Retorno de status `400 Bad Request` devido a validação de input numérico. | **Falha Detectada (Bug 03)**<br>*Motivo:* API quebra e retorna `500 Internal Server Error`, evidenciando falta de tratamento de exceção. |_
_| **AT-19** | `GET /recipes/:id` | Buscar detalhes de uma receita existente | Retorno de status `200 OK` e validação exata do contrato do objeto retornado. | Passa |_

_## 3. Domínio: Cardápios (`/menus`)_

_Cenários focados no agrupamento de receitas e acesso a recursos protegidos. (Nota: O cálculo das calorias deste domínio será testado manualmente devido à complexidade das permutações no banco)._

_| ID | Endpoint | Cenário | Expectativa | Status de Execução |_
_| :--- | :--- | :--- | :--- | :--- |_
_| **AT-10** | `GET /menus` | Buscar cardápios sem enviar o token de autorização (Header ausente) | Retorno de status `401 Unauthorized`. Garantia de proteção da rota. | Passa |_
_| **AT-11** | `GET /menus` | Buscar cardápios com token JWT expirado ou inválido | Retorno de status `401 Unauthorized` com mensagem de token inválido. | Passa |_
_| **AT-12** | `POST /menus` | Criar cardápio semanal vinculando duas receitas existentes | Retorno de status `201 Created` validando o vínculo correto dos IDs. | Passa |_

---

### Execução e Evidências

Para reproduzir esta suíte de testes e visualizar as falhas apontadas:
1. Certifique-se de que a API esteja rodando em `localhost:3000`.
2. Execute o comando `npm run test:api` ou abra a interface do Cypress via `npm run cypress:open`.
3. Os logs completos das falhas e os prints dos requests/responses estarão documentados na respectiva Issue (ver aba *Issues* deste repositório).