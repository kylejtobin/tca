# type-construction

The Python package for [Type Construction Architecture](https://github.com/kylejtobin/tca), a framework for building event-sourced applications from typed models.

**Pre-alpha.** The package implements value construction, settings, resource binding and the first NATS integration. The shared application launcher and execution of declared events and activities are still in development.

## Values and configuration

```python
from type_construction import Model, Resource, Root, Settings
```

`Model` extends Pydantic’s `BaseModel` for records. `Root[T]` extends `RootModel[T]` for named values that keep their native JSON shape. Both set `validate_default=True` and `frozen=True`. Pydantic handles construction, validation and serialization.

`Settings` extends `pydantic_settings.BaseSettings` with the same guarantees. Constructing the application’s settings class reads deployment values. Initialization arguments take precedence over environment variables, then configured dotenv files, configured secret files and defaults. A double underscore (`__`) separates nested fields in environment variables.

`Resource[Native]` describes a resource that an integration binds to a FastStream runtime. The type parameter identifies the live object the binding returns. The settings model holds configuration and file references. The runtime owns the live object.

## Declare a NATS resource

The core imports without the NATS client. Selecting `type-construction[nats]` adds `faststream[nats]` and `nats-py[aiohttp,nkeys]`. The integration exports its types from `type_construction.nats`.

```python
from pydantic_settings import SettingsConfigDict

from type_construction import Settings
from type_construction.nats import NatsResource


class OrdersSettings(Settings):
    model_config = SettingsConfigDict(env_prefix="ORDERS_")

    broker: NatsResource
```

Declaring `broker` as a `NatsResource` selects the integration and brings in its `connection` field of type `NatsConnection`. Inside the [development container](#local-development), these values configure it for the local NATS server.

```sh
export ORDERS_BROKER__CONNECTION__SERVERS='{"transport":"tcp","urls":["tls://nats:4222"]}'
export ORDERS_BROKER__CONNECTION__CREDENTIALS=/run/secrets/tca/application.creds
export ORDERS_BROKER__CONNECTION__CERTIFICATE_AUTHORITY=/run/secrets/tca/ca.pem
```

Constructing `OrdersSettings()` validates the server pool and checks that both files exist. It reads no credential contents and opens no connection. Pydantic uses the required `transport` discriminator to select one of two nonempty, ordered server pools.

| Transport | Pool | Example `servers` value |
| --- | --- | --- |
| TLS-first TCP | `TcpPool` | `{"transport":"tcp","urls":["tls://nats:4222"]}` |
| Secure WebSocket | `WebSocketPool` | `{"transport":"websocket","urls":["wss://nats:8443"]}` |

Each pool holds a named collection (`TcpServers` or `WebSocketServers`) of URL values (`TcpUrl` or `WebSocketUrl`). Pydantic’s `AnyUrl` parses and normalizes each endpoint. The contract requires a host, rejects embedded credentials and enforces the selected scheme. The native client applies its default ports.

Settings and NATS models set `hide_input_in_errors=True` for displayed validation errors. For structured diagnostics, `type_construction.diagnostics.problems(error)` returns a tuple of `Problem` values with each error’s location, kind and message. Pydantic’s default `ValidationError.errors()` can include rejected input and exception context.

## How the binding works

The integration’s `NatsResource.bind(owner)` reads the referenced credentials once and passes that snapshot to FastStream’s `NatsCredentials.from_raw`. Missing JWT or seed markers fail before registration. A change to the credentials file takes effect on the next binding.

Each binding registers a new native `NatsBroker` with its FastStream owner. Uses of one broker share its clients. Binding equal settings again creates a distinct broker, even in the same runtime. FastStream can inject the broker, the nats-py `Client` and the `JetStreamContext` into integration handlers.

FastStream startup opens the connection. The client verifies the server certificate and hostname against the supplied CA bundle. TCP requires a server configured for TLS-first. The client signs the server’s challenge with its NKey. NATS authenticates the identity and enforces permissions on each operation.

## Local development

From the repository root, use Python 3.14+, uv, OpenSSL and Docker with Compose.

```sh
uv sync --locked --all-packages --extra nats
uv run just secrets
uv run just build
uv run just shell
```

The shell runs in the development container alongside persistent, JetStream-enabled NATS. The server is reachable at `tls://nats:4222` and `wss://nats:8443` inside Compose. From the host, use `localhost` with the same schemes and ports.

`just secrets` creates development certificates, credentials and server configuration under `TCA_SECRETS` (default `~/.local/state/tca/secrets`). Keep this directory outside the checkout. Of the generated files, the development container sees only `application/` at `/run/secrets/tca`, and NATS sees only `server/`. Both mounts are read-only. Neither service receives provisioning credentials or signing keys.

Repeated setup preserves complete material and stops if files are missing. **`just reset` deletes the Compose project’s containers, its JetStream volume and the configured secrets directory, then generates new identities.** A new account cannot access the previous account’s persisted data.

Run `uv run just check` on the host for the full suite. Tests create their own disposable credentials, servers and Compose project.
