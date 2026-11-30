# Baozi Store API

## Sobre o projeto

Projeto acadêmico desenvolvido para o curso de Análise e Desenvolvimento de Sistemas da UNINTER.

A Baozi Store é uma loja fictícia especializada na venda de pães chineses cozidos no vapor. A API REST permite cadastrar, consultar e excluir clientes, produtos e pedidos.

## Tecnologias utilizadas

- Java
- Spring Boot
- Spring Data JPA
- MySQL
- Maven
- Postman
- Git e GitHub
- Visual Studio Code

## Funcionalidades

- Cadastro de clientes, produtos e pedidos.
- Listagem de registros.
- Consulta por ID.
- Exclusão de registros.
- Integração com banco de dados MySQL.

## Endpoints da API

| Método | Endpoint | Função |
|---|---|---|
| POST | /clientes | Cadastrar cliente |
| GET | /clientes | Listar clientes |
| GET | /clientes/{id} | Consultar cliente |
| DELETE | /clientes/{id} | Excluir cliente |
| POST | /produtos | Cadastrar produto |
| GET | /produtos | Listar produtos |
| GET | /produtos/{id} | Consultar produto |
| DELETE | /produtos/{id} | Excluir produto |
| POST | /pedidos | Cadastrar pedido |
| GET | /pedidos | Listar pedidos |
| GET | /pedidos/{id} | Consultar pedido |
| DELETE | /pedidos/{id} | Excluir pedido |

## Como executar

1. Clone o repositório.
2. Abra o projeto no VS Code.
3. Configure o banco de dados MySQL conforme o arquivo application.properties.
4. Configure a variável de ambiente DB_PASSWORD.
5. Execute a aplicação Spring Boot.
6. Acesse a API pelo endereço http://localhost:8080 utilizando o Postman.

## Testes

Os 12 endpoints foram testados utilizando o Postman, com sucesso nas operações de cadastro, consulta e exclusão.

## Finalidade

Projeto desenvolvido para fins acadêmicos, aplicando conceitos de desenvolvimento de APIs REST e integração com banco de dados.
