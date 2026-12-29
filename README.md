# Sistema Livraria — Back-End

![Preview do Sistema Livraria](./src/Screenshots/preview.png)

API REST de um sistema de livraria, feita em Java com Spring Boot e MySQL. É o back-end do projeto full stack desenvolvido individualmente por [Jayme Santos](https://github.com/jaime2003santos25-hash); a interface fica em [Sistema-Livraria-FrontEnd](https://github.com/jaime2003santos25-hash/Sistema-Livraria-FrontEnd).

## O problema

Gerenciar o acervo de uma livraria com uma API organizada — separando controller, modelo e acesso a dados — e expor os livros para um front-end React consumir via HTTP, em vez de dados fixos na tela.

## Funcionalidades

- Listagem de livros do acervo via API REST
- Livros com título, autor, preço e categoria
- Persistência em MySQL, com acesso a dados via JDBC (DAO)
- CORS configurado para o front-end local (`http://localhost:5173`)

## Stack

- Java 17
- Spring Boot 3.3.0 (Spring Web e Spring JDBC)
- MySQL (driver `mysql-connector-j`)
- Maven (wrapper incluído no repositório)

## Estrutura

```text
Sistema-Livraria-Back-End/
├── src/
│   ├── main/java/       # controller REST, modelo Livro, DAO e conexão
│   ├── main/resources/  # application.properties
│   └── test/            # testes
├── pom.xml
└── mvnw                 # Maven Wrapper
```

## Como rodar

Pré-requisitos: JDK 17 ou superior e MySQL Server.

1. Crie o banco de dados no MySQL e ajuste as configurações de conexão em `src/main/resources/application.properties` para o seu ambiente local.
2. Na raiz do projeto, suba a API:

```bash
./mvnw spring-boot:run
```

A API fica disponível em `http://localhost:8080`.

Para rodar os testes:

```bash
./mvnw test
```

> Os deploys antigos deste projeto não estão mais no ar. Para ver o sistema completo, rode este back-end e o [front-end](https://github.com/jaime2003santos25-hash/Sistema-Livraria-FrontEnd) localmente.

## Endpoint da API

| Método | Endpoint | Descrição |
|---|---|---|
| GET | `/livros` | Lista todos os livros do acervo |

## Modelo de dados

### Livro

| Campo | Tipo | Descrição |
|---|---|---|
| `idLivros` | INT | Identificador do livro (chave primária) |
| `titulo` | VARCHAR | Título do livro |
| `autor` | VARCHAR | Autor do livro |
| `preco` | DECIMAL | Preço do livro |
| `categoria` | VARCHAR | Categoria do livro |

## Autor

Projeto desenvolvido individualmente por [Jayme Santos](https://github.com/jaime2003santos25-hash), do modelo de dados à integração com o front-end.

## Aprendizados

Modelagem de entidades e do banco, construção de endpoints REST, acesso a dados com JDBC/DAO, configuração de CORS e integração completa entre front-end e back-end.

## Próximos passos

- Remover a pasta `node_modules/` versionada e revisar o `.gitignore`
- Ampliar os endpoints (cadastro, edição e exclusão de livros)
- Validação de entrada e tratamento de erros
- Documentação da API com Swagger/OpenAPI

## Licença

MIT
