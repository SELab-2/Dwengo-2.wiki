# Frontend

## Overview

This wikipage contains documentation for the Dwengo-2 frontend application. It starts by explaining the architecture and setup and installation instructions, then proceeds by explaining the folder structure. After this, the documentation delves deeper into the key features and API integration, as well as styling and theming. Finally, some contribution guidelines are outlined considering testing.

## Architecture

The Dwengo-2 frontend is an Angular application made in Angular 19. It follows the typical Angular guidelines for developing, meaning that the web page is divided into *components* - where the templates for structure and style are delegated to other files - for the structure. The application makes use of Angular's *services* for frontend logic. The example below is an illustration of how these work.

### Example: Interaction Between Components and Services

In Angular, components are responsible for the UI, while services handle business logic or data fetching. Here's a basic example:

#### Service: `DataService`

The service provides data to the component.

```typescript
import { Injectable } from '@angular/core';

@Injectable({
  providedIn: 'root',
})
export class DataService {
  private data: string[] = ['Item 1', 'Item 2', 'Item 3'];

  getData(): string[] { // could be more complex, like an API call
    return this.data;
  }
}
```

#### Component: `AppComponent`

The component uses the service to fetch and display data.

```typescript
@Component({
  selector: 'app-root',
  templateUrl: "path/to/template",
})
export class AppComponent implements OnInit {
  data: string[] = [];

  constructor(private dataService: DataService) {}

  ngOnInit(): void {
    this.data = this.dataService.getData();
  }
}
```

Other classes and interfaces provide abstractions and determine the structure of API answers.

## Setup and Installation

In order to setup and install the frontend, you can just follow the installation instructions for the entire project. Developing is made accessible through the Docker and DevContainers, or you can choose to install the project locally by running `npm install` on the `frontend/` folder of the project while having Angular's CLI installed.

## Folder Structure

The folders are structured like a typical Angular application:

```
frontend
└── src
    ├── app
    │   ├── components <== small reusable components
    │   │   ├── component1
    │   │   ├── component2
    │   │   ├── ...
    │   │   └── small-components <== reusable components inside these
    │   ├── datastructures
    │   ├── guards <== help guarding routes from unauthorized access
    │   ├── interfaces
    │   │   ├── User
    │   │   ├── Class
    │   │   └── ...
    │   ├── pages <== larger components that are used as entire pages
    │   │   └── ...
    │   └── services <== API calls and logic
    │       ├── UserService
    │       ├── ClassService
    │       └── ...
    ├── assets
    │   └── images
    ├── environments <== API URL
    └── locale <== contains all messages and their translation
        ├── messages.json
        ├── messages.nl.json
        └── ...
```

The application's route configuration can be found in `src/app/app.routes.ts`. Other important files are the `angular.json` file in `frontend/`, which defines all build targets and the other configuration files in this directory.

## Key Features

The application provides all features as originally requested by our customer:

- separate login streams for teachers and students,
- manageing classes and assignments, and
- stepping through Dwengo's original learning paths.

## API Integration

The API integration is achieved by leveraging Angular's *Injectable* as services. How they interact has already been explained above. These services make use of the environments in the corresponding folder to automatically set the production or development URL in the CI/CD-flows as setup on our GitHub repository.

## Styling and Theming

Most styling is currently done by making use of Angular Material Components and their standard styling, however, we are planning to work on making this styling more customized by defining our own color palletes specifically tailored to the Dwengo application and the static website.

## Testing

### Unit tests

All components and services are unit tested using Angular's default testing framework: Jasmin. The more important end-to-end integration tests are outlined below and provide more usefull and comprehensive testing of the full-stack application.

### Frontend end-to-end tests

#### Chosen framework
The end-to-end test framework is [Nightwatch](https://nightwatchjs.org/) where you can find the API of on this [site](https://nightwatchjs.org/api/). The configuration of Nightwatch can be found in `/frontend/nightwatch.conf.js`. The Nightwatch tests are written in Javascript.

#### Running the tests
To run the tests you do the following:
1. Start your docker containers: `docker compose up`.
2. Run `bash scripts/e2e.sh` from the project's root directory.

The script sets up a server for the frontend with a configuration so that the end-to-end tests work. I.e.: `ng serve --configuration=e2e --port=4202` (*). It runs the tests and after each test in a certain browser it clears the database so that there is no interference with the tests in another browser: `docker exec dwengo-2-backend-1 npm run db:clear` (**)

#### Writing tests
You can write new tests by creating files in `/frontend/tests/e2e/`. The tests must follow the [BDD-syntax](https://nightwatchjs.org/guide/writing-tests/test-syntax-bdd.html). Also see the [Nightwatch API](https://nightwatchjs.org/api/).

> (*) The reason for this is because the e2e tests are ran inside of the frontend container. The backend URL is thus not http://localhost:3000 but http://dwengo-2-backend-1:3000. We fix this by having an environment file for the e2e tests: `/frontend/src/environments/environment.e2e.ts` which gets installed by the server on port 4202.

> (**) The reason for this is because we're running an end-to-end test. The database used during development is then used also by these tests. To not have conflicts in the next test it is recommended to clear the database.
