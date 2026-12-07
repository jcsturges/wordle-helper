[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

# wordle-helper

A simple dictionary utility for solving Wordle puzzles (e.g. on [nytimes.com/games/wordle](https://www.nytimes.com/games/wordle/index.html)).

No, this is not meant for cheating. :) Try to solve it yourself first! This is purely a hobby project.

## stack

This utility uses the [Serverless Framework](https://www.serverless.com/framework) (v4) to deploy a simple `httpApi` on AWS: a single Node.js 26 `lambda` function running [Express](https://expressjs.com) via [serverless-http](https://github.com/dougmoscrop/serverless-http), which serves both the UI and the search API.

### resources
- [httpApi event docs](https://www.serverless.com/framework/docs/providers/aws/events/http-api/)
- [serverless-http GitHub repository](https://github.com/dougmoscrop/serverless-http)

## todo
- [ ] programmatically assign a custom domain name during deployment
- [ ] add support for other word lengths
- [ ] additional language support (?)
- [ ] replace API search with in-memory/JSON search (API is overkill, but created to abstract for other data sets later)
- [ ] replace front-end with React or similar (?)
- [ ] test coverage, CI/CD
- [x] linting

## usage

### getting started

Requires Node.js 26 (see `.nvmrc`; with nvm, run `nvm use`).

- install dependencies: `npm install`
- run locally using [Express](https://expressjs.com): `npm run watch` (auto-restarts on changes; http://localhost:3000)
- run locally using [serverless-offline](https://github.com/dherault/serverless-offline): `npm run offline` (simulates the AWS API request/response)
- lint and auto-fix: `npm run lint`
- deploy to AWS: `npm run deploy`

### deployment

Deploying assumes you have AWS credentials configured with the required permissions. See the Serverless Framework [AWS credentials docs](https://www.serverless.com/framework/docs/providers/aws/guide/credentials) for details.

Serverless Framework v4 also requires a (free for individuals and small organizations) Serverless account: you'll be prompted to log in on first deploy, or set `SERVERLESS_ACCESS_KEY` in CI.

`npm run deploy` deploys the `dev` stage to `us-east-1` by default and prints the API endpoint when it finishes, e.g.:

```
endpoint: ANY - https://xxxxxxxxxx.execute-api.us-east-1.amazonaws.com
functions:
  api: wordle-helper-dev-api
```
