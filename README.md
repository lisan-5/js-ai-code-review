# AI Experts Assignment (JS/TS)

This assignment evaluates your ability to:

- set up a small JavaScript/TypeScript project to run reliably (locally + in Docker),
- pin dependencies for reproducible installs,
- write focused tests to reproduce a bug,
- implement a minimal, reviewable fix.

## What you will do

### 1) Dockerfile (required)

Create a `Dockerfile` so the project can run the test suite in a non-interactive, CI-style environment.

Requirements:

- your Docker image must run the test suite by default using `npm test`
- ensure `npm test` works in a clean environment without manual steps
- the build must install dependencies from `package.json` using `npm install`
- the image must run tests by default using `CMD ["npm", "test"]`

### 2) Pin dependencies (required)

- pin dependency versions in `package.json` using exact `x.y.z`
- do not commit lockfiles (`package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`)

### 3) README updates (required)

Update this README to include:

- how to run the tests locally
- how to build and run tests with Docker

## Run tests locally

Install dependencies and run the test suite:

```bash
npm install
npm test