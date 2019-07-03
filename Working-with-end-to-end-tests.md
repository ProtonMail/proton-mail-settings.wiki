## Setting up tests
Most of the tests are using predefined list of accounts that's available in `accounts.json` file under `cypress/fixtures/` folder. Unfortunately we cannot publish the login details for these accounts, but we can share the template. Add valid credentials and you will be able to run the tests.

```
{
   "FREE" : {
        "username": "",
        "password": "",
        "comment": "Basic free account."
    },
    "FREE_TWOFACTOR_TWOPASSWORD_MODE": {
        "username": "",
        "password": "",
        "OTP": "",
        "secondPassword": "",
        "comment": "Free account with 2 password mode and OTP"
    }
}
```
Each account starts with the name of the plan(free, visionary, etc) followed by list of features unique that account.

## Running tests
There are 2 ways to run the tests: the command line and the cypress test runner.

* `npm run e2e` will run the tests in the command line.

* `npm run e2e-dev` will open the cypress test runner.

## Writing tests
The tests are written with [cypress](https://www.cypress.io/) and are expected to follow the [best practices.](https://docs.cypress.io/guides/references/best-practices.html).

## TL;DR?
1. Add valid credentials to the `accounts.json` template from above.
2. `npm run e2e-dev`
4. 🎉🎉🎉