<h1 align="center">Type Construction Architecture</h1>
<p align="center"><img src="img/hero.png" alt="Type Construction Architecture: each fact holds the one before it" width="100%"></p>

<p align="center"><strong>Make the business model executable.</strong></p>

<p align="center">
<a href="#what-runs-today"><img src="https://img.shields.io/badge/Status-Pre--alpha-F59E0B?style=flat-square&labelColor=0d1117" alt="Status: Pre-alpha"></a>
<a href="https://www.python.org/downloads/"><img src="https://img.shields.io/badge/Python-3.14%2B-3776AB?style=flat-square&logo=python&logoColor=white&labelColor=0d1117" alt="Python 3.14+"></a>
<a href="https://docs.pydantic.dev/"><img src="https://img.shields.io/badge/Pydantic-v2-E92063?style=flat-square&logo=pydantic&logoColor=white&labelColor=0d1117" alt="Pydantic v2"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache%202.0-22D3EE?style=flat-square&labelColor=0d1117" alt="License: Apache 2.0"></a>
</p>

---

TCA is a Python framework in development for declarative, type-driven, event-sourced applications. Developers define business types, events and rules once. Independently deployed applications can use those definitions without handwritten handlers, startup code or a separate workflow.

**The model that determines when an application may act should also explain why it acted.**

## What justified shipping this order?

Suppose a merchant changes its policy from shipping when a payment is *authorized* to shipping when it is *captured*. Both events can carry the same order ID and amount. Both can be valid. Only the capture satisfies the new rule.

In TCA’s design, the developer declares that shipment requires a capture from the designated payment processor for the same order. Before execution, that relationship tells you what evidence is required. After execution, the retained shipment authorization identifies the exact shipment request and payment capture that justified it.

A shipment request received on Monday can survive a restart. When the capture arrives on Tuesday, another worker can continue from the retained events. If that worker loses the carrier’s reply, the outcome is unknown. Redelivery alone cannot authorize another shipment. Recovery depends on what the carrier can confirm or safely repeat.

When the rule changes, new requests require capture. Requests already accepted keep their governing rule across deployments. A reviewer can trace each decision to that rule and the events it used.

## How the architecture works

Payments and Fulfillment use the same capture event. The shipment request creates demand and the capture supplies evidence. Either can arrive first. TCA derives subscriptions from the inputs of the declared construction. The activity supplies the behavior needed to establish the result.

- [Pydantic](https://pydantic.dev/docs/validation/latest/concepts/models/) constructs business values and typed results. [Pydantic Settings](https://pydantic.dev/docs/validation/latest/concepts/pydantic_settings/) constructs configuration from deployment values.
- [FastStream](https://faststream.ag2.ai/latest/) supplies typed invocation, publishing, dependency injection and resource lifetimes.
- In the first integration, [NATS](https://docs.nats.io/concepts/subjects) routes events by subject. [JetStream](https://docs.nats.io/concepts/jetstream) streams use `LimitsPolicy` to retain the event history independently of acknowledgements. Durable consumers track delivery for each activity.

TCA derives the native bindings from the model’s named relationships. Change the event that activates an activity and its subscription follows. Add a postal code to an address and its Pydantic schema changes without creating a new NATS subject.

## What runs today

The [Python package](packages/python/type-construction/README.md) provides typed values, settings, runtime-owned resources and a secured NATS binding. The shared application launcher and execution of declared events and activities are still in development.

This is the complete settings declaration from the [acceptance test](packages/python/type-construction/tests/type_construction/acceptance/test_secured_foundation.py).

```python
from pydantic_settings import SettingsConfigDict

from type_construction import Settings
from type_construction.nats import NatsResource


class OrdersSettings(Settings):
    model_config = SettingsConfigDict(env_prefix="ORDERS_")

    broker: NatsResource
    edge: NatsResource
```

The same type serves two distinct roles. Deployment supplies a TLS-first TCP endpoint for `broker` and a secure WebSocket endpoint for `edge`. The [NATS binding](packages/python/type-construction/src/type_construction/nats.py) registers two native `NatsBroker` instances with one FastStream runtime. The test starts FastStream, sends a message through each broker and checks the transport on each injected client.

### Run the acceptance test

The test generates disposable credentials and starts its own JetStream-enabled NATS server. From the repository root, use Python 3.14+, uv, OpenSSL and a running Docker daemon.

```sh
uv sync --locked --all-packages --extra nats
uv run --all-packages --extra nats pytest -q packages/python/type-construction/tests/type_construction/acceptance
```

With Docker Compose available, `uv run just check` runs the full suite. The [connection tests](packages/python/type-construction/tests/type_construction/integration/test_secured_connection.py) also show NATS refusing unauthorized stream creation while permitted operations continue, and a client reconnecting securely after a server restart.

[Product definition](docs/product.md) · [Architecture](docs/architecture/DESIGN.md) · [Roadmap](docs/plan/ROADMAP.md) · [Tasks](docs/plan/TASKS.md) · [Apache 2.0 license](LICENSE)
