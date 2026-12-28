# Mock Interview for Hanna

Refined version of the existing 57 questions. Answers are concise, technically precise, and candid about project-specific details that Hanna should verify.

## Topic 1 - Core Work

**1. Please introduce yourself and describe your core work.**

Hello, I'm Hanna Salam P, a Software Engineer with around 3.5 years of experience in Java, Spring Boot, REST APIs, microservices, SQL, and full-stack development. In my recent roles, I have worked on e-commerce and enterprise backend applications, implemented authentication and authorization using Spring Security, JWT, and RBAC, and worked with PostgreSQL/MySQL, Docker, and Kubernetes. My core technical areas include application security and authorization, performance optimization—particularly MySQL and database-heavy flows—and third-party integrations. In integration work, I have covered payment-gateway flows and delivery-partner flows, including Neoleep and Torod in the areas we will discuss. I have also worked with microservice communication and notification integrations, so I can explain both the implementation and the operational concerns such as retries, callbacks, reconciliation, provider outages, and secure authorization. I am now looking to apply this end-to-end backend experience to a role with stronger technical and system-level responsibility.

**2. Given your 3.5 years across iTujar and GJ Global, which area would you say is your strongest?**

My strongest fit depends on the role. For integration or Java backend work, I would lead with Spring Boot, REST APIs, Spring Security/JWT/RBAC, microservice communication, and provider integrations including Neoleep and Torod. For database-performance work, I would lead with MySQL/PostgreSQL diagnosis and query-plan/index analysis. I would not claim equal production depth across areas without project evidence.

**3. At iTujar or GJ Global, how do you separate your individual contribution from the team’s architecture?**

I would name the service or feature, the code/configuration I implemented, and the boundaries owned by other developers or platform teams. At iTujar, for example, I could discuss backend, security, integration, or database work without claiming ownership of the entire microservices platform or Kubernetes design. At GJ Global, I would separate REST/business logic, Feign communication, PostgreSQL work, notification integrations, and maintenance tasks.

**4. Walk me through an e-commerce or enterprise backend feature you owned, including request flow and failure boundaries.**

The request is authenticated and authorized, validated, passed to the relevant Spring Boot service, and mapped to internal state. In an e-commerce payment or shipment flow, the service calls an isolated Neoleep or Torod adapter and persists provider/internal identifiers. In notification or database flows, failures are bounded separately: HTTP/provider timeout, retry eligibility, callback/status handling, and reconciliation or manual handling.

```mermaid
flowchart LR
    C[Client] --> G[API/Gateway]
    G --> SEC[Authentication and Authorization]
    SEC --> S[Spring Boot Service]
    S --> DB[(Application Database)]
    S --> A[Provider Adapter]
    A --> P[Neoleep or Torod]
    P --> CB[Response or Callback]
    CB --> S
    S --> R[State and Reconciliation]
```

**5. What trade-offs did you consider while working with microservices rather than a monolith?**

I compare reliability, latency, consistency, operational complexity, and team ownership. Microservices allow independent deployment and scaling, but introduce network failures, distributed consistency, service discovery, observability, and deployment overhead. I would use them where module boundaries and independent delivery justify that cost, not simply because microservices were requested.

## Topic 2 - Neoleep Payments

**6. Describe your Neoleep work.**

I worked on application payment flows involving Neoleep: initiating or processing a payment, handling provider responses/callbacks, and reconciling provider status with internal payment state. I would align the exact operations, APIs, and state model with the project implementation before an interview.

**7. Walk through the payment flow.**

The application validates the order and payment request, creates or uses a stable internal payment reference, invokes Neoleep with the required data, stores provider references, and exposes only safe client information. The server validates trusted response/callback data and allowed state transitions; a browser redirect is not treated as final confirmation.

```mermaid
sequenceDiagram
    participant U as Customer
    participant A as Application
    participant N as Neoleep
    U->>A: Initiate payment
    A->>A: Validate order and create payment reference
    A->>N: Create/submit payment
    N-->>A: Response or asynchronous callback
    A->>A: Validate identifiers, values, and state transition
    A-->>U: Confirm or pending status
```

**8. How do you secure callbacks?**

I use Neoleep's required authentication/signature mechanism, validate issuer/provider identity and replay controls where supported, allow configured event types, and verify expected transaction/order references and relevant values. Processing is repeat-safe. Exact fields and replay behavior must come from Neoleep's actual contract.

**9. How do you handle timeouts or unknown payment outcomes?**

Timeout is not success or failure. I persist pending/unknown, use supported status lookup or reconciliation, and avoid blind duplicate submission. The customer sees an accurate pending state, and retry eligibility follows provider semantics and the business operation.

**10. How would you reconcile gateway and application records?**

I compare internal/provider identifiers, status, amount/currency, timestamps, and applicable settlement data within a defined window. Missing callbacks, mismatches, duplicates, unknown states, and refunds are surfaced for controlled correction or review rather than silently overwritten.

**11. How do you prevent duplicate retries or side effects?**

I use provider idempotency keys or stable operation identifiers where supported, persist operation state, and enforce uniqueness on provider/event identifiers. An uncertain write is checked through status/reconciliation before retry; repeated callbacks return the existing result rather than repeat business effects.

**12. What fallback do you use if Neoleep is unavailable?**

For a noncritical flow I may return degraded/pending and schedule bounded retry or reconciliation; for critical operations I use pending/manual/support handling where appropriate. I do not show success or permit uncontrolled retries, and the fallback is defined from business impact.

**13. Where would a circuit breaker help?**

For sustained provider failures or severe latency, a breaker can stop repeated calls, route to a defined fallback, and allow controlled recovery probes. Threshold/reset policy, timeout, retry budget, and downstream capacity must be tuned together.

**14. What are the trade-offs of that payment-resilience design?**

Aggressive breaker thresholds create false degradation; delayed opening adds load and latency. Retries improve transient recovery but increase duplicate risk, and asynchronous or queued handling improves decoupling while adding pending-state and reconciliation complexity.

## Topic 3 - Torod Delivery

**15. Describe your Torod integration.**

I worked on application shipment flows integrated with Torod. The exact implemented operations—quote, shipment creation, label/pickup, or tracking—would need to be confirmed from the project; I would not assume the scope or API behavior.

**16. How do you map internal orders or shipments to Torod?**

An adapter maps internal shipment concepts and required address, parcel, service, currency/item, and consignee fields to the Torod request contract. Provider DTOs/codes remain at the integration boundary, and required fields are validated before submission.

**17. How do you handle tracking callbacks or status updates?**

I validate and deduplicate events, map provider statuses to an internal state model, and apply timestamp/state rules so stale events cannot regress terminal states. Missing updates are reconciled through supported polling or a scheduled process.

```mermaid
flowchart LR
    T[Torod] -->|Callback or Status| V[Validate and Deduplicate]
    V --> M[Map to Internal State]
    M --> O{Out of Order or Stale?}
    O -->|Yes| I[Ignore or Controlled Reconciliation]
    O -->|No| U[Update Shipment State]
    I --> U
    U --> DB[(Shipment Database)]
```

**18. What happens when label or pickup creation fails?**

I classify provider errors as permanent/validation or transient/retryable according to the contract. Permanent errors require correction or manual handling; transient failures may be retried within bounds, with provider operation identifiers persisted to prevent duplicates.

**19. What fallback do you use if Torod is unavailable?**

Depending on the operation, I can hold the shipment pending, schedule bounded retry/status reconciliation, or route to operations/manual workflow. The fallback must preserve accurate state and not repeat an unsafe side effect.

**20. When would you use a circuit breaker for Torod?**

For sustained failures or severe latency, a breaker can stop repeated calls and permit a controlled recovery check. It should not hide an application bug or block independent delivery operations without a defined safe fallback.

**21. What are the trade-offs in the delivery design?**

Synchronous calls provide immediate feedback but couple latency and availability to Torod. Queued/scheduled processing improves resilience but requires durable status, duplicate handling, ordering/reconciliation, and operational visibility.

## Topic 4 - Integrations

**22. GJ Global involved SMS/email integrations; Neoleep and Torod are payment/delivery integrations. How do you approach integrating a new third-party provider?**

I begin with the business flow and provider contract: authentication, schemas, idempotency, limits, timeout/retry behavior, callbacks, error codes, statuses, and reconciliation. Notification integrations may need delivery tracking and duplicate suppression; payment/delivery integrations may need stronger state and reconciliation rules. I then define an internal contract and adapter, secrets/configuration approach, observability, and failure tests.

**23. How do you isolate provider dependencies?**

Application code depends on an internal capability, while provider DTOs, SDKs, mapping, and error translation remain in the adapter. This contains provider change and supports contract/fake tests; the internal contract should represent business capabilities, not copy the provider.

**24. How do you handle provider outages?**

I use bounded timeouts, eligible retries, provider reconciliation/status lookup, and explicit pending/fallback/manual states. Blind retries are avoided for uncertain writes, and alerts should distinguish outage, throttling, and application/provider contract errors.

**25. What fallback is appropriate?**

It depends on criticality and operation: pending workflow, bounded queue/scheduled retry, degraded/cached read, alternate provider, or manual process. A fallback must keep business state accurate and clearly communicate degraded behavior.

**26. How would you use a circuit breaker for a dependency?**

I use it for sustained failures or severe latency, with thresholds and reset probes appropriate to workload and downstream capacity. Retry policy and breaker state are coordinated so retries do not amplify load after the circuit opens.

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: Failure threshold reached
    Open --> HalfOpen: Reset timeout
    HalfOpen --> Closed: Recovery probe succeeds
    HalfOpen --> Open: Recovery probe fails
    Open --> Fallback: Calls rejected
```

**27. What are the main resilience trade-offs?**

Retries improve transient recovery but can increase load and duplicates. Circuit breakers improve resilience but can reject valid traffic or hide underlying issues. Fallbacks maintain availability but may return stale/degraded data or create reconciliation work.

**28. How would you secure SMS/email, payment, or delivery provider calls and callbacks?**

I use HTTPS, restricted secrets/configuration, least-privilege credentials, and controlled outbound/callback ingress. Secrets are not committed or logged, notification recipient/template data is validated and minimized, and callbacks use provider authentication/signature and repeat-safe validation where available.

## Topic 5 - MySQL Performance

**29. GJ Global used PostgreSQL and MySQL appears in the core work. How do you approach database performance across those engines?**

I establish the affected workload and baseline, correlate trace/application time with slow-query and resource data, inspect execution plans/ORM SQL/indexes and call count, then change the evidence-based bottleneck and validate it. PostgreSQL and MySQL differ in plan output and configuration, so I use the relevant tooling and do not assume an index or join strategy transfers unchanged.

**30. Give a specific MySQL optimization example.**

I would use a real project example: affected endpoint/workload, slow SQL or plan finding, my change, and verified observed result. I would not invent a table, index, or percentage; if details are not available, I would describe the investigation and verification method.

**31. How do you interpret an execution plan?**

I examine access type, index use, estimated rows, join order, sorts, temporary tables, and expensive scans, then compare with representative data and runtime. Cardinality and configuration can change the useful plan across environments.

**32. How do you handle N+1 queries?**

I confirm repeated correlated SQL in traces or ORM output. Depending on data shape and transaction scope, I choose join/fetch, projection, entity graph, batch fetching, or a targeted repository query and check for cartesian results and over-fetching.

**33. How do you decide whether to add an index?**

I relate it to frequent filters, joins, grouping, and sorting; compare selectivity and existing indexes; and test representative data. Composite-column order, covering-index trade-offs, write cost, storage, and maintenance are considered.

**34. How would you optimize deep pagination?**

If arbitrary offset pages are unnecessary, keyset pagination can avoid deep-offset work and requires stable sort keys. Offset pagination may remain suitable for bounded datasets, and sorting/filter columns should be indexed.

**35. How do you diagnose lock contention?**

I inspect lock waits, hot rows, transaction scope/isolation, unnecessary writes, and application call patterns. Shorter transactions and review of lock-acquiring statements can help; application-level contention may require queue or workflow changes.

**36. What are the risks of caching database results?**

Caching can reduce load or act as a read fallback, but introduces stale data, invalidation, stampede, memory, serialization, and consistency trade-offs. TTL and invalidation must match business freshness requirements.

**37. How do you validate a MySQL change?**

I compare plans and representative workload before/after, test an approved environment or workload, and monitor resource, lock, and write impact. A synthetic microbenchmark or one isolated query is not proof of production improvement.

**38. How do you avoid premature optimization?**

I establish measurable impact and business relevance, baseline the workload, estimate trade-offs, make a targeted change, and validate it. I do not optimize low-impact code or add infrastructure based only on suspicion.

## Topic 6 - Spring Security and JWT

**39. At iTujar and GJ Global, Spring Security was used for authentication/authorization. Describe how you would implement that in a Spring Boot backend.**

I would choose session or bearer-token authentication based on the client, configure Spring Security for stateless or session mode, validate JWT issuer/signature/claims in the appropriate filter/resource-server component, and establish the authenticated principal and authorities. Endpoint/method rules and resource/tenant checks should enforce RBAC or permissions; I would name the exact project model rather than assume JWT alone authorizes access.

**40. Explain the authenticated request flow.**

The client authenticates through the configured mechanism and presents a JWT on subsequent requests. The application validates the token and creates Spring Security Authentication, then endpoint/method/resource authorization decides access.

```mermaid
sequenceDiagram
    participant C as Client
    participant I as Identity/Auth
    participant API as Spring Boot API
    participant S as Spring Security
    C->>I: Authenticate
    I-->>C: JWT
    C->>API: Request with JWT
    API->>S: Validate token and build Authentication
    S->>S: Check roles/authorities/resource
    S-->>API: Allow or deny
```

**41. What JWT validation must be in place?**

Signature or delegated resource-server verification, issuer and audience where applicable, expiry/not-before, supported algorithms, and token structure should be validated. Authorization claims are trusted only after the token and issuer have been validated.

**42. How do roles or permissions differ?**

Roles are often coarse categories, while authorities/permissions represent capabilities. The project may use both, but authorization should still match the requested action and resource rather than assuming a role name is sufficient.

**43. How do you prevent broken object-level authorization?**

I check the authenticated principal against target resource ownership or tenant context on the server. I test cross-user, cross-tenant, invalid-ID, and missing-authority cases; a hidden ID or client-supplied role is not an authorization control.

**44. How do you handle JWT logout or revocation?**

Logout alone does not instantly revoke a stateless JWT. The design needs short-lived tokens, revocation/session state, refresh/logout mechanisms, or another supported approach, with the security and availability trade-offs explicit.

**45. Where should JWTs be stored?**

Storage depends on client and threat model. I account for browser XSS/CSRF and API bearer-token risks and follow application/identity-provider design rather than treating header or cookie storage as universally correct.

**46. How do CORS and CSRF apply?**

CORS is browser origin policy, not authentication. CSRF depends on credential type: cookie-based browser authentication needs appropriate CSRF defenses, while bearer-token APIs need configuration suited to the client and deployment model.

**47. How are signing keys managed?**

Keys/secrets come from restricted environment-specific configuration or a secrets manager and support controlled rotation. Identity-provider/public-key configuration is validated and refreshed according to its contract; secrets are not committed or logged.

**48. How do you test Spring Security in REST APIs?**

I test anonymous/authenticated access, roles/authorities, missing/expired/malformed/invalid-signature tokens, resource ownership/tenant boundaries, and CORS/CSRF as applicable. Spring integration tests should assert status and side effects for allowed and denied REST calls, not only that SecurityContext is populated.

**49. What JWT mistakes concern you most?**

Trusting unverified algorithms or issuers, accepting the wrong audience, relying on client roles, storing excessive claims or sensitive data, assuming instant logout/revocation, and logging authorization headers are major risks.

## Topic 7 - Deployment and Operations

**58. Describe how you would package and deploy a Spring Boot microservice.**

I would build a reproducible artifact, package it in a Docker image with a non-root runtime where appropriate, and deploy it through Kubernetes or the project’s existing platform. Configuration and secrets would come from environment/configuration resources and secrets management, not the image or source; health checks, resource requests/limits, and observability would be configured.

**59. What is the difference between a Docker image and a running container?**

An image is the immutable packaged application filesystem and metadata; a container is a running instance of that image with its runtime configuration and writable/container-specific state. Deployment issues should therefore distinguish image/build problems from runtime configuration, environment, network, permissions, or resource problems.

**60. How did Docker and Kubernetes fit into the work described on your resume?**

I would describe only the Docker/Kubernetes responsibilities I personally performed. Docker containerization can provide a consistent application runtime, while Kubernetes handles scheduling, scaling, service discovery, health/restart behavior, configuration, and rollout/rollback. Exact ingress, namespace, Helm/manifests, and cluster ownership should be project-specific.

**61. What do you mean by worker-reader or writer-reader separation?**

If the project uses a worker-reader or reader/worker split, the reader/API component serves synchronous reads and requests, while the worker component performs queued or scheduled background work. I would define the components, queues/topics, ownership, idempotency, retry/dead-letter behavior, scaling metrics, and failure/reconciliation boundaries. I would not assume this terminology means the same architecture in every system.

```mermaid
flowchart LR
    C[Client] --> R[Reader/API Service]
    R --> Q[(Queue or Topic)]
    Q --> W[Worker Service]
    R --> RD[(Read Database or Projection)]
    W --> DB[(Writer Database)]
    DB -.->|Replicate or Publish| RD
```

For a writer-reader/CQRS-style example, the writer API or domain service handles commands and writes, while the reader API/projection serves optimized queries. Event or replication lag should be observable and the system may need a pending/stale-read indicator.

```mermaid
flowchart LR
    UI[Client] --> W[Writer API]
    W --> WD[(Write Model Database)]
    WD -->|Outbox/Event| P[Projector]
    P --> RD[(Read Model or Projection)]
    UI --> R[Reader API]
    R --> RD
```

**62. How would you scale reader and worker components independently?**

Reader instances can scale based on request concurrency, CPU, latency, or other service-specific metrics, subject to downstream database/provider capacity. Workers can scale based on queue depth, processing time, or scheduled workload, with bounded concurrency and retry behavior. Both need back-pressure and dependency limits rather than unbounded horizontal scaling.

**63. What is a CI/CD pipeline for this application?**

I would use stages for source checkout/build, automated tests, static/security checks where configured, artifact/image creation, vulnerability scanning, deployment to a controlled environment, smoke tests, and promotion. Production promotion should have approvals or an automated policy appropriate to the team and should not depend on manual changes made outside the pipeline.

**64. Explain rolling, blue-green, and canary deployment.**

Rolling deployment gradually replaces old instances. Blue-green deploys to a separate environment or version and switches traffic, enabling fast rollback but requiring capacity and traffic/database cutover planning. Canary sends traffic or a cohort to the new version first and expands if health and business metrics remain acceptable.

```mermaid
flowchart LR
    LB[Load Balancer] --> B[Blue/Current]
    LB -.->|Switch after validation| G[Green/New]
    subgraph Deploy
        B
        G
    end
```

**65. When would you choose blue-green deployment?**

I would choose blue-green when the service and infrastructure support two environments, fast traffic rollback is valuable, and database/configuration compatibility can be managed. Its main costs are extra capacity, state/data cutover, and cleanup; it is not automatically safer if the database schema or provider changes are incompatible.

**66. How do you make a database schema change safe across a blue-green or rolling deployment?**

I prefer backward-compatible, phased migrations: expand schema and application compatibility, deploy/read from new behavior, backfill if required, then contract/remove old columns or constraints. Old and new application versions must coexist during rollout, and rollback/data-loss decisions must be planned before migration.

**67. How do you monitor and roll back a deployment?**

I compare health checks, error/latency signals, resource saturation, dependency/provider behavior, business metrics, and logs/traces against a baseline or pre-release gate. Rollback or traffic shift should be automated or controlled, but if the new version wrote data or changed external/provider state, rollback alone may need reconciliation or a forward fix.

**68. How do you handle a failed production deployment?**

I would contain the impact using traffic/feature controls, determine whether the issue is application, configuration, database/schema, infrastructure, or dependency related, and use rollback or a forward fix based on compatibility and data safety. I would preserve evidence, communicate status, verify recovery, and document the incident and preventive action.

## Topic 8 - Deeper Follow-ups

**50. What happens if both the primary provider and fallback fail?**

I keep the operation in a safe pending/failed state, stop uncontrolled retries, alert or route to manual review, and preserve provider/internal references for reconciliation. The response must not claim success.

**51. What circuit-breaker settings would you tune?**

I tune failure threshold, evaluation window, reset timing, and request volume against workload and downstream capacity. I monitor open/half-open/fallback behavior rather than treating defaults as universal.

**52. What fallback trade-off concerns you?**

A fallback can preserve availability but return stale/degraded data or create work that must reconcile later. I define acceptable degradation and avoid fallback side effects that may duplicate provider operations.

**53. How do you monitor integrations?**

I monitor request/error counts, latency, retries, timeouts, provider error codes, callback lag, reconciliation differences, queue depth, and business outcomes. Correlation identifiers and provider/internal references support tracing.

**54. How do you handle partial failure?**

I persist operation state and provider references, avoid assuming success from a dropped response, and use status lookup, reconciliation, compensation, or manual workflow as appropriate. Recovery depends on whether side effects are reversible or repeat-safe.

**55. Tell me about a real incident.**

I would describe a real incident: symptom/detection, containment, recovery, root cause, preventive action, and my individual role. I would not invent details or attribute the whole team response to myself.

**56. How do you explain technical work to nontechnical stakeholders?**

I start with business impact and the decision needed, explain only relevant constraints, present options and risks, and recommend an action. I separate facts, assumptions, and confidence.

**57. Why should we hire you?**

I offer experience across provider integrations, MySQL performance analysis, and secure Java application authorization. I can isolate dependencies, reason about failure and consistency, investigate database evidence, and explain trade-offs while staying accurate about ownership.
