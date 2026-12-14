# TCA Product Definition

**Status:** Target product definition  
**Owner:** Kyle Tobin  
**Date:** December 13, 2026

## 1. Product definition

TCA is a declarative, event-sourced backend framework. Developers define business types, events and rules once and compose them into independently deployed applications. Each application runs the part of the business it serves.

Teams can extend shared definitions as they discover new requirements. A change to a rule belongs in its definition. Each application can use the same facts for a different purpose without maintaining another version of those facts or the rule.

Developers specialize supplied constructs through types, constraints and relationships. These determine what work is requested, which evidence justifies it and what result follows. Work can continue as evidence arrives, even across interruptions. Applications require no handwritten handlers, startup orchestration or separate workflow.

The primary customer is the developer. People, software and AI agents can inspect the same definitions and recorded events that govern the work. All requests for action face the same authority and evidence requirements.

## 2. Goals and success measures

| Goal | How success is evaluated |
|---|---|
| **Author complete applications through models** | Representative applications declare inputs, activities, outcomes, configuration requirements, and integrations without application-authored execution procedures. |
| **Make business changes easier** | Independently deployed applications reuse a definition. A policy change takes effect for new work without duplicate edits or silent changes to work already accepted. |
| **Make execution trustworthy** | Work follows declared demand, evidence, authority, and policy; delayed evidence and recovery preserve the meaning of the intended work. |
| **Make behavior understandable** | Developers can read declarations and explain activation, prerequisites, possible results, and waiting. Runtime explanations identify those same named components and their evidence. |
| **Make the framework practical to adopt** | Developers complete representative tasks using familiar modeling, documentation, and examples without studying framework implementation. |

Evaluation uses working applications, observed developer tasks, and behavioral tests. Measure authoring and change effort, required knowledge, and correctness of developers' explanations. Code volume alone is insufficient; a configuration that encodes an execution algorithm does not meet the authoring goal.

## 3. Assumptions

- Developers building rule-rich applications benefit from explicit business relationships and an understandable event-driven execution model.
- Python and Pydantic provide a familiar and expressive modeling foundation.
- A bounded vocabulary of composable values, events, activities, operations, policies, and capabilities can cover substantial business behavior.
- Consistent composition and declaration-specific feedback make the vocabulary learnable and repay the effort through easier changes and stronger feedback.
- Coding agents benefit from explicit relationships and observable acceptance criteria while remaining subject to the same review as human authors.
- Useful integration and extension paths let developers adopt capabilities without depending on framework maintainers to supply every provider.

Vocabulary coverage and usability are tested through representative applications and developer use. Supporting arbitrary Python programming is not the coverage objective.

## 4. Developer scenarios and requirements

| Scenario | Required capability and observable acceptance |
|---|---|
| **Model a business decision** | A developer composes typed values, supported computations, conditions, and alternatives. Supplied evidence produces the appropriate outcome, with invalid and unresolved cases explained separately. |
| **Act on shared events** | Two applications use the same recorded event in distinct roles. Evidence can arrive before or after a request. Only the intended work proceeds. |
| **Perform an operation conditionally** | A developer selects the operation and declares its prerequisites. It remains withheld until justified; work needed to obtain evidence can proceed alongside independently justified work. |
| **Use an external capability** | A developer composes a supplied integration with typed requests, possible reports, and business-subject relationships. Immediate and delayed reports satisfy the same requirements. Provider acknowledgement and business completion remain distinct. |
| **Continue work over time** | An application waits and resumes without keeping the initiating connection or process alive. Necessary request information and completed work remain accounted for; uncertain external outcomes follow the capability's recovery contract. |
| **Work with collections and repeated operations** | Equal-valued items and repeated operations remain distinguishable where required. Individual work progresses as evidence arrives; conclusions requiring complete membership wait for its declared completion. |
| **Configure and run an application** | A developer declares typed configuration and resource requirements, starts a minimally configured application, and adds behavior through model composition without writing startup or handler code. Deployment supplies values; invalid required configuration prevents dependent activity. Changing deployment values or supported configuration sources does not require rewriting business behavior. |
| **Expose different interfaces** | Direct calls, CLI access, APIs, and event delivery use the same business definitions and declared activity. Input conventions do not create competing business rules. |
| **Diagnose and evolve an application** | Developers inspect triggering events, consumed evidence, outcomes, outstanding requirements, refusals, and operational failures using the names they authored. Changes do not silently reinterpret existing work. |

A business condition that does not hold, invalid information, missing evidence, and operational failure remain distinct across these scenarios.

## 5. Developer experience

Developers import existing definitions and compose new ones from them. They select the activities, capabilities and resources each application operates.

Payments records a capture. Fulfillment requires a shipment request and a capture from the designated processor for the same order. Either can arrive first. The capture alone never requests shipment. The resulting authorization identifies the request, capture and rule that justified it. A carrier report establishes what the carrier did.

Types and composition determine relationships wherever possible. Developers provide information that cannot be inferred: trusted sources, occurrence identity, business-subject relationships, prerequisites, and meaningful evidence-selection or completion policies. They do not repeat delivery, continuation, or enforcement mechanisms already supplied by the constructs.

A developer can trace a decision from a rule to the exact facts used, or see what is still missing. People and agents can explore these relationships as a graph rebuilt from the definitions and recorded history.

Consuming an integration means importing and composing its supplied constructs. Framework and extension authors implement reusable computations and provider protocols with explicit typed contracts. Application developers select and compose that behavior without implementing execution procedure.

Public examples show complete, recognizable applications and their observable behavior. A developer can explain both what must be authored and the consequences of those declarations.

## 6. Scope and exclusions

| Responsibility | Owner |
|---|---|
| Business definitions, rules and their uses in applications | Developers responsible for those definitions and applications |
| Reusable construct semantics and their execution guarantees | TCA and extension authors |
| Native execution of declarations, evidence handling, justified work, and continuation | TCA through its supported infrastructure |
| Interface projections and explanations derived from shared definitions and history | TCA and relevant integrations |
| Reusable computations and provider protocol implementations | Framework and extension authors |
| Deployment values, credentials, infrastructure, and permission grants | Deployment operator |
| Authoritative external data, resource constraints, and provider guarantees | The systems that own those resources |

TCA supports durable event-driven application execution through supplied integrations with established infrastructure. Teams can use supported infrastructure they already operate while retaining TCA's declarative programming model. Each execution integration must demonstrate the framework's guarantees; similar provider capabilities do not imply identical operational behavior.

TCA does not establish that business requirements are correct, make arbitrary external operations universally exactly-once, or replace authorization and concurrency controls at protected resources.

The initial focus is developer-authored backend applications with meaningful business rules and external interactions. Business-user rule editors, frontend development, and specialized analytical processing are outside the initial scope.

## 7. Open questions

- Which additional business decisions expose gaps in the vocabulary or the cost of sharing definitions across teams?
- What is the smallest useful adoption unit: a new application, one capability within an existing application, or both?
- Which reusable capabilities must be supplied initially, and what extension experience makes additional providers practical?
- Which declaration conventions make event relationships and policy choices easiest to understand with the least authoring effort?
- What baseline tasks and measurements establish reduced effort and better understanding compared with conventional development?

Model-only composition and an understandable event-driven execution model are product requirements. Exact Python declaration syntax and native realization belong in the authoring and architecture specifications.
