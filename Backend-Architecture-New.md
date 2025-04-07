# Overview of CLEAN Architecture

## Purpose and Scope

The Dwengo-2 backend is a TypeScript-based API designed to support educational workflows, managing entities like users, assignments, and classes with a focus on scalability and security. Inspired by Uncle Bob’s CLEAN architecture, it prioritizes framework independence and maintainability by organizing code into layers with distinct roles and generalized interfaces.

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

## Technology Stack

The backend leverages TypeScript for type safety, Express.js for HTTP handling, TypeORM for ORM, Zod for validation, JWT and bcrypt for authentication, and log4js for logging. This stack supports a robust, developer-friendly system.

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
    C -->|Configures| D
    C -->|Configures| E
    D -->|Defines| G[Business Logic]
    E -->|Implements| H[Data Access]
```

# Application Layer

## Purpose

The application/ layer serves as the entry point for HTTP requests, orchestrating routing, authentication, and request validation. It uses Express to manage endpoints, connecting external clients to the core business logic while remaining independent of database specifics.
Structure and Responsibilities

This layer includes controllers, routes, middleware, schemas, and utilities, all housed under ./application. It handles request/response transformations, enforces security, and validates inputs before passing control to services.

## `./app.ts`

### Purpose

The `./app.ts` file initializes the Express application, acting as the top-level coordinator. It sets up the environment, logging, middleware, routes, and server, ensuring a smooth startup and shutdown process.

### Key Components

It integrates `dotenv` for configuration, `express` for the server, and custom setup functions from `./config`. A signal handler ensures graceful termination.

```ts
file app.ts(/*environment config, setup utilities*/) {
  /*Initialize Express, configure logger, middleware, routes, start server, handle shutdown*/
}
```

## `./application/auth.ts`

### Purpose

This file manages authentication using JWT and bcrypt, providing token-based access control and secure credential handling.

### Key Components

The `AuthenticationManager` class handles token generation, verification, and refresh, with a singleton pattern for consistency.

```ts
class AuthenticationManager {
  constructor(/*user service, token settings*/) {
    /*Store dependencies for auth operations*/
  }
  authenticate(/*credentials or refresh token*/) {
    /*Verify credentials, return tokens or null*/
  }
}
```