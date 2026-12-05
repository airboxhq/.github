# Airbox

WhatsApp and Instagram messaging API for businesses in Kazakhstan and the CIS. Send and receive messages from any system through one REST API, with signed webhooks. One price per connected number, and no markup on messages.

- [Docs](https://airbox.kz/en/docs), also [in Russian](https://airbox.kz/docs)
- [API reference](https://airbox.kz/en/docs/api) and [openapi.json](https://airbox.kz/openapi.json)
- [llms-full.txt](https://airbox.kz/llms-full.txt): the whole API in one file for coding agents
- [Pricing](https://airbox.kz/en/pricing)
- [Sign up](https://app.airbox.kz/signup): a test key at once, which sends to a simulator

## SDKs

| Language | Package                                                                           | Install                                    | Source                                                       |
| -------- | --------------------------------------------------------------------------------- | ------------------------------------------ | ------------------------------------------------------------ |
| Node.js  | [@airboxhq/api](https://www.npmjs.com/package/@airboxhq/api)                      | `npm install @airboxhq/api`                | [airbox-node](https://github.com/airboxhq/airbox-node)       |
| PHP      | [airboxhq/airbox-php](https://packagist.org/packages/airboxhq/airbox-php)         | `composer require airboxhq/airbox-php`     | [airbox-php](https://github.com/airboxhq/airbox-php)         |
| Laravel  | [airboxhq/airbox-laravel](https://packagist.org/packages/airboxhq/airbox-laravel) | `composer require airboxhq/airbox-laravel` | [airbox-laravel](https://github.com/airboxhq/airbox-laravel) |
| Python   | [airboxhq](https://pypi.org/project/airboxhq/)                                    | `pip install airboxhq`                     | [airbox-python](https://github.com/airboxhq/airbox-python)   |
| Go       | [airbox-go](https://pkg.go.dev/github.com/airboxhq/airbox-go)                     | `go get github.com/airboxhq/airbox-go`     | [airbox-go](https://github.com/airboxhq/airbox-go)           |
| Rust     | [airboxhq](https://crates.io/crates/airboxhq)                                     | `cargo add airboxhq`                       | [airbox-rust](https://github.com/airboxhq/airbox-rust)       |
| .NET     | [AirboxHQ](https://www.nuget.org/packages/AirboxHQ)                               | `dotnet add package AirboxHQ`              | [airbox-dotnet](https://github.com/airboxhq/airbox-dotnet)   |

## Examples

A runnable project for each stack, sending one WhatsApp message.

| Stack               | Example                                                                                |
| ------------------- | -------------------------------------------------------------------------------------- |
| Node.js             | [airbox-node-example](https://github.com/airboxhq/airbox-node-example)                 |
| Next.js             | [airbox-nextjs-example](https://github.com/airboxhq/airbox-nextjs-example)             |
| Express             | [airbox-express-example](https://github.com/airboxhq/airbox-express-example)           |
| Hono                | [airbox-hono-example](https://github.com/airboxhq/airbox-hono-example)                 |
| Astro               | [airbox-astro-example](https://github.com/airboxhq/airbox-astro-example)               |
| PHP                 | [airbox-php-example](https://github.com/airboxhq/airbox-php-example)                   |
| Laravel             | [airbox-laravel-example](https://github.com/airboxhq/airbox-laravel-example)           |
| Python              | [airbox-python-example](https://github.com/airboxhq/airbox-python-example)             |
| Python with asyncio | [airbox-python-async-example](https://github.com/airboxhq/airbox-python-async-example) |
| FastAPI             | [airbox-fastapi-example](https://github.com/airboxhq/airbox-fastapi-example)           |
| Django              | [airbox-django-example](https://github.com/airboxhq/airbox-django-example)             |
| Flask               | [airbox-flask-example](https://github.com/airboxhq/airbox-flask-example)               |
| Go                  | [airbox-go-example](https://github.com/airboxhq/airbox-go-example)                     |
| Rust                | [airbox-rust-example](https://github.com/airboxhq/airbox-rust-example)                 |
| .NET                | [airbox-dotnet-example](https://github.com/airboxhq/airbox-dotnet-example)             |
| cURL, HTTPie, wget  | [airbox-rest-example](https://github.com/airboxhq/airbox-rest-example)                 |
