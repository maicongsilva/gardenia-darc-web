# 🖤 Gardênia Darc - Guia de Arquitetura e Setup

Este documento define a topologia, repositórios e estrutura de diretórios para o desenvolvimento da plataforma Gardênia Darc.

## 1. Topologia de Repositórios

O projeto segue o padrão Polyrepo com duas bases de código independentes:
- **`gardenia-darc-api`**: Back-end (Java 21+, Spring Boot 3+).
- **`gardenia-darc-web`**: Front-end (Angular, configurado como PWA).

Ambos se comunicam exclusivamente via chamadas RESTful (JSON).

---

## 2. Estrutura do Back-end (gardenia-darc-api)

A aplicação segue a **Arquitetura Hexagonal (Ports and Adapters)** para garantir o isolamento do domínio.

### 2.1. Árvore de Diretórios
No VS Code, a estrutura de pacotes (dentro de `src/main/java/com/gardeniadarc/api`) deve ser:

```text
com.gardeniadarc.api
├── domain/                      # CORE: Zero dependências de frameworks externos
│   ├── model/                   # Entidades ricas (User, Product, Order)
│   ├── exception/               # Exceções de negócio (ex: InsufficientStockException)
│   ├── ports/in/                # Interfaces de entrada (Use Cases: CreateOrderUseCase)
│   └── ports/out/               # Interfaces de saída (Repositories: ProductRepositoryPort)
│
├── application/                 # CASOS DE USO: Orquestração
│   └── service/                 # Implementação das portas de entrada (OrderService)
│
└── infrastructure/              # ADAPTERS: Integração com o mundo externo (Spring, DB)
    ├── config/                  # Beans, Security, Swagger
    ├── adapters/in/web/         # Controllers REST e DTOs
    │   ├── controller/
    │   ├── request/             # DTOs de entrada
    │   └── response/            # DTOs de saída
    └── adapters/out/database/   # Persistência (MariaDB)
        ├── entity/              # Entidades JPA (@Entity)
        ├── repository/          # Interfaces Spring Data
        └── persistence/         # Implementação das portas de saída