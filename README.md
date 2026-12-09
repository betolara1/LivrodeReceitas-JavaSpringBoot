<div align="center">

# 📖 Livro de Receitas (API)

**API REST de receitas em que cada usuário só vê, edita e exclui as próprias receitas.**

[![Java CI with Maven](https://github.com/betolara1/LivrodeReceitas-JavaSpringBoot/actions/workflows/ci.yml/badge.svg)](https://github.com/betolara1/LivrodeReceitas-JavaSpringBoot/actions/workflows/ci.yml)
![Java](https://img.shields.io/badge/Java_17-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_3.2-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

</div>

---

## 📌 Sobre o projeto

API para guardar receitas com **ingredientes estruturados** (item e quantidade), modo de preparo em passos, tempo, dificuldade e temperatura. O foco do projeto é **segurança por dono do recurso**: a API descobre quem está logado pelo contexto do Spring Security e **carimba a receita com o usuário**, então ninguém lista nem altera a receita de outra pessoa.

Acompanha uma página web simples (HTML + JavaScript) servida pela própria API para cadastrar usuário e receitas.

![Swagger](images/swagger.png)

---

## ✨ Funcionalidades

- **Cadastro de usuário** com senha criptografada (BCrypt).
- **Autenticação HTTP Basic** via Spring Security; só `/auth/**`, o Swagger e a página estática são públicos.
- **CRUD de receitas** restrito ao dono.
- **Ingredientes como coleção** (`item` + `quantidade`) e **instruções em lista ordenada**.
- **Tratamento global de erros** com resposta padronizada (`StandardErrorDTO`).
- **Swagger** com todos os endpoints.
- **CI** no GitHub Actions: compila e empacota a cada push.

---

## 🏗️ Arquitetura

```mermaid
graph LR
    W[Página web / cliente] -->|HTTP Basic| SEC[Spring Security]
    SEC --> C[Controllers<br/>Auth · Receitas]
    C --> S[Services<br/>usuário logado = dono]
    S --> R[Repositories JPA]
    R --> DB[(PostgreSQL)]
    C -. erros .-> EX[GlobalExceptionHandler]
```

| Decisão | Por quê |
|---|---|
| **Dono definido no service** (`SecurityContextHolder`) e não enviado pelo cliente | O cliente não consegue se passar por outro usuário |
| **`@ElementCollection` para ingredientes e passos** | Estrutura rica sem criar tabelas e endpoints extras |
| **DTOs separados das entidades** | A API não expõe senha nem relacionamentos internos |
| **Docker Compose com PostgreSQL** | Ambiente completo com um comando |

---

## 🛠️ Tecnologias

| Camada | Tecnologia |
|---|---|
| Linguagem | Java 17 |
| Framework | Spring Boot 3.2 · Spring Web · Spring Data JPA · Bean Validation |
| Segurança | Spring Security · BCrypt |
| Banco | PostgreSQL · H2 |
| Documentação | SpringDoc OpenAPI (Swagger UI) |
| Infra / CI | Docker Compose · GitHub Actions |

---

## 🚀 Como executar

```bash
git clone https://github.com/betolara1/LivrodeReceitas-JavaSpringBoot.git
cd LivrodeReceitas-JavaSpringBoot
docker compose up --build
```

| Serviço | Endereço |
|---|---|
| API e página web | http://localhost:8082 |
| Swagger | http://localhost:8082/swagger-ui.html |

Sem Docker: suba um PostgreSQL, ajuste `application.properties` e rode `./mvnw spring-boot:run` (porta 8080).

---

## 📡 API

| Método | Rota | Descrição |
|---|---|---|
| POST | `/auth/register` | Cria o usuário |
| POST | `/auth/login` | Confere as credenciais |
| GET | `/api/receitas` | Lista as receitas do usuário logado |
| GET | `/api/receitas/{id}` | Detalhe (somente o dono) |
| POST | `/api/receitas` | Cria a receita |
| PUT | `/api/receitas/{id}` | Atualiza (somente o dono) |
| DELETE | `/api/receitas/{id}` | Exclui (somente o dono) |

```bash
curl -u maria:senha123 -X POST localhost:8082/api/receitas -H "Content-Type: application/json" -d '{
  "title": "Bolo de Cenoura",
  "description": "Bolo fofinho com cobertura de chocolate",
  "prepTime": "50 min",
  "difficulty": "Fácil",
  "temperature": "180 °C",
  "ingredients": [{"item": "Cenoura", "quantity": "3 unidades"}, {"item": "Ovos", "quantity": "4"}],
  "instructions": ["Bata no liquidificador", "Misture a farinha", "Asse por 40 minutos"]
}'
```

---

## 📂 Estrutura

```
src/main/java/com/roberto/Livro_de_Receitas/
├── controller/   # AuthController, ReceitasController
├── service/      # regras e checagem do dono
├── repository/   # Spring Data JPA
├── model/        # Usuário, Receita, Categoria, Favorito
├── DTO/          # entrada e saída da API
├── security/     # SecurityConfig
└── exception/    # GlobalExceptionHandler
src/main/resources/static/index.html   # página web
```

---

## 🗺️ Próximos passos

- [ ] Trocar HTTP Basic por JWT (usando o meu [JWT Package](https://github.com/betolara1/JWT-Package))
- [ ] Endpoints de categorias e favoritos (entidades já modeladas)
- [ ] Testes com JUnit e MockMvc rodando no CI
- [ ] Migrações com Flyway

---

## 👨‍💻 Autor

**Roberto Kantovitz Lara**, desenvolvedor Java Full Stack
[LinkedIn](https://www.linkedin.com/in/robertokantovitzlara) · [GitHub](https://github.com/betolara1)
