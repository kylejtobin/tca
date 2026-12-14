# Tasks

## Todo

- [ ] T04 | Application declaration | Expose the minimal `Application` declaration and installed launch entry. Applications identify their configuration through models. Resource composition selects the supplied execution integration without a second backend setting; importing declarations performs no configuration loading or connection startup. | outcome:O01
- [ ] T05 | Shared native startup | Realize declared resources through the selected integration's bindings and FastStream's common lifecycle facilities. Verify empty startup, invalid configuration before connection, cleanup after partial initialization failure, and shutdown. | outcome:O01
- [ ] T06 | Container startup integration | Connect the shared launch entry to the existing Docker, Compose, just, and CI setup. Verify the built, installed framework starts a minimal declared application in the TCA container and connects to secured, persistent JetStream-enabled NATS. | outcome:O01
- [ ] T11 | Shared business definitions | Let independently installed Payments and Fulfillment applications import the same typed event and identify the same retained capture across distinct local roles. Preserve source and occurrence identity. | outcome:O03 | ref:docs/architecture/DESIGN.md§5.3
- [ ] T12 | Shipment authorization | Derive native subscriptions, admission and result publication from a request and a trusted capture for the same order. Accept either arrival order. Withhold on mismatched or missing evidence. Verify the declared application needs no handlers or duplicate wiring. | outcome:O03 | ref:docs/architecture/DESIGN.md§6.2
- [ ] T13 | Interrupted decisions | Resume from retained evidence after restart. Race workers and cancellation. Stop a worker after publication and before acknowledgement. Verify one justified authorization per eligible request. Preserve independent progress. | outcome:O03 | ref:docs/architecture/DESIGN.md§8.3
- [ ] T14 | Rule changes | Change the prerequisite from payment authorization to capture with outstanding requests. Verify deployed consumer filters and replay. Rebuild the explanation of each decision from its governing rule and actual evidence. | outcome:O03 | ref:docs/architecture/DESIGN.md§8.5

## Review

- [ ] T03 | Broker resource | Separate the general resource contract from its NATS specialization and native binding. Preserve runtime-scoped ownership, shared use, and native access; keep provider dependencies and exports within the integration boundary. Establish secure connections and verify the combined dependency, configuration, and resource foundation. | outcome:O01 | agent:claude
