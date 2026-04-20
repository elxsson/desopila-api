# desopila-api

API REST para gerenciamento da sala de música de uma instituição de ensino. Permite controle de reservas, consulta de disponibilidade de horários e gestão de instrumentos, com controle de acesso baseado em papéis de usuário.

## Tecnologias

- **Kotlin** + **Spring Boot 3.x**
- **Spring Security** com autenticação JWT
- **Spring Data JPA** + **PostgreSQL 16**
- **Docker** + **Docker Compose**
- **Gradle** (Kotlin DSL)

## Pré-requisitos

- JDK 21
- Docker e Docker Compose

## Como rodar

**1. Clone o repositório**

```bash
git clone https://github.com/seu-usuario/desopila-api.git
cd desopila-api
```

**2. Configure as variáveis de ambiente**

```bash
cp .env.example .env
```

Preencha os valores no arquivo `.env`:

**3. Suba a aplicação**

```bash
./gradlew bootRun
```

A integração com Docker Compose do Spring Boot sobe o container do PostgreSQL automaticamente antes da aplicação iniciar. Não é necessário rodar `docker compose up` manualmente.

A API ficará disponível em `http://localhost:8080`.

## Testes

```bash
./gradlew test
```

## Estrutura do projeto

```
src/main/kotlin/com/desopila/api
├── controller/       # Camada HTTP
├── service/          # Regras de negócio
├── repository/       # Acesso ao banco de dados
├── domain/
│   ├── entity/       # Entidades
│   └── enums/
├── dto/              # DTOs de entrada e saída
├── security/
├── config/           # Beans e configurações gerais
└── exception/        # Tratamento global de erros e exceções customizadas
```
