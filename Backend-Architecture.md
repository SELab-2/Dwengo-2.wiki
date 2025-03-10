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
│   └── routes
├── core
│   ├── entities
│   ├── repositories
│   └── services
└── infrastructure
    ├── database
    │   └── data
    │       ├── data_models
    │       └── data_sources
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

The **core layer** is provides the highest-level abstraction of all business logic.
It ensures that the domain rules are independent of frameworks and external systems.

#### Entities

Entities in the `entities/` folder represent the core business models,
encapsulating properties and domain logic.
Each entity includes validation rules and domain-specific behaviour.

Example `User.ts`
```ts
/**
 * This class defines a simple set of business logic rules and properties for users
 */
class User {
    constructor(
        protected readonly _id: string,
        protected _name: string,
        protected _email: string,
        private _passwordHash: string
    ) {
        if (!this.isValidEmail(email)) {
            throw new Error('Invalid email format.');
        }
    }

    // getters

    public get id = () => this._id;
    public get name = () => this._name;
    public get email = () => this._email;

    // setters

    /**
     * Update the name fo
     */
    public set name(name: string) {
        if (name.length < 2) {
            throw new Error('Name must be at least 2 characters long.');
        }

        this._name = name;
    }

    // helper methods

    /**
     * Verifies the format of an email
     */
    private isValidEmail(email: string): boolean {
        return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
    }
}
```

#### Services

The `services/` folder contains **use case logic**.
These services interact with entities and repositories,
making sure that the business logic is executed correctly.

Example `CreateUserService.ts`
```ts
class CreateUserService implements Service<UserRepository> {
    constructor(
        private readonly userRepository: UserRepository
    ) {}

    public async execute(parameters: ServiceParameters) {
        const name = parameters.name;
        const email = parameters.email;
        const password = parameters.password;

        const user = new User(uuidv4(), name, email, hashPassword(password));
        await this.userRepository.save(user);
        return user;
    }
}
```

#### Repositories

Repositories in `repositories` define **interfaces** for data persistence,
but they do not contain implementation details.
This allows the infrastructure layer to implement different storage backends without modifying the core logic.

Example `UserRepository.ts`
```ts
/**
 * Interface for defining repository operations on User entities
 */
interface UserRepository {
    save(user: User): Promise<void>;
    findById(userId: string): Promise<User>;
}
```

### Infrastructure

The **infrastructure layer** handles interactions with the database and external services.
It **implements** the repository interfaces defined in the core layer and maps database records to domain entities.

#### Data Models

The `database/data_models` folder contains ORM models defining how entities are stored.
We use TypeORM to map these models to the database.

Example `UserDataModel`

#### Data Sources

The `database/data_sources` is important for the **repository implementations**,
as it implements the actual **database-specific communication**.

Example `UserDataSource`

#### Repository implementations

The `repositories/` folder contains the **database-agnostic** implementations of the repository interfaces from the **core layer**.
The implementations can easily be tailored to your needs by using a different **data source**.

Example `UserRepository`
