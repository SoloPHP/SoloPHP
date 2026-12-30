<div align="center">

# SoloPHP

**Small, independent PSR packages for PHP.**<br>
Use one, or all of them together.

[Live demo](https://solophp.github.io/Skeleton/) · [Website](https://solophp.github.io/) · [Getting started](https://solophp.github.io/guide/getting-started.html) · [Packagist](https://packagist.org/packages/solophp/) · [Starters](#start-a-project)

</div>

## Packages

[HTTP kernel](#http-kernel) · [Input](#input) · [Data](#data) · [Infrastructure](#infrastructure) · [Frontend](#frontend)

### HTTP kernel

- **[Application](https://github.com/SoloPHP/Application)** — Run PSR-15 middleware, register services and dispatch requests to routes. [Docs](https://solophp.github.io/Application/)
- **[Router](https://github.com/SoloPHP/Router)** — Match routes, group endpoints and generate URLs from route names. [Docs](https://solophp.github.io/Router/)
- **[Container](https://github.com/SoloPHP/Container)** — Autowire dependencies and lazy-load services in a PSR-11 container. [Docs](https://solophp.github.io/Container/)
- **[HTTP Emitter](https://github.com/SoloPHP/HTTP-Emitter)** — Send PSR-7 responses with headers, status codes and streamed bodies. [README](https://github.com/SoloPHP/HTTP-Emitter#readme)
- **[Contracts](https://github.com/SoloPHP/Contracts)** — Share common PHP interfaces across packages where PSR has no equivalent. [README](https://github.com/SoloPHP/Contracts#readme)

### Input

- **[Input](https://github.com/SoloPHP/Input)** — Convert request data into typed, immutable DTOs using PHP attributes. [Docs](https://solophp.github.io/Input/)
- **[Validator](https://github.com/SoloPHP/Validator)** — Compile validation rules once and return structured errors for each field. [Docs](https://solophp.github.io/Validator/)

### Data

- **[Repository](https://github.com/SoloPHP/Repository)** — Query typed repositories with Doctrine DBAL, relations and transactions. [Docs](https://solophp.github.io/Repository/)
- **[Cache](https://github.com/SoloPHP/Cache)** — Cache typed values in Redis or on disk through a PSR-16 interface. [Docs](https://solophp.github.io/Cache/)

### Infrastructure

- **[Logger](https://github.com/SoloPHP/Logger)** — Write PSR-3 logs to files or stderr in plain text, JSON or logfmt. [Docs](https://solophp.github.io/Logger/)
- **[Dotenv](https://github.com/SoloPHP/Dotenv)** — Load layered .env files and read configuration values with typed accessors. [Docs](https://solophp.github.io/Dotenv/)
- **[Event Dispatcher](https://github.com/SoloPHP/Event-Dispatcher)** — Dispatch PSR-14 events to listeners by class, interface and priority. [Docs](https://solophp.github.io/Event-Dispatcher/)
- **[Job Queue](https://github.com/SoloPHP/Job-Queue)** — Process database-backed jobs with a worker and per-job retry policies. [Docs](https://solophp.github.io/Job-Queue/)
- **[Rate Limiter](https://github.com/SoloPHP/Rate-Limiter)** — Limit requests per key with Redis or an in-memory adapter for tests. [README](https://github.com/SoloPHP/Rate-Limiter#readme)
- **[Tokens](https://github.com/SoloPHP/Tokens)** — Issue tokens for invitations, password resets and sessions. Store only hashes. [Docs](https://solophp.github.io/Tokens/)
- **[Auth](https://github.com/SoloPHP/Auth)** — Verify passwords, limit login attempts and manage revocable sessions. [Docs](https://solophp.github.io/Auth/)
- **[HTTP Client](https://github.com/SoloPHP/HTTP-Client)** — Send PSR-18 requests with Guzzle, retry safely and redact sensitive logs. [Docs](https://solophp.github.io/HTTP-Client/)
- **[Image](https://github.com/SoloPHP/Image)** — Resize, rotate and encode images in JPEG, PNG and WebP with GD. [Docs](https://solophp.github.io/Image/)

### Frontend

- **[Inertia](https://github.com/SoloPHP/Inertia)** — Connect PSR-7 and PSR-15 apps to Inertia.js 3 with SSR and deferred props. [Docs](https://solophp.github.io/Inertia/)
- **[Vite](https://github.com/SoloPHP/Vite)** — Load frontend assets from the Vite dev server or a production manifest. [README](https://github.com/SoloPHP/Vite#readme)

[All packages](https://solophp.github.io/packages.html) · Most libraries require PHP 8.3+. Contracts and HTTP Emitter support PHP 8.1+, while Container and both starters require PHP 8.4+.

## Start a project

Both starters need PHP 8.4 or later and Composer. They include tests and are set up for PHPUnit, PHPStan at level max and PSR-12.

### Skeleton · JSON API

[Skeleton](https://github.com/SoloPHP/Skeleton) is a ready-to-run JSON API with one CRUD module, request validation, SQLite, error handling, logging and tests.

1. Create the project with `composer create-project solophp/skeleton my-app`.
2. Enter the project directory with `cd my-app`.
3. Start the API with `composer serve`.

[Build your first module](https://solophp.github.io/guide/getting-started.html) · [Add authentication](https://solophp.github.io/guide/authentication.html)

### Inertia Svelte Skeleton · Web app

[Inertia Svelte Skeleton](https://github.com/SoloPHP/Inertia-Svelte-Skeleton) combines server-side routing and controllers with an Inertia.js 3 and Svelte 5 frontend. It also needs Node.js.

Create the project with `composer create-project solophp/inertia-svelte-skeleton my-app`.

[Set up PHP and Vite](https://solophp.github.io/guide/inertia.html) · [Add authentication](https://solophp.github.io/guide/inertia-authentication.html)

## Legacy

Archived repositories are no longer maintained; their replacements are listed under [Legacy](https://solophp.github.io/packages.html#legacy).
