# Mock Interview for Hanna

This is a concise, scenario-led mock interview based on Hanna's stated core areas: Neoleep payment integration, Torod delivery integration, MySQL performance optimization, and Spring Security/JWT authorization.

Weak prompts have been removed or replaced with realistic questions. This is not a claim that a question is "most frequently asked" or guaranteed for a company; it is a wording comparison against repository company and scenario material. Candidate answers do not invent project metrics or provider-specific behavior.

## Repository comparison

- Duplicate payment requests and idempotency: [bonus_2_scenario_based.md](../module_wise/bonus_2_scenario_based.md)
- Slow downstream calls, circuit breaker, fallback, and retries: [bonus_2_scenario_based.md](../module_wise/bonus_2_scenario_based.md) and [bonus_3_production_debugging.md](../module_wise/bonus_3_production_debugging.md)
- Circuit breaker and JWT flow: [gadgeon_interview_questions.md](../company_wise/gadgeon/gadgeon_interview_questions.md)
- Spring Security/JWT: [ibs_round_2_managerial.md](../company_wise/ibs/ibs_round_2_managerial.md)
- Payment circuit breaker/fallback and JWT: [Deloitte technical_round.md](../company_wise/deloitte/technical_round.md)

## Topic 1 - Core Experience

**Interviewer - Q1:** “Tell me about the kind of work you have done recently.”

**Interviewee:** “My core areas are Neoleep payment integration, Torod delivery integration, MySQL performance work, and application security with Spring Security and JWT/RBAC. I can discuss integration boundaries, failure handling, database analysis, and authorization. I would be specific about what I personally owned rather than describe the team's work as mine.”

**Interviewer - Q2:** “How does that experience fit a backend/full-stack role?”

**Interviewee:** “It covers provider-facing Java/Spring code, persistence behavior, API security, and operational failure handling. For example, an order flow can involve authentication, authorization, MySQL writes/reads, and external callbacks. I would map those pieces to the actual role and architecture.”

**Interviewer - Q3:** “A project is slow. How do you start?”

**Interviewee:** “I confirm the request/workload and baseline, then inspect traces and service/database metrics to separate application CPU/GC, SQL, locks, pool waits, network I/O, and downstream-provider latency. I inspect slow-query/ORM SQL and resource saturation before choosing a fix.”

**Interviewer - Q4:** “Tell me about a difficult technical decision.”

**Interviewee:** “I would use a real decision from Neoleep, Torod, MySQL, or security work: the options, constraints, chosen approach, trade-off, and validation. A strong example might be synchronous versus queued provider processing or keyset versus offset pagination.”

**Interviewer - Q5:** “How do you explain a trade-off to a nontechnical stakeholder?”

**Interviewee:** “I start with business impact and the decision, then give only the relevant technical constraint. I present the options and risks, recommend one, and separate verified facts from assumptions.”

## Topic 2 - Neoleep Payment Integration

**Interviewer - Q6:** “Describe the Neoleep payment flow you worked on.”

**Interviewee:** “The application validates the request and creates/references an internal payment operation, initiates the required payment through Neoleep, and handles the provider response or applicable callback. The provider result is validated before internal state changes. I would confirm exact operations and state names from the project.”

**Interviewer - Q7:** “A payment request reaches the API twice. How do you prevent duplicate payments?”

**Interviewee:** “I use an application/provider idempotency key or stable operation identifier, store it with a unique constraint, and persist provider reference/status. The operation follows an allowlisted state machine; concurrent or repeated requests reconcile the same row rather than start another provider side effect.”

**Interviewer - Q8:** “The browser times out after Neoleep is called. What should happen?”

**Interviewee:** “A timeout is UNKNOWN, not success or failure. I persist provider/internal references and use supported status lookup or reconciliation rather than blindly retrying a write. HTTP/read timeouts are bounded and polling/reconciliation is linked to the operation.”

**Interviewer - Q9:** “How do you validate a Neoleep callback?”

**Interviewee:** “I use Neoleep's actual signature/authentication mechanism, verify it server-side, and validate timestamp/replay rules if supported, event type, amount/currency, and payment/order references. Signature and payload validation happen before state mutation.”

**Interviewer - Q10:** “The callback arrives twice or out of order. How does the system behave?”

**Interviewee:** “I store provider event/transaction identifiers with a unique constraint and implement monotonic, allowlisted transitions. A duplicate event returns the existing result; stale events cannot overwrite newer or terminal state.”

**Interviewer - Q11:** “What fallback do you use if Neoleep is unavailable?”

**Interviewee:** “I keep the operation PENDING/UNKNOWN, bound retries and status reconciliation, and route unresolved work to a queue/manual/support workflow according to impact. I do not report success or repeatedly resubmit an uncertain write.”

**Interviewer - Q12:** “Would a circuit breaker help?”

**Interviewee:** “Yes. A Resilience4j-style breaker can move CLOSED → OPEN after failure/slow-call thresholds and allow probes in HALF_OPEN. OPEN is for failing fast; timeouts remain distinct from application exceptions, and fallback/recovery is monitored.”

**Interviewer - Q13:** “What is the trade-off?”

**Interviewee:** “An early threshold rejects healthy traffic, while a slow threshold can add load during an outage. Fallback preserves availability but may create stale/pending work that must reconcile, and too many retries can amplify the incident.”

**Interviewer - Q14:** “How do you reconcile Neoleep and application records?”

**Interviewee:** “I reconcile internal/provider transaction identifiers and compare provider status/settlement/amount/currency against application state over a bounded window. Missing callbacks, mismatches, unknown outcomes, duplicates, refunds, and settlement differences are controlled or reviewed.”

**Interviewer - Q15:** “How do you test a payment integration?”

**Interviewee:** “I cover success, decline, invalid input, duplicate callback, timeout/unknown status, supported refund/cancellation, and provider outage. Contract/adapter tests complement the provider sandbox and verify state transitions and reconciliation.”

## Topic 3 - Torod Delivery Integration

**Interviewer - Q16:** “Describe the Torod integration scenario.”

**Interviewee:** “I worked on connecting application shipment/order data to Torod. The exact implemented operations—quote, shipment creation, label/pickup, or tracking—need to match the project. The important pattern is provider mapping isolation and explicit failure/status handling.”

**Interviewer - Q17:** “Torod rejects an address accepted by the application.”

**Interviewee:** “I validate required fields before submission and map a provider error to a useful customer or operations action. Permanent address/serviceability errors require correction or a service change, not blind retry.”

**Interviewer - Q18:** “How do you map internal shipment data to Torod?”

**Interviewee:** “An adapter maps internal shipment concepts to provider fields and owns provider DTOs/codes and validation. Core order logic remains on internal concepts and provider-specific mapping is contained.”

**Interviewer - Q19:** “Tracking callbacks arrive late or out of order.”

**Interviewee:** “I authenticate/validate callbacks, store provider event identifiers with a unique constraint, and apply timestamp/state rules. Terminal states are not downgraded and missing/stale updates are reconciled through supported status calls or a bounded job.”

**Interviewer - Q20:** “What is the fallback for Torod outage?”

**Interviewee:** “The shipment can remain pending, be retried through bounded scheduled processing, reconcile later, or go to manual operations. The fallback depends on whether the operation is safe to repeat.”

**Interviewer - Q21:** “Would a circuit breaker be appropriate?”

**Interviewee:** “Yes, for sustained failures or severe latency. It can stop repeated provider calls and direct eligible work to pending/manual fallback. Independent operations should not be blocked if they do not depend on the failing provider.”

**Interviewer - Q22:** “What trade-off does asynchronous delivery processing introduce?”

**Interviewee:** “It decouples order latency from provider availability but adds queue durability, retries, duplicates, ordering, status visibility, and reconciliation. I choose synchronous only when an immediate verified provider result is required.”

## Topic 4 - Provider and Integration Design

**Interviewer - Q23:** “How do you approach a new third-party API?”

**Interviewee:** “I review authentication, schemas, required fields, idempotency, limits, retries, callbacks, errors, states, and reconciliation. Then I add an internal adapter, secure configuration, timeouts, observability, and failure tests.”

**Interviewer - Q24:** “A downstream call takes 10 seconds. What do you do?”

**Interviewee:** “I measure whether time is in connect/read/provider processing and compare it with the SLO. I set bounded connect/read/client timeouts, retry only transient/retryable failures with backoff+jitter, and use a breaker plus fallback if sustained failures are causing exhaustion.”

**Interviewer - Q25:** “How do retries interact with a circuit breaker?”

**Interviewee:** “Retries handle bounded transient failures; a breaker protects against a broadly failing dependency and prevents retry storms. Attempts are capped and backoff+jitter is used; the breaker counts failure/slow-call metrics at the intended boundary.”

**Interviewer - Q26:** “How do you prevent a retry storm?”

**Interviewee:** “I limit attempts, use exponential backoff with jitter, classify permanent versus transient errors, and let a breaker stop retries when the dependency is unhealthy.”

**Interviewer - Q27:** “How do you isolate provider dependencies?”

**Interviewee:** “Application code depends on an internal interface/contract. Provider DTOs, SDK calls, mapping, credentials, and error translation stay in an adapter/client, with timeouts and resilience policy configured at that boundary.”

**Interviewer - Q28:** “REST, messaging, or direct provider call: how do you choose?”

**Interviewee:** “REST/direct calls suit synchronous request/response or immediate status operations. Messaging suits decoupled asynchronous/retryable work but adds duplicate, ordering, and status concerns. Consistency, latency, volume, and ownership decide.”

**Interviewer - Q29:** “How do you secure provider calls and callbacks?”

**Interviewee:** “I use HTTPS, restricted secrets/configuration, least-privilege credentials, and callback/provider authentication required by the contract. Secrets are not committed/logged and callback processing is validated and repeat-safe.”

**Interviewer - Q30:** “How do you monitor integrations?”

**Interviewee:** “I monitor request volume, success/error rate, p50/p95/p99 latency, retries, timeout/breaker state, provider codes, callback/reconciliation lag, queue depth, and business outcomes. Logs/traces use correlation and provider/internal references.”

**Interviewer - Q31:** “How do you handle partial failure?”

**Interviewee:** “I persist operation state and provider references, avoid assuming success from a dropped response, and use status lookup, reconciliation, compensation, or manual review as supported. Not every failure can be compensated automatically.”

## Topic 5 - MySQL Performance

**Interviewer - Q32:** “An API is slow. How do you investigate MySQL?”

**Interviewee:** “I establish workload/baseline, inspect traces/APM and slow-query information, then compare application time, SQL execution time, locks, connections, CPU/I/O, and buffer usage. I capture actual SQL and EXPLAIN/EXPLAIN ANALYZE behavior before changing an index.”

**Interviewer - Q33:** “How do you read a MySQL execution plan?”

**Interviewee:** “I inspect access_type, key/ref, rows/cost, join order, sort/temporary-table steps, and expensive operations. I compare plans and runtime with representative cardinality; whether an index name appears is not enough.”

**Interviewer - Q34:** “How do you identify and fix an N+1 query?”

**Interviewee:** “I detect repeated correlated SQL or ORM trace patterns, then choose join fetch, projection/DTO query, entity graph, or batch fetch based on data shape and transaction scope. I check cartesian multiplication, secondary-query count, memory, and over-fetching.”

**Interviewer - Q35:** “How do you decide whether to add an index?”

**Interviewee:** “I analyze predicate/selectivity, join and sort/group requirements, existing indexes, composite-column order, and equality/range access. I test plans and write/storage/maintenance cost on representative data.”

**Interviewer - Q36:** “How would you optimize deep pagination?”

**Interviewee:** “If arbitrary offset pages are not required, keyset pagination can reduce deep-offset cost. Stable ordering and indexed sort columns are important; offset pagination may be acceptable for small bounded datasets.”

**Interviewer - Q37:** “The database connection pool is exhausted. What do you check?”

**Interviewee:** “I check pool acquisition/usage, unclosed transactions/connections, long-running queries, traffic spikes, lock/deadlock waits, and work done while holding a connection. Increasing pool size may only move saturation to the database.”

**Interviewer - Q38:** “Would caching help?”

**Interviewee:** “Caching can reduce load or serve an appropriate read fallback, but stale data, invalidation, stampede, memory, and consistency need design. TTL and keys must match business tolerance.”

**Interviewer - Q39:** “How do you validate a MySQL change?”

**Interviewee:** “I compare plans and representative workload before/after and monitor latency, throughput, locks, resources, and writes. I use an approved environment/workload and canary or phased rollout where feasible.”

**Interviewer - Q40:** “How do you avoid premature MySQL optimization?”

**Interviewee:** “I establish evidence and business impact, set a baseline, estimate trade-offs, make a targeted change, and validate it. I do not optimize low-impact code or add an index/cache from suspicion alone.”

## Topic 6 - Spring Security and JWT

**Interviewer - Q41:** “How do you secure a REST API using Spring Security and JWT?”

**Interviewee:** “A JwtAuthenticationFilter or resource-server decoder validates the token and creates an Authentication with authorities, then SecurityFilterChain rules and optional method/resource checks authorize the request. Ownership and tenant checks remain server-side.”

**Interviewer - Q42:** “Explain the exact JWT authentication flow.”

**Interviewee:** “Credentials or an identity provider authenticate, then the issuer creates a signed JWT with subject/roles/audience/expiry. Subsequent Bearer/cookie requests are extracted and verified, producing an Authentication and SecurityContext before authorization.”

**Interviewer - Q43:** “What JWT checks should be made?”

**Interviewee:** “I verify signature/key via the configured decoder/provider, issuer/audience, exp/nbf/current time, subject/type, supported algorithm, and required claims. Roles/permissions used for authorization come from trusted claims or server lookup.”

**Interviewer - Q44:** “How do roles and method/resource authorization differ?”

**Interviewee:** “Roles/authorities decide capabilities. Method/resource checks are also needed when access depends on ownership or tenant and URL rules alone are insufficient.”

**Interviewer - Q45:** “How do you prevent broken object-level authorization?”

**Interviewee:** “I perform server-side ownership/tenant checks on the loaded target, preferably at service/repository scope, and do not trust client owner fields or URL IDs as authorization. I test cross-user/cross-tenant, invalid-ID, bulk/direct endpoints, and authority changes.”

**Interviewer - Q46:** “Can logout immediately revoke a JWT?”

**Interviewee:** “Not for a stateless JWT alone. Immediate revocation requires short-lived tokens plus revocation/session state or refresh/logout mechanisms appropriate to the design.”

**Interviewer - Q47:** “Where should a JWT be stored?”

**Interviewee:** “It depends on the client/threat model. I consider browser XSS/CSRF and API bearer-token risks and follow the application/identity-provider design rather than treating one storage choice as universally secure.”

**Interviewer - Q48:** “How do CORS and CSRF apply?”

**Interviewee:** “CORS controls browser origins but is not authentication. Cookie authentication needs appropriate CSRF defenses; bearer-token APIs need configuration suited to their client and deployment model.”

**Interviewer - Q49:** “How are signing keys/secrets managed?”

**Interviewee:** “They come from restricted environment-specific configuration or a secrets manager and support controlled rotation. They are not committed/logged, and identity-provider public-key configuration is validated/refreshed.”

**Interviewer - Q50:** “How do you test Spring Security?”

**Interviewee:** “I test anonymous/authenticated access, roles/authorities, missing/expired/malformed/invalid-signature tokens, resource/tenant boundaries, and CORS/CSRF as applicable.”
