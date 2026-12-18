<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.png">
  <img src="./assets/banner-light.png" alt="SoloPHP — Small, independent PSR packages for PHP.">
</picture>

**[Live demo](https://solophp.github.io/Skeleton/) · [Website](https://solophp.github.io/) · [Getting started](https://solophp.github.io/guide/getting-started.html) · [Packagist](https://packagist.org/packages/solophp/) · [Starters](#start-a-project)**

[HTTP kernel](#http-kernel) · [Input](#input) · [Data](#data) · [Infrastructure](#infrastructure) · [Frontend](#frontend)

## HTTP kernel

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><img src="./assets/layers.svg" width="22" alt="" align="absmiddle"> &nbsp;<a href="https://github.com/SoloPHP/Application">Application</a></h3>
      <p>Run PSR-15 middleware, register services and dispatch requests to routes.</p>
      <a href="https://solophp.github.io/Application/">Docs</a> · <a href="https://github.com/SoloPHP/Application">Source</a> &nbsp; <a href="https://packagist.org/packages/solophp/application"><img src="https://img.shields.io/packagist/v/solophp/application?label=&amp;color=16865b" alt="solophp/application version" align="absmiddle"></a>
      <br><br>
    </td>
    <td width="50%" valign="top">
      <h3><img src="./assets/route.svg" width="22" alt="" align="absmiddle"> &nbsp;<a href="https://github.com/SoloPHP/Router">Router</a></h3>
      <p>Match routes, group endpoints and generate URLs from route names.</p>
      <a href="https://solophp.github.io/Router/">Docs</a> · <a href="https://github.com/SoloPHP/Router">Source</a> &nbsp; <a href="https://packagist.org/packages/solophp/router"><img src="https://img.shields.io/packagist/v/solophp/router?label=&amp;color=16865b" alt="solophp/router version" align="absmiddle"></a>
      <br><br>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><img src="./assets/box.svg" width="22" alt="" align="absmiddle"> &nbsp;<a href="https://github.com/SoloPHP/Container">Container</a></h3>
      <p>Autowire dependencies and lazy-load services in a PSR-11 container.</p>
      <a href="https://solophp.github.io/Container/">Docs</a> · <a href="https://github.com/SoloPHP/Container">Source</a> &nbsp; <a href="https://packagist.org/packages/solophp/container"><img src="https://img.shields.io/packagist/v/solophp/container?label=&amp;color=16865b" alt="solophp/container version" align="absmiddle"></a>
      <br><br>
    </td>
    <td width="50%" valign="top">
      <h3><img src="./assets/send.svg" width="22" alt="" align="absmiddle"> &nbsp;<a href="https://github.com/SoloPHP/HTTP-Emitter">HTTP Emitter</a></h3>
      <p>Send PSR-7 responses with headers, status codes and streamed bodies.</p>
      <a href="https://github.com/SoloPHP/HTTP-Emitter#readme">README</a> · <a href="https://github.com/SoloPHP/HTTP-Emitter">Source</a> &nbsp; <a href="https://packagist.org/packages/solophp/http-emitter"><img src="https://img.shields.io/packagist/v/solophp/http-emitter?label=&amp;color=16865b" alt="solophp/http-emitter version" align="absmiddle"></a>
      <br><br>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><img src="./assets/file-code.svg" width="22" alt="" align="absmiddle"> &nbsp;<a href="https://github.com/SoloPHP/Contracts">Contracts</a></h3>
      <p>Share common PHP interfaces across packages where PSR has no equivalent.</p>
      <a href="https://github.com/SoloPHP/Contracts#readme">README</a> · <a href="https://github.com/SoloPHP/Contracts">Source</a> &nbsp; <a href="https://packagist.org/packages/solophp/contracts"><img src="https://img.shields.io/packagist/v/solophp/contracts?label=&amp;color=16865b" alt="solophp/contracts version" align="absmiddle"></a>
      <br><br>
    </td>
    <td width="50%" valign="top">
      <h3><img src="./assets/globe.svg" width="22" alt="" align="absmiddle"> &nbsp;<a href="https://github.com/SoloPHP/HTTP-Client">HTTP Client</a></h3>
      <p>Send PSR-18 requests with Guzzle, retry safely and redact sensitive logs.</p>
      <a href="https://solophp.github.io/HTTP-Client/">Docs</a> · <a href="https://github.com/SoloPHP/HTTP-Client">Source</a> &nbsp; <a href="https://packagist.org/packages/solophp/http-client"><img src="https://img.shields.io/packagist/v/solophp/http-client?label=&amp;color=16865b" alt="solophp/http-client version" align="absmiddle"></a>
      <br><br>
    </td>
  </tr>
</table>

## Input

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><img src="./assets/corner-down-left.svg" width="22" alt="" align="absmiddle"> &nbsp;<a href="https://github.com/SoloPHP/Input">Input</a></h3>
      <p>Convert request data into typed, immutable DTOs using PHP attributes.</p>
      <a href="https://solophp.github.io/Input/">Docs</a> · <a href="https://github.com/SoloPHP/Input">Source</a> &nbsp; <a href="https://packagist.org/packages/solophp/input"><img src="https://img.shields.io/packagist/v/solophp/input?label=&amp;color=16865b" alt="solophp/input version" align="absmiddle"></a>
      <br><br>
    </td>
    <td width="50%" valign="top">
      <h3><img src="./assets/list-checks.svg" width="22" alt="" align="absmiddle"> &nbsp;<a href="https://github.com/SoloPHP/Validator">Validator</a></h3>
      <p>Compile validation rules once and return structured errors for each field.</p>
      <a href="https://solophp.github.io/Validator/">Docs</a> · <a href="https://github.com/SoloPHP/Validator">Source</a> &nbsp; <a href="https://packagist.org/packages/solophp/validator"><img src="https://img.shields.io/packagist/v/solophp/validator?label=&amp;color=16865b" alt="solophp/validator version" align="absmiddle"></a>
      <br><br>
    </td>
  </tr>
</table>

## Data

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><img src="./assets/database.svg" width="22" alt="" align="absmiddle"> &nbsp;<a href="https://github.com/SoloPHP/Repository">Repository</a></h3>
      <p>Query typed repositories with Doctrine DBAL, relations and transactions.</p>
      <a href="https://solophp.github.io/Repository/">Docs</a> · <a href="https://github.com/SoloPHP/Repository">Source</a> &nbsp; <a href="https://packagist.org/packages/solophp/repository"><img src="https://img.shields.io/packagist/v/solophp/repository?label=&amp;color=16865b" alt="solophp/repository version" align="absmiddle"></a>
      <br><br>
    </td>
    <td width="50%" valign="top">
      <h3><img src="./assets/hard-drive.svg" width="22" alt="" align="absmiddle"> &nbsp;<a href="https://github.com/SoloPHP/Cache">Cache</a></h3>
      <p>Cache typed values in Redis or on disk through a PSR-16 interface.</p>
      <a href="https://solophp.github.io/Cache/">Docs</a> · <a href="https://github.com/SoloPHP/Cache">Source</a> &nbsp; <a href="https://packagist.org/packages/solophp/cache"><img src="https://img.shields.io/packagist/v/solophp/cache?label=&amp;color=16865b" alt="solophp/cache version" align="absmiddle"></a>
      <br><br>
    </td>
  </tr>
</table>

## Infrastructure

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><img src="./assets/scroll-text.svg" width="22" alt="" align="absmiddle"> &nbsp;<a href="https://github.com/SoloPHP/Logger">Logger</a></h3>
      <p>Write PSR-3 logs to files or stderr in plain text, JSON or logfmt.</p>
      <a href="https://solophp.github.io/Logger/">Docs</a> · <a href="https://github.com/SoloPHP/Logger">Source</a> &nbsp; <a href="https://packagist.org/packages/solophp/logger"><img src="https://img.shields.io/packagist/v/solophp/logger?label=&amp;color=16865b" alt="solophp/logger version" align="absmiddle"></a>
      <br><br>
    </td>
    <td width="50%" valign="top">
      <h3><img src="./assets/settings.svg" width="22" alt="" align="absmiddle"> &nbsp;<a href="https://github.com/SoloPHP/Dotenv">Dotenv</a></h3>
      <p>Load layered .env files and read configuration values with typed accessors.</p>
      <a href="https://solophp.github.io/Dotenv/">Docs</a> · <a href="https://github.com/SoloPHP/Dotenv">Source</a> &nbsp; <a href="https://packagist.org/packages/solophp/dotenv"><img src="https://img.shields.io/packagist/v/solophp/dotenv?label=&amp;color=16865b" alt="solophp/dotenv version" align="absmiddle"></a>
      <br><br>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><img src="./assets/radio.svg" width="22" alt="" align="absmiddle"> &nbsp;<a href="https://github.com/SoloPHP/Event-Dispatcher">Event Dispatcher</a></h3>
      <p>Dispatch PSR-14 events to listeners by class, interface and priority.</p>
      <a href="https://solophp.github.io/Event-Dispatcher/">Docs</a> · <a href="https://github.com/SoloPHP/Event-Dispatcher">Source</a> &nbsp; <a href="https://packagist.org/packages/solophp/event-dispatcher"><img src="https://img.shields.io/packagist/v/solophp/event-dispatcher?label=&amp;color=16865b" alt="solophp/event-dispatcher version" align="absmiddle"></a>
      <br><br>
    </td>
    <td width="50%" valign="top">
      <h3><img src="./assets/list-ordered.svg" width="22" alt="" align="absmiddle"> &nbsp;<a href="https://github.com/SoloPHP/Job-Queue">Job Queue</a></h3>
      <p>Process database-backed jobs with a worker and per-job retry policies.</p>
      <a href="https://solophp.github.io/Job-Queue/">Docs</a> · <a href="https://github.com/SoloPHP/Job-Queue">Source</a> &nbsp; <a href="https://packagist.org/packages/solophp/job-queue"><img src="https://img.shields.io/packagist/v/solophp/job-queue?label=&amp;color=16865b" alt="solophp/job-queue version" align="absmiddle"></a>
      <br><br>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><img src="./assets/gauge.svg" width="22" alt="" align="absmiddle"> &nbsp;<a href="https://github.com/SoloPHP/Rate-Limiter">Rate Limiter</a></h3>
      <p>Limit requests per key with Redis or an in-memory adapter for tests.</p>
      <a href="https://github.com/SoloPHP/Rate-Limiter#readme">README</a> · <a href="https://github.com/SoloPHP/Rate-Limiter">Source</a> &nbsp; <a href="https://packagist.org/packages/solophp/rate-limiter"><img src="https://img.shields.io/packagist/v/solophp/rate-limiter?label=&amp;color=16865b" alt="solophp/rate-limiter version" align="absmiddle"></a>
      <br><br>
    </td>
    <td width="50%" valign="top">
      <h3><img src="./assets/key-round.svg" width="22" alt="" align="absmiddle"> &nbsp;<a href="https://github.com/SoloPHP/Tokens">Tokens</a></h3>
      <p>Issue tokens for invitations, password resets and sessions. Store only hashes.</p>
      <a href="https://solophp.github.io/Tokens/">Docs</a> · <a href="https://github.com/SoloPHP/Tokens">Source</a> &nbsp; <a href="https://packagist.org/packages/solophp/tokens"><img src="https://img.shields.io/packagist/v/solophp/tokens?label=&amp;color=16865b" alt="solophp/tokens version" align="absmiddle"></a>
      <br><br>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h3><img src="./assets/image.svg" width="22" alt="" align="absmiddle"> &nbsp;<a href="https://github.com/SoloPHP/Image">Image</a></h3>
      <p>Resize, rotate and encode images in JPEG, PNG and WebP with GD.</p>
      <a href="https://solophp.github.io/Image/">Docs</a> · <a href="https://github.com/SoloPHP/Image">Source</a> &nbsp; <a href="https://packagist.org/packages/solophp/image"><img src="https://img.shields.io/packagist/v/solophp/image?label=&amp;color=16865b" alt="solophp/image version" align="absmiddle"></a>
      <br><br>
    </td>
  </tr>
</table>

## Frontend

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><img src="./assets/panels-top-left.svg" width="22" alt="" align="absmiddle"> &nbsp;<a href="https://github.com/SoloPHP/Inertia">Inertia</a></h3>
      <p>Connect PSR-7 and PSR-15 apps to Inertia.js 3 with SSR and deferred props.</p>
      <a href="https://solophp.github.io/Inertia/">Docs</a> · <a href="https://github.com/SoloPHP/Inertia">Source</a> &nbsp; <a href="https://packagist.org/packages/solophp/inertia"><img src="https://img.shields.io/packagist/v/solophp/inertia?label=&amp;color=16865b" alt="solophp/inertia version" align="absmiddle"></a>
      <br><br>
    </td>
    <td width="50%" valign="top">
      <h3><img src="./assets/zap.svg" width="22" alt="" align="absmiddle"> &nbsp;<a href="https://github.com/SoloPHP/Vite">Vite</a></h3>
      <p>Load frontend assets from the Vite dev server or a production manifest.</p>
      <a href="https://github.com/SoloPHP/Vite#readme">README</a> · <a href="https://github.com/SoloPHP/Vite">Source</a> &nbsp; <a href="https://packagist.org/packages/solophp/vite"><img src="https://img.shields.io/packagist/v/solophp/vite?label=&amp;color=16865b" alt="solophp/vite version" align="absmiddle"></a>
      <br><br>
    </td>
  </tr>
</table>

[All packages](https://solophp.github.io/packages.html) · PHP 8.3+ · Container requires PHP 8.4+

## Start a project

Both starters need PHP 8.4 and Composer. They include tests and are set up for PHPUnit, PHPStan at level max and PSR-12.

### Skeleton · JSON API

[Skeleton](https://github.com/SoloPHP/Skeleton) is a ready-to-run JSON API with one CRUD module, request validation, SQLite, error handling, logging and tests.

1. Create the project with `composer create-project solophp/skeleton my-app`.
2. Enter the project directory with `cd my-app`.
3. Start the API with `composer serve`.

[Build your first module](https://solophp.github.io/guide/getting-started.html)

### Inertia Svelte Skeleton · Web app

[Inertia Svelte Skeleton](https://github.com/SoloPHP/Inertia-Svelte-Skeleton) combines server-side routing and controllers with an Inertia.js 3 and Svelte 5 frontend. It also needs Node.js.

Create the project with `composer create-project solophp/inertia-svelte-skeleton my-app`.

[Set up PHP and Vite](https://solophp.github.io/guide/inertia.html)

## Legacy

Archived repositories are no longer maintained; their replacements are listed under [Legacy](https://solophp.github.io/packages.html#legacy).
