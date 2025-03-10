# Backend Architecture

## Overview of CLEAN Architecture

This section is based on [Uncle Bob's article on CLEAN architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html).

CLEAN architecture promotes **framework independence, maintainability, and scalability**
by organizing code into **layers** with distinct responsibilities.
The deeper the layer, the more abstract and business-focused the code becomes.

The core concepts of CLEAN architecture - **entities, use cases, and frameworks/drives** - are reflected in our backend structure:

```bash
backend/src
├── application
│   ├── controllers
│   ├── routes
├── config
├── core
│   ├── entities
│   ├── repositories
│   └── services
└── infrastructure
    ├── database
    └── repositories
```

Our backend splits the code into three seperate layers:

- `application/` handles HTTP requests and routing via [Express](https://expressjs.com/).
- `core/` contains business logic and domain-specific rules.
- `infrastructure/` manages database interactions and external dependencies.

## Layer Breakdown

This section provides a deeper dive into each layer's structure and responsibilities.
To illustrate their interactions,
we provide abstract examples demonstrating how different components support one another.

### Application Layer

The **application layer** is responsible for handling HTTP requests and routing.
It uses Express' routing module to configure controllers for different endpoints and HTTP verbs.
An overview of the API endpoints can be found [on the API-Documentation Wiki Page](https://github.com/SELab-2/Dwengo-2/wiki/API-Documentation).

A route and its controllers are defined by specifying functions that attach the given routes to an Express application:

```ts
function routes(app: Express, controller: Controller) {
    configureRoutes([
        { app, method: HttpMethod.GET,  urlPattern: "/routes/:routeParam", controller },
        { app, method: HttpMethod.POST, urlPattern: "/routes", controller },
        ...
    ], DEFAULT_METHOD_MAP);
}
```

Here, `configureRoutes` attaches each route configuration (`RouteConfig`s) to the Express application.
The **controllers** then connect the appropriate **use cases** to each request.
The example below shows how routes are defined and bound to the specific **services** from the core layer.

```ts
/**
 * Example controller for our app.
 * 
 * Supported endpoints:
 * - GET /apps/:id
 * - PATCH /apps/:id
 * - POST /apps
 * - DELETE /apps/:idParent/users/:id
 */
class AppController extends Controller {
    constructor(
        // specifies the services attached to a specific route
        get: AppServices.GetApp,
        update: AppServices.UpdateApp,
        create: AppServices.CreateApp,
        remove: AppServices.DeleteApp,
    ) {
        const handlers: RouteHandlers = {
            [HttpMethod.GET]: [ ... ],
            [HttpMethod.PATCH]: [ ... ],
            ...
        }

        super({ get, update, create, remove });
    }
}
```

As shown, each controller defines a set of ``RouteHandlers`, which map **services** to specific request types.

### Core Layer

### Infrastructure
