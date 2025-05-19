The Dwengo-2 backend is a TypeScript-based API designed to support educational workflows, managing entities like users, assignments, and classes with a focus on scalability, security, and maintainability. Built on Uncle Bob’s CLEAN architecture, it organizes code into layers—entities, services, controllers, and external interfaces—to keep business logic central, framework-independent, and adaptable to change. The following sections provide a streamlined explanation of the project’s architecture, technology, structure, and key components, with diagrams to illustrate workflows and dependencies.

# Core Concepts and Architecture
## CLEAN Architecture Principles

CLEAN architecture structures the system in concentric layers: entities (core business rules), services (use cases), controllers (request handling), and frameworks/drivers (external systems like databases). This ensures that business logic remains isolated from infrastructure, making the system resilient to technological shifts. Dependencies flow inward, with outer layers depending on inner ones, as shown below:

```mermaid
graph TD
    A[Entities] -->|Encapsulates| B[Services]
    B -->|Drives| C[Controllers]
    C -->|Interfaces| D[Frameworks/Drivers]
    D -->|Depends On| C
    C -->|Depends On| B
    B -->|Depends On| A
```

## Technology Stack

The backend uses TypeScript for type safety, Express.js for HTTP handling, TypeORM for database interactions, Zod for request validation, JWT and bcrypt for authentication, and log4js for logging. This stack supports a robust, developer-friendly system tailored to educational needs.

## Project Structure

The project is organized under ./src into three main layers:

- Application Layer (./application): Handles HTTP requests, routing, authentication, and validation.
- Core Layer (./core): Defines business logic through entities and services.
- Infrastructure Layer (./infrastructure): Manages external integrations like databases.
- Configuration Layer (./config): Wires the application with setup and dependency injection.

This structure aligns with CLEAN principles, isolating domain logic from external concerns:


```mermaid
graph TD
    A[./src] --> B[application/]
    A --> C[config/]
    A --> D[core/]
    A --> E[infrastructure/]
    B -->|Handles| F[HTTP Requests]
    C -->|Configures| B
    C -->|Configures| D
    C -->|Configures| E
    D -->|Defines| G[Business Logic]
    E -->|Implements| H[Data Access]
```

# Application Workflow

The backend processes requests through a structured flow, from client to database and back, as illustrated in the following sequence diagram:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Backend.App
    participant M as App.Middleware
    participant R as Resource.Route
    participant RC as Route.Controller
    participant E as Route.Extractor
    participant SV as Route.Service
    participant RE as Service.Repository
    participant DB as Repository.Datasource

    C->>S: Send HTTP Request (e.g., GET /users/:id)
    S->>S: Match Route (e.g., /users/:id)
    S->>M: Apply Middleware (e.g., authMiddleware)
    M-->>S: Rejected requests.
    M-->>R: Successful requests (potentially modified).
    R->>RC: Delegate to Route (e.g., userRoutes)
    RC->>E: Extract Parameters (createZodParamsExtractor)
    E-->>RC: Return validated data or error
    RC->>SV: Execute Service (e.g., getOne)
    SV->>RE: Fetch Data (e.g., findById)
    RE->>DB: Query Database
    DB-->>RE: Return entity data
    RE-->>SV: Return entity
    SV-->>RC: Return response or error.
    RC-->>R: Format Response or handle error.
    R-->>S: Send response or error.
    S-->>C: Return HTTP Response (e.g., 200 OK)
```

## Startup Process

The ./app.ts file orchestrates application startup, loading environment variables, initializing logging, configuring middleware and routes, and starting the Express server. A signal handler ensures graceful shutdown. The flow is depicted below:

```mermaid
sequenceDiagram
    participant A as ./app.ts
    participant D as dotenv
    participant L as ./config/logger.ts
    participant M as ./config/setupMiddleware.ts
    participant R as ./config/setupRoutes.ts
    participant E as ./config/setupServer.ts
    participant S as Express Server

    A->>D: Load environment variables (dotenv.config())
    A->>L: Initialize logging (setupLogger())
    L-->>A: Return logger instances
    A->>A: Create Express app instance
    A->>M: Configure default middleware (setupDefaultMiddleware(app))
    M-->>A: App with middleware applied
    A->>R: Register routes (setupRoutes(app))
    R-->>A: App with routes configured
    A->>M: Add error middleware (setupErrorMiddleware(app))
    M-->>A: App with error handling
    A->>E: Start server (setupServer(app))
    E->>S: Listen on port (e.g., 3000)
    S-->>E: Server instance
    E-->>A: Return server instance
    A->>A: Set up SIGINT handler for shutdown
```

# Key Components
## Application Layer

The ./application layer manages HTTP interactions, serving as the bridge between clients and business logic. Key components include:

- Authentication (./application/auth.ts): Uses JWT and bcrypt for token-based access control. The AuthenticationManager class handles login, token refresh, and verification, as shown in the authentication flow:

```mermaid
sequenceDiagram
    participant C as Middleware
    participant A as AuthenticationManager
    participant G as GetUser Service (./core/services/user)
    participant B as bcrypt
    participant J as jwt

    alt Login with Email/Password
        C->>A: authenticate(email, password)
        A->>G: execute({email, userType})
        G-->>A: Return User or error
        A->>B: compare(password, user.passwordHash)
        B-->>A: True/False
        alt Valid Credentials
            A->>J: sign({id, userType}, secretKey, expiresIn)
            J-->>A: Return accessToken
            A->>J: sign({id, userType, jti}, refreshSecretKey, refreshExpiresIn)
            J-->>A: Return refreshToken
            A-->>C: Return {accessToken, refreshToken}
        else Invalid Credentials
            A-->>C: Return null
        end
    else Refresh Token
        C->>A: authenticate("", "", refreshToken)
        A->>A: refreshAccessToken(refreshToken)
        A->>J: verify(refreshToken, refreshSecretKey)
        J-->>A: Return decoded payload or error
        alt Valid Refresh Token
            A->>A: Check usedRefreshTokens
            A->>J: decode(refreshToken)
            J-->>A: Return payload with exp
            A->>A: Schedule cleanup (setTimeout)
            A->>J: sign({id, userType}, secretKey, expiresIn)
            J-->>A: Return new accessToken
            A->>J: sign({id, userType, jti}, refreshSecretKey, refreshExpiresIn)
            J-->>A: Return new refreshToken
            A-->>C: Return {accessToken, refreshToken}
        else Invalid/Used Token
            A-->>C: Return null
        end
    end

    Note right of A: verifyToken used separately<br/>by middleware for validation
    C->>A: verifyToken(accessToken)
    A->>J: verify(accessToken, secretKey)
    J-->>A: Return payload or null
    A-->>C: Return AuthenticationTokenPayload or null
```
- Controllers (./application/controller.ts): Abstract base class for RESTful operations, standardizing CRUD handling with service integration.
- Routes (./application/routes.ts and ./application/resources): Map HTTP methods to controllers, applying middleware like authentication.
- Extractors (./application/extractors.ts): Use Zod to validate request data, ensuring integrity before processing.
- Schemas (./application/schemas): Define Zod schemas for entity-specific validation (e.g., createUserSchema for user creation).
- Middleware (./application/middleware): Includes authentication, login, and password hashing middleware to preprocess requests.
- Utilities (./application/helpersExpress.ts and ./application/types.ts): Standardize response/error handling and define types for consistency.

## Configuration Layer

The ./config directory centralizes setup, ensuring clean dependency injection. Key files include:

- Logger (./config/logger.ts): Configures log4js for structured logging.
- Server Setup (./config/setupServer.ts): Starts the Express server.
- Middleware Setup (./config/setupMiddleware.ts): Applies core middleware (e.g., CORS, JSON parsing).
- Routes Setup (./config/setupRoutes.ts): Registers API routes.
- Controllers, Middleware, Repositories, Services (./config/controller.ts, etc.): Instantiate components, linking layers.

## Core Layer

The **Core Layer** (`./core`) is the heart of the backend, encapsulating business logic and domain rules to ensure they remain independent of frameworks and external systems. This layer defines the application's essence, focusing on what the system does rather than how it interacts with the outside world.

- **Entities**: Stored in `./core/entities`, entities represent core business models (e.g., User, Assignment) with properties and domain-specific logic. They include validation rules (e.g., email format checks) to enforce business constraints, ensuring data integrity without relying on external tools. Entities are the most abstract and stable part of the system, unaffected by changes in databases or frameworks.

- **Services**: Located in `./core/services`, services implement use cases, orchestrating business logic by interacting with entities and repositories. Each service (e.g., `CreateUserService`) handles a specific operation, such as creating or updating an entity, by applying domain rules and delegating data persistence to repositories. Services are framework-agnostic, focusing on "what" needs to happen, not "how" data is stored.

- **Repositories**: Defined in `./core/repositories`, repositories provide interfaces for data operations (e.g., `save`, `findById`) without implementation details. These interfaces act as contracts, allowing the core layer to interact with data sources abstractly. This abstraction enables swapping storage backends (e.g., from PostgreSQL to MongoDB) without altering business logic.

The core layer ensures that business rules are centralized and reusable, making the system adaptable to technological changes. It interacts with the application layer (via services called by controllers) and the infrastructure layer (via repositories), maintaining a clear separation of concerns.

## Infrastructure Layer

The **Infrastructure Layer** (`./infrastructure`) handles interactions with external systems, such as databases, implementing the data persistence logic defined by the core layer’s repository interfaces. It bridges the abstract business logic with concrete technical implementations, ensuring flexibility and isolation.

- **Data Models**: Found in `./infrastructure/database/data_models`, data models define how entities are stored in the database using TypeORM. Each model (e.g., `UserDataModel`) maps entity properties to database columns, including constraints like unique fields. Static factory methods ensure consistent creation, adapting entities to database-specific formats without altering core logic.

- **Data Sources**: Located in `./infrastructure/database/data_sources`, data sources implement database-specific communication. They provide methods (e.g., `createUser`) that execute queries using TypeORM, abstracting low-level database operations. This allows the infrastructure layer to support multiple data sources (e.g., different databases) while adhering to repository contracts.

- **Repository Implementations**: Housed in `./infrastructure/repositories`, these implementations realize the core layer’s repository interfaces. They use data sources to perform operations like saving or retrieving entities, translating between domain entities and database records. This setup ensures that database changes (e.g., switching ORMs) require minimal core layer adjustments.

The infrastructure layer depends on the core layer, implementing its interfaces while shielding business logic from technical details. It connects to the core layer via repositories and is configured by the `./config` layer, which injects dependencies like database connections.

## Interaction Flow

The core and infrastructure layers collaborate seamlessly with the application layer, as shown in the request flow:

```mermaid
flowchart TD
    A[Application: Controller] -->|Calls| B[Core: Service]
    B -->|Uses| C[Core: Entity]
    B -->|Delegates| D[Core: Repository Interface]
    D -->|Implemented by| E[Infrastructure: Repository]
    E -->|Queries| F[Infrastructure: Data Source]
    F -->|Maps to| G[Infrastructure: Data Model]
    G -->|Stores in| H[Database]
    H -->|Returns| G
    G -->|Returns| F
    F -->|Returns| E
    E -->|Returns| D
    D -->|Returns| B
    B -->|Returns| A
```

This flow ensures that business logic (core) remains isolated from data access (infrastructure), with controllers orchestrating the process. The core layer defines "what" to do, while the infrastructure layer handles "how" to do it, maintaining CLEAN architecture’s principles of independence and scalability.

## Summary

The **Core Layer** defines the backend’s business logic through entities, services, and repository interfaces, ensuring domain rules are abstract and reusable. The **Infrastructure Layer** implements data persistence, using TypeORM-based data models, data sources, and repository implementations to connect to external systems. Together, they enable a flexible, maintainable system where business logic is shielded from technical changes, supporting the Dwengo-2 backend’s educational goals.