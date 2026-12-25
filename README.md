# Semeando

API REST do backend Semeando, um quiz de educação sobre energia sustentável e práticas ecológicas.

O serviço expõe CRUD para usuários, níveis, perguntas, opções e respostas. As respostas incluem links HATEOAS. A documentação interativa é gerada com Springdoc OpenAPI.

## Stack

- Java 17
- Spring Boot 3.3.5 (Web, Data JPA, Validation, HATEOAS, Actuator)
- Oracle Database (`ojdbc11`)
- Springdoc OpenAPI 2.2.0
- Maven (wrapper incluso)
- Docker

## Modelo

| Recurso | Campos principais |
| --- | --- |
| Usuário | nome, e-mail, ranking (`A`, `B`, `C`), streak, bio |
| Level | título, descrição, dificuldade (`Facil`, `Medio`, `Dificil`) |
| Pergunta | texto, tipo (`MULTIPLA_ESCOLHA`, `VERDADEIRO_FALSO`), nível |
| Opção | texto e indicador de resposta correta, chave composta com a pergunta |
| Resposta | usuário, pergunta e opção escolhida |

Leituras usam Spring Data JPA. Criação, atualização e exclusão chamam stored procedures Oracle (`inserir_*`, `atualizar_*`, `deletar_*`).

## Pré-requisitos

- JDK 17
- Maven 3.9+ ou `./mvnw`
- Oracle Database acessível, com o schema e as stored procedures usadas pela aplicação
- Docker e Docker Compose, para execução em container

## Configuração

A conexão JDBC fica em `src/main/resources/application.yml`. Sobrescreva host, usuário e senha com variáveis de ambiente; não grave credenciais no repositório.

```bash
export SPRING_DATASOURCE_URL=jdbc:oracle:thin:@<HOST>:<PORTA>:<SID>
export SPRING_DATASOURCE_USERNAME=<USUARIO>
export SPRING_DATASOURCE_PASSWORD=<SENHA>
```

A aplicação escuta na porta `8080`.

## Executar localmente

```bash
git clone https://github.com/rbll0/semeando-spring.git
cd semeando-spring
./mvnw spring-boot:run
```

Para gerar e executar o JAR:

```bash
./mvnw clean package
java -jar target/spring-semeando-0.0.1-SNAPSHOT.jar
```

## Docker

O `Dockerfile` faz build multi-stage com Maven e Temurin 17. O `docker-compose.yml` sobe apenas o serviço da API na porta `8080`.

```bash
docker build -t semeando-backend .
docker run --rm -p 8080:8080 \
  -e SPRING_DATASOURCE_URL=jdbc:oracle:thin:@<HOST>:<PORTA>:<SID> \
  -e SPRING_DATASOURCE_USERNAME=<USUARIO> \
  -e SPRING_DATASOURCE_PASSWORD=<SENHA> \
  semeando-backend
```

```bash
docker compose up --build
```

Imagem publicada no Docker Hub: [whodatgu/semeando-backend](https://hub.docker.com/r/whodatgu/semeando-backend)

```bash
docker pull whodatgu/semeando-backend
docker run -d -p 8080:8080 --name semeando-backend \
  -e SPRING_DATASOURCE_URL=jdbc:oracle:thin:@<HOST>:<PORTA>:<SID> \
  -e SPRING_DATASOURCE_USERNAME=<USUARIO> \
  -e SPRING_DATASOURCE_PASSWORD=<SENHA> \
  whodatgu/semeando-backend:latest
```

## API

Base URL local: `http://localhost:8080`

### Usuários

| Método | Caminho | Descrição |
| --- | --- | --- |
| `GET` | `/usuarios` | Lista usuários |
| `GET` | `/usuarios/{id}` | Busca usuário por ID |
| `POST` | `/usuarios` | Cria usuário |
| `PUT` | `/usuarios/{id}` | Atualiza usuário |
| `DELETE` | `/usuarios/{id}` | Remove usuário |

### Levels

| Método | Caminho | Descrição |
| --- | --- | --- |
| `GET` | `/levels` | Lista níveis |
| `GET` | `/levels/{id}` | Busca nível por ID |
| `GET` | `/levels/paginados` | Lista níveis com paginação |
| `POST` | `/levels` | Cria nível |
| `PUT` | `/levels/{id}` | Atualiza nível |
| `DELETE` | `/levels/{id}` | Remove nível |

### Perguntas

| Método | Caminho | Descrição |
| --- | --- | --- |
| `GET` | `/perguntas` | Lista perguntas |
| `GET` | `/perguntas/{id}` | Busca pergunta por ID |
| `GET` | `/perguntas/paginadas` | Lista perguntas com paginação |
| `GET` | `/perguntas/level/{levelId}` | Lista perguntas de um nível |
| `GET` | `/perguntas/level/{levelId}/paginadas` | Lista perguntas de um nível com paginação |
| `POST` | `/perguntas` | Cria pergunta |
| `PUT` | `/perguntas/{id}` | Atualiza pergunta |
| `DELETE` | `/perguntas/{id}` | Remove pergunta |

### Opções

| Método | Caminho | Descrição |
| --- | --- | --- |
| `GET` | `/opcoes` | Lista opções |
| `GET` | `/opcoes/{idOpcao}/{idPergunta}` | Busca opção pela chave composta |
| `GET` | `/opcoes/pergunta/{perguntaId}` | Lista opções de uma pergunta |
| `GET` | `/opcoes/pergunta/{idPergunta}/paginadas` | Lista opções de uma pergunta com paginação |
| `POST` | `/opcoes` | Cria opção |
| `PUT` | `/opcoes/{idOpcao}/{idPergunta}` | Atualiza opção |
| `DELETE` | `/opcoes/{idOpcao}/{idPergunta}` | Remove opção |

### Respostas

| Método | Caminho | Descrição |
| --- | --- | --- |
| `GET` | `/respostas` | Lista respostas |
| `GET` | `/respostas/{id}` | Busca resposta por ID |
| `GET` | `/respostas/usuario/{usuarioId}` | Lista respostas de um usuário |
| `POST` | `/respostas` | Registra resposta |
| `PUT` | `/respostas/{id}` | Atualiza resposta |
| `DELETE` | `/respostas/{id}` | Remove resposta |

## Documentação

- Swagger UI: [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html)
- Coleção Postman: [`documents/postman/Semeando.postman_collection.json`](./documents/postman/Semeando.postman_collection.json)

## Demo

- [Funcionamento do sistema](https://youtu.be/GHnYeJumo4I?si=XWzEjtLAFubVTWo5)
- [Pitch](https://youtu.be/2831rhYpYQ0?si=T2Waxls__MBjiVh9)
- [Deploy](https://youtu.be/Zy_C5ZDuyLw?si=gju3WlXNxgGvj3X_)
