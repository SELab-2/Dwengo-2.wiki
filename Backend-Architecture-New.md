# Project Flow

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

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Express Server (./app.ts)
    participant M as Middleware (./application/middleware/)
    participant R as Routes (./application/routes.ts)
    participant RC as Resource Controller (./application/resources/)
    participant CO as Controller (./application/controller.ts)
    participant E as Extractor (./application/extractors.ts)
    participant SV as Service (./config/services.ts)
    participant RE as Repository (./config/repositories.ts)
    participant DB as Database (./infrastructure/)

    C->>S: Send HTTP Request (e.g., GET /users/:id)
    S->>M: Apply Middleware (e.g., authMiddleware)
    M-->>S: Validate token, attach user ID or reject
    S->>R: Match Route (e.g., /users/:id)
    R->>RC: Delegate to Resource (e.g., userRoutes)
    RC->>CO: Invoke Controller.handle()
    CO->>E: Extract Parameters (createZodParamsExtractor)
    E-->>CO: Return validated data or error
    CO->>SV: Execute Service (e.g., getOne)
    SV->>RE: Fetch Data (e.g., findById)
    RE->>DB: Query Database
    DB-->>RE: Return entity data
    RE-->>SV: Return entity
    SV-->>CO: Return result
    CO-->>RC: Return Response
    RC-->>R: Format Response (responseToExpress)
    R-->>S: Send Response
    S-->>C: Return HTTP Response (e.g., 200 OK)
```

# Overview of CLEAN Architecture

## Purpose and Scope

The Dwengo-2 backend is a TypeScript-based API designed to support educational workflows, managing entities like users, assignments, and classes with a focus on scalability and security. Inspired by Uncle Bob’s CLEAN architecture, it prioritizes framework independence and maintainability by organizing code into layers with distinct roles, ensuring business logic remains central and adaptable.

## CLEAN Architecture Principles

CLEAN architecture organizes the system into concentric layers: entities at the core, surrounded by use cases (services), and interfaced via controllers and presenters, with external systems (e.g., databases) on the outermost layer. This project reflects these principles, separating business rules from frameworks and drivers, making it resilient to technological changes.

```mermaid
graph TD
    A[Entities] -->|Encapsulates| B[Services]
    B -->|Drives| C[Controllers]
    C -->|Interfaces| D[Frameworks/Drivers]
    D -->|Depends On| C
    C -->|Depends On| B
    B -->|Depends On| A
```

# Technology Stack

The backend leverages TypeScript for type safety, Express.js for HTTP handling, TypeORM for ORM, Zod for validation, JWT and bcrypt for authentication, and log4js for logging. This stack supports a robust, developer-friendly system tailored to educational needs.

# Layer Breakdown

## Project Structure Overview

The project is split into three primary layers under `./src`: `application/` for HTTP interactions, `core/` for business logic, and `infrastructure/` for external integrations, with `./config` providing setup and wiring. This structure aligns with CLEAN architecture, isolating domain logic from external concerns.

```mermaid
graph TD
    A[./src] --> B[application/]
    A --> C[config/]
    A --> D[core/]
    A --> E[infrastructure/]
    B -->|Handles| F[HTTP Requests]
    C -->|Configures| B
    D -->|Defines| G[Business Logic]
    E -->|Implements| H[Data Access]
```

# Application Layer

## Purpose

The `application/` layer serves as the entry point for HTTP requests, orchestrating routing, authentication, and request validation. It uses Express to manage endpoints, connecting external clients to the core business logic while remaining independent of database specifics.

## Structure and Responsibilities

This layer includes controllers, routes, middleware, schemas, and utilities, all housed under `./application`. It handles request/response transformations, enforces security, and validates inputs before passing control to services.

## `./app.ts`

### Purpose

The `./app.ts` file initializes the Express application, acting as the top-level coordinator. It sets up the environment, logging, middleware, routes, and server, ensuring a smooth startup and shutdown process.

### Key Components

It integrates `dotenv` for configuration, `express` for the server, and custom setup functions from `./config`. A signal handler ensures graceful termination.

```typescript
function setupApp(/*environment config, setup utilities*/) {
  /*Initialize Express, configure logger, middleware, routes, start server, handle shutdown*/
}
```

## `./application/auth.ts`

### Purpose

This file manages authentication using JWT and bcrypt, providing token-based access control and secure credential handling.

### Key Components

The `AuthenticationManager` class handles token generation, verification, and refresh, with a singleton pattern for consistency.

```typescript
class AuthenticationManager {
  constructor(/*user service, token settings*/) {
    /*Store dependencies for auth operations*/
  }
  authenticate(/*credentials or refresh token*/) {
    /*Verify credentials, return tokens or null*/
  }
}
```

## `./application/helpersExpress.ts`

### Purpose

This utility standardizes Express request/response handling and error management, ensuring consistent API outputs.

### Key Components

It provides error handlers, responders, and conversion functions to bridge Express and custom types.

```typescript
function createErrorHandler(/*responder*/) {
  /*Handle errors, map to HTTP status, log, return response*/
}
```

## `./application/types.ts`

### Purpose

Defines TypeScript types for HTTP, errors, and authentication, enforcing consistency across the layer.

### Key Components

Includes enums for methods and errors, and interfaces for requests and responses.

```typescript
interface Request {
  /*method, headers, body, params*/
}
```

## `./application/controller.ts`

### Purpose

Provides an abstract `Controller` base for RESTful operations, standardizing CRUD and child entity handling.

### Key Components

Defines methods like `getOne` and `create`, with error handling and service integration.

```typescript
class Controller {
  constructor(/*services*/) {
    /*Initialize with service dependencies*/
  }
  handle(/*request, extractor, handler*/) {
    /*Process request, delegate to handler, manage errors*/
  }
}
```

## `./application/extractors.ts`

#### Purpose

Validates and extracts request data using Zod, ensuring inputs meet expectations before processing.

### Key Components

The `createZodParamsExtractor` function validates combined request data against schemas.

```typescript
function createZodParamsExtractor(/*schema, checker*/) {
  /*Validate request data, throw errors or return parsed data*/
}
```

## `./application/routes.ts`

### Purpose

Configures Express routes, mapping HTTP methods to controllers and middleware.

### Key Components

Includes `configureRoute` and `configureRoutes` for route setup with a method map.

```typescript
function configureRoutes(/*configs, method map*/) {
  /*Register routes, apply middleware, link to controllers*/
}
```

## `./application/resources`

### Overview

Defines entity-specific routing, connecting endpoints to controllers and services.

### Structure

Each resource file sets up routes, extractors, and a controller for an entity type.

## `./application/resources/authenticationResource.ts`

### Purpose

Configures authentication endpoints (`/login`, `/register`), handling user access flows.

### Key Components

Includes an `AuthenticationController` and routes with login/password middleware.

```typescript
function authenticationRoutes(/*app, controller, middleware*/) {
  /*Set up login and register routes with appropriate handlers*/
}
```

## `./application/resources/userResource.ts` (Placeholder)

### Purpose

Intended to define user-related endpoints; awaiting correct content due to prior mismatch.

### Key Components

Would include a `UserController` and routes for user CRUD operations.

```typescript
function userRoutes(/*app, controller, middleware*/) {
  /*Configure user endpoints like GET /users, POST /users*/
}
```

## `./application/schemas`

### Overview

Provides Zod schemas for request validation across entities, ensuring data integrity.

### Structure

Each file defines schemas for entity operations (e.g., create, update).

## `./application/schemas/userSchemas.ts`

### Purpose

Validates user-related request data for operations like creation and retrieval.

### Key Components

Includes schemas like `createUserSchema` and `getUserSchema` with type enforcement.

```typescript
const createUserSchema = /*Zod schema for user creation*/;
```

## `./application/middleware`

### Overview

Contains middleware for preprocessing requests, enhancing security and functionality.

## `./application/middleware/authenticationMiddleware.ts`

### Purpose

Enforces authentication by verifying JWT tokens for protected routes.

### Key Components

Checks `Authorization` header, sets `authenticatedUserId` on success.

```typescript
function authMiddleware(/*auth service*/) {
  /*Verify token, attach user ID, or reject request*/
}
```

## `./application/middleware/loginMiddleware.ts`

### Purpose

Handles login requests, authenticating users and returning tokens.

### Key Components

Uses `AuthenticationManager` to verify credentials, responds with tokens.

```typescript
function loginMiddleware(/*auth manager*/) {
  /*Authenticate user, return tokens or error*/
}
```

## `./application/middleware/passwordMiddleware.ts`

### Purpose

Hashes passwords for registration, ensuring secure storage.

### Key Components

Converts `password` to `passwordHash` using bcrypt.

```typescript
function passwordMiddleware() {
  /*Hash password, update request, proceed or reject*/
}
```

# Configuration Layer

## Purpose

The `./config` directory centralizes setup and dependency injection, wiring the application together without cluttering other layers.

## `./config/logger.ts`

### Purpose

Configures `log4js` for structured logging across the application.

### Key Components

Defines appenders and categories, exports logger instances.

```typescript
function setupLogger() {
  /*Configure log outputs and levels*/
}
```

## `./config/setupServer.ts`

### Purpose

Initializes the Express server, encapsulating startup logic.

### Key Components

Starts the server with a configurable port.

```typescript
function setupServer(/*app*/) {
  /*Launch server, log startup*/
}
```

## `./config/setupMiddleware.ts`

### Purpose

Sets up Express middleware for request handling and errors.

### Key Components

Configures logging, CORS, JSON parsing, and error handlers.

```typescript
function setupDefaultMiddleware(/*app*/) {
  /*Apply core middleware for requests*/
}
```

## `./config/setupRoutes.ts`

### Purpose

Registers all API routes, linking resources to the Express app.

### Key Components

Applies routes with authentication middleware.

```typescript
function setupRoutes(/*app*/) {
  /*Configure entity routes with controllers*/
}
```

## `./config/controller.ts`

### Purpose

Instantiates controllers, connecting services to HTTP handlers.

### Key Components

Defines a `controllers` object with entity-specific instances.

```typescript
const controllers = /*Map of controller instances*/;
```

## `./config/middleware.ts`

### Purpose

Defines middleware instances for reuse across routes.

### Key Components

Includes `auth`, `login`, and `password` middleware.

```typescript
const middleware = /*Map of middleware instances*/;
```

## `./config/repositories.ts`

### Purpose

Sets up TypeORM repositories for data access.

### Key Components

Exports a `repositories` object with entity instances.

```typescript
const repositories = /*Map of repository instances*/;
```

## `./config/services.ts`

### Purpose

Defines the service layer, linking repositories to business logic.

### Key Components

Organizes services by entity with method instances.

```typescript
const services = /*Nested map of service instances*/;
```