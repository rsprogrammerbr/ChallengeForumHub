# Challenge Fórum Hub API

![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x.x-brightgreen)
![Java](https://img.shields.io/badge/Java-17-blue)
![Maven](https://img.shields.io/badge/Maven-4.0.0-red)
![Status](https://img.shields.io/badge/Status-Concluído-green)

---

## 📖 Sobre o Projeto

O **Fórum Hub** é o back-end de uma aplicação de fórum de discussões, desenvolvido como parte do Challenge de Back-End do programa Oracle Next Education (ONE) em parceria com a Alura. O objetivo é criar uma API RESTful que permita aos usuários criar, ler, atualizar e deletar tópicos de discussão de forma segura e autenticada.

Este projeto demonstra a aplicação prática de conhecimentos em Java e Spring Boot, seguindo as melhores práticas de desenvolvimento de APIs, incluindo segurança com JWT, validações e tratamento de erros.

---

## 🚀 Tecnologias Utilizadas

- **Java 17**: Versão da linguagem Java utilizada no projeto.
- **Spring Boot 3**: Framework principal para a construção da API.
- **Spring Web**: Para a criação de endpoints REST.
- **Spring Security**: Para implementação de autenticação e autorização.
- **Spring Data JPA**: Para a persistência de dados e comunicação com o banco.
- **Maven**: Gerenciador de dependências do projeto.
- **MySQL**: Banco de dados relacional para armazenamento dos dados.
- **Lombok**: Para reduzir código boilerplate (getters, setters, etc.).
- **JWT (Java JWT)**: Para a geração e validação de tokens de autenticação.

---

## ✨ Funcionalidades

A API do Fórum Hub oferece as seguintes funcionalidades:

- **Autenticação**:
  - `POST /login`: Permite que um usuário se autentique e receba um token JWT.
- **Tópicos**:
  - `GET /topicos`: Lista todos os tópicos cadastrados, com paginação.
  - `GET /topicos/{id}`: Exibe os detalhes de um tópico específico.
  - `POST /topicos`: Cria um novo tópico (requer autenticação).
  - `PUT /topicos/{id}`: Atualiza um tópico existente (requer autenticação e que o usuário seja o autor do tópico).
  - `DELETE /topicos/{id}`: Deleta um tópico (requer autenticação e que o usuário seja o autor do tópico).

---

## ⚙️ Como Executar o Projeto Localmente

Siga os passos abaixo para executar a API em sua máquina.

### Pré-requisitos

- [Java 17](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html) ou superior instalado.
- [Maven](https://maven.apache.org/download.cgi) instalado.
- [MySQL](https://dev.mysql.com/downloads/mysql/) (ou outro banco de dados de sua preferência) instalado e em execução.

### Passos

1.  **Clone o repositório:**
    ```bash
    git clone https://github.com/rsprogrammerbr/ChallengeForumHub.git
    cd ChallengeForumHub
    ```

2.  **Configure o banco de dados:**
    - Crie um banco de dados no MySQL com o nome `forumhub_db`.
    - Abra o arquivo `src/main/resources/application.properties` e altere as seguintes propriedades com suas credenciais do MySQL:
      ```properties
      spring.datasource.url=jdbc:mysql://localhost:3306/forumhub_db
      spring.datasource.username=root
      spring.datasource.password=root
      ```
    - **Importante:** Altere `username` e `password` para suas credenciais reais.

3.  **Execute a aplicação:**
    - Utilize o Maven para compilar e executar o projeto:
    ```bash
    mvn spring-boot:run
    ```
    - A API estará disponível em `http://localhost:8080`.

---

## Endpoints da API

### Autenticação

#### `POST /login`

Autentica um usuário e retorna um token JWT.

**Request Body:**
```json
{
  "email": "seuemail@exemplo.com",
  "senha": "suasenha"
}
```

**Success Response (200 OK):**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJBUEkgRm9ydW1IdWIiLCJzdWIiOiJzZXVlbWFpbEBleGVtcGxvLmNvbSIsImV4cCI6MTY3MjYxODQwMH0.exemploDeTokenJWT"
}
```

### Tópicos

#### `GET /topicos`

Lista todos os tópicos de forma paginada.

**Exemplo de Requisição:**
`GET http://localhost:8080/topicos?size=5&page=0&sort=dataCriacao,desc`

#### `POST /topicos`

Cria um novo tópico. Requer um token JWT no cabeçalho `Authorization`.

**Header:**
`Authorization: Bearer seu.token.jwt.aqui`

**Request Body:**
```json
{
  "titulo": "Dúvida sobre Spring Security",
  "mensagem": "Como configuro o SecurityFilter corretamente?",
  "curso": "Spring Boot 3"
}
```

**Success Response (201 Created):**
```json
{
    "id": 1,
    "titulo": "Dúvida sobre Spring Security",
    "mensagem": "Como configuro o SecurityFilter corretamente?",
    "dataCriacao": "2025-08-10T15:12:00.000000",
    "status": "NAO_RESPONDIDO",
    "autor": "Nome do Autor",
    "curso": "Spring Boot 3"
}
```

#### `PUT /topicos/{id}`

Atualiza um tópico. Requer que o usuário autenticado seja o autor.

**Header:**
`Authorization: Bearer seu.token.jwt.aqui`

**Request Body:**
```json
{
  "titulo": "Dúvida sobre Spring Security - Resolvido",
  "mensagem": "Já consegui resolver, obrigado!"
}
```

#### `DELETE /topicos/{id}`

Deleta um tópico. Requer que o usuário autenticado seja o autor.

**Header:**
`Authorization: Bearer seu.token.jwt.aqui`

**Success Response:** `204 No Content`

---

## 👨‍💻 Autor

Este projeto foi desenvolvido por:

**Rodrigo Silva**

- **GitHub:** [@rsprogrammerbr](https://github.com/rsprogrammerbr)
