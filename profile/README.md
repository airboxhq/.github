# Airbox

[![mcptry](https://mcptry.com/badge/dev.airboxhq/api)](https://mcptry.com/servers/dev.airboxhq/api)

WhatsApp and Instagram messaging API, built on Meta's official APIs. Send and receive messages from any system through one REST API, with signed webhooks. One price per connected WhatsApp number or Instagram account, and no markup on messages.

- [airboxhq.dev](https://airboxhq.dev)
- [Docs](https://airboxhq.dev/docs)
- [API reference](https://airboxhq.dev/docs/api) and [openapi.json](https://airboxhq.dev/openapi.json)
- [Pricing](https://airboxhq.dev/pricing)
- [Sign up](https://app.airboxhq.dev/signup): a test key at once, which sends to a simulator

## MCP server

`https://mcp.airboxhq.dev/mcp`, over Streamable HTTP. It sends and reads messages on the simulator, lists and makes workspaces, shows the webhook events of test messages and searches the docs. Your agent signs in through the browser, or sends a test key. [Setup for each agent](https://airboxhq.dev/docs/mcp). In the [MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=dev.airboxhq) as `dev.airboxhq/api`.

## CLI

```bash
brew install airboxhq/tap/airbox
npx @airboxhq/cli --help
```

Messages, contacts, templates, workspaces and the docs from a terminal, in JSON for scripts and agents. An agent signs up with `airbox signup` and the person claims it with `airbox claim`. `airbox webhooks listen` forwards test events to your machine. [Docs](https://airboxhq.dev/docs/cli), source in [airboxhq/cli](https://github.com/airboxhq/cli).

## For coding agents

- [Agent skills](https://airboxhq.dev/docs/skill) for Claude Code, Codex, Cursor, Copilot, Gemini CLI and the Claude apps: setup, webhooks and templates, with `npx skills add airboxhq/skills`. Their source and a Claude Code plugin are in [airboxhq/skills](https://github.com/airboxhq/skills)
- [Agent sign-up](https://airboxhq.dev/docs/agent-signup): an agent signs up with no account or key and works on the simulator at once. To go live, the person claims its workspace with a code. [auth.md](https://airboxhq.dev/auth.md) lists the endpoints
- [llms-full.txt](https://airboxhq.dev/llms-full.txt): the whole API in one file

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
| NestJS              | [airbox-nestjs-example](https://github.com/airboxhq/airbox-nestjs-example)             |
| PHP                 | [airbox-php-example](https://github.com/airboxhq/airbox-php-example)                   |
| Laravel             | [airbox-laravel-example](https://github.com/airboxhq/airbox-laravel-example)           |
| Symfony             | [airbox-symfony-example](https://github.com/airboxhq/airbox-symfony-example)           |
| Python              | [airbox-python-example](https://github.com/airboxhq/airbox-python-example)             |
| Python with asyncio | [airbox-python-async-example](https://github.com/airboxhq/airbox-python-async-example) |
| FastAPI             | [airbox-fastapi-example](https://github.com/airboxhq/airbox-fastapi-example)           |
| Django              | [airbox-django-example](https://github.com/airboxhq/airbox-django-example)             |
| Flask               | [airbox-flask-example](https://github.com/airboxhq/airbox-flask-example)               |
| Go                  | [airbox-go-example](https://github.com/airboxhq/airbox-go-example)                     |
| Rust                | [airbox-rust-example](https://github.com/airboxhq/airbox-rust-example)                 |
| .NET                | [airbox-dotnet-example](https://github.com/airboxhq/airbox-dotnet-example)             |
| ASP.NET             | [airbox-aspnet-example](https://github.com/airboxhq/airbox-aspnet-example)             |
| cURL, HTTPie, wget  | [airbox-rest-example](https://github.com/airboxhq/airbox-rest-example)                 |
