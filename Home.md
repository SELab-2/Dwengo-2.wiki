# Dwengo-2

Welcome to Dwengo-2! In this Wiki, you will find all high-level documentation related to the Dwengo-2 interactive learning application. This project was made as assignment for the course [Software Engineering Lab 2](https://informatica.ugent.be/bachelor/SEL2.html) (SEL2) at Ghent University. See the content table below and click the links to find the documentation you need.

## Meet the team

The following people contributed to this project:

| Name                     | Role                                  |
|--------------------------|---------------------------------------|
| **Bram Comyn**           | Technical Lead & Front-end specialist |
| **Thomas Dejaeghere**    | Project Lead & Front-end support      |
| **Lennert De Rouck**     | Secretary                             |
| **Brent Janssens**       | Database Specialist                   |
| **Maarten Lambrecht**    | Systems Administrator                 |
| **Briek Rombaut**        | Customer Relationships Officer        |
| **Robbe Van de Keere**   | Back-end Support                      |
| **Adrien van Lancker**   | Back-end & API Specialist             |

The roles listed have been decided upon at our meeting of February 14th, 2025. This was at the Kick-Off event of the course. These roles have since then not changed, although it has become clear during development that the division and separation of responsibilities wasn't followed as strictly. This was done for development speed, shared project-wide knowledge and support on all surfaces.

## Technologies, Frameworks and Architectures Decisions

The goals of our second meeting, on February 19th, 2025, was to determine which tech stack we wanted to use for our project. We decided the following technologies and frameworks were best fit for our application:

- **front-end**: [Angular](https://angular.dev/).
- **back-end**: [Node.js](https://nodejs.org/en) & [Express](https://expressjs.com/).
- **database**: [PostgreSQL](https://www.postgresql.org/).

We make use of [Docker](https://www.docker.com/) and [Docker Compose](https://docs.docker.com/compose/) for streamlining deployment, and combine these technologies with [VSCode Dev Containers](https://code.visualstudio.com/docs/devcontainers/containers) for fast development aimed at our deployment environments. Tests, Github Actions and other workflows have also been configured to run automatically using our containerised environments and services. For more information on how to set up and run our application, see [the corresponding wiki-page](./Configuration-and-Deployment.md).

The project is set up as two different modules, each of which could easily be (partly) replaced by new implementations. This goal has been one of the most important parts of our code base from the very beginning. That is why our application is developed according to the CLEAN-architecture principles. This means that there is a lot of abstraction, vertical development of features and other design principles, like Dependency Inversion, written in our code. We advice any new contributors to follow these principles.

Both the front- and back-end could easily be swapped for another without any code changes to the other module. CLEAN-architecture facilitates swapping important building blocks for other implementations, as long as the contracts and data flow principles are maintained in the replacements. Take a look at our code to find out how the division is made.

<!-- TODO: finish page, expand wiki -->
