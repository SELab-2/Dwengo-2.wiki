# Frontend end-to-end tests

## Chosen framework
The end-to-end test framework is [Nightwatch](https://nightwatchjs.org/) where you can find the API of on this [site](https://nightwatchjs.org/api/). The configuration of Nightwatch can be found in `/frontend/nightwatch.conf.js`. The Nightwatch tests are written in Javascript.

## Running the tests
To run the tests you do the following:
1. Start your docker containers: `docker compose up`.
2. Inside the frontend container you run the following: `ng serve --configuration=e2e --port=4202`. **This needs to be done only once** after starting up the containers in the case that you want to run the tests. (*)
3. Run `ng e2e:chrome` or `ng e2e:firefox` inside the frontend container to run the tests in the specified browser.
4. Before running the tests again make sure the database is cleared again. **You must do this each time before running the tests again outside of the containers**: `docker exec dwengo-2-backend-1 npm run db:clear` (**).

## Writing tests
You can write new tests by creating files in `/frontend/tests/e2e/`. The tests must follow the [BDD-syntax](https://nightwatchjs.org/guide/writing-tests/test-syntax-bdd.html). Also see the [Nightwatch API](https://nightwatchjs.org/api/).

> (*) The reason for this is because the e2e tests are ran inside of the frontend container. The backend URL is thus not http://localhost:3000 but http://dwengo-2-backend-1:3000. We fix this by having an environment file for the e2e tests: `/frontend/src/environments/environment.e2e.ts` which gets installed by the server on port 4202.

> (**) The reason for this is because we're running an end-to-end test. The database used during development is then used also by these tests. To not have conflicts in the next test it is recommended to clear the database.