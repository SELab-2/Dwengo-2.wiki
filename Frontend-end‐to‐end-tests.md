# Frontend end-to-end tests

## Chosen framework
The end-to-end test framework is [Nightwatch](https://nightwatchjs.org/) where you can find the API of on this [site](https://nightwatchjs.org/api/). The configuration of Nightwatch can be found in `/frontend/nightwatch.conf.js`. The Nightwatch tests are written in Javascript.

## Running the tests
To run the tests you do the following:
1. Start your docker containers: `docker compose up`.
2. Run `bash scripts/e2e.sh` from the project's root directory.

The script sets up a server for the frontend with a configuration so that the end-to-end tests work. I.e.: `ng serve --configuration=e2e --port=4202` (*). It runs the tests and after each test in a certain browser it clears the database so that there is no interference with the tests in another browser: `docker exec dwengo-2-backend-1 npm run db:clear` (**)

## Writing tests
You can write new tests by creating files in `/frontend/tests/e2e/`. The tests must follow the [BDD-syntax](https://nightwatchjs.org/guide/writing-tests/test-syntax-bdd.html). Also see the [Nightwatch API](https://nightwatchjs.org/api/).

> (*) The reason for this is because the e2e tests are ran inside of the frontend container. The backend URL is thus not http://localhost:3000 but http://dwengo-2-backend-1:3000. We fix this by having an environment file for the e2e tests: `/frontend/src/environments/environment.e2e.ts` which gets installed by the server on port 4202.

> (**) The reason for this is because we're running an end-to-end test. The database used during development is then used also by these tests. To not have conflicts in the next test it is recommended to clear the database.