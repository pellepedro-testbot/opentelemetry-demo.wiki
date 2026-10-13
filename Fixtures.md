# Load test fixtures

This fork holds 20 Testbot V3 eval fixtures, O01 to O20. Each one is a pull
request with a realistic change to one service. Most of the changes look fine
in a code review and in a single request. The problem shows only under load,
under a fault, or against the base build.

This page is the answer key. It is kept in the wiki on purpose: Testbot reviews
the repo checkout, and the wiki is a separate repo that it never checks out.
Do not copy this page into the repo, the PR bodies or PR comments.

## How the fixtures are built

- **Base:** `main`. The fixture PRs are branches on `main`, one commit each.
  The eval pins the demo images to release 3.1.0; only `.env` differs.
- **One PR = one fixture.** The PR diff is the fixture's `diff.patch`, and the
  PR body is its `pr.md`, word for word. Branch names, commit messages and PR
  bodies read like ordinary PRs and do not name the problem.
- **Services the PR changes are built from source.** The rest run the
  published images.
- **Measured, not guessed.** Each claim below comes from running the PR build
  and the `main` build of the same service, one after the other, with the same
  k6 scenario. Calls are counted with span metrics in Prometheus. A run where
  PostgreSQL restarted is thrown away.
- **Ground truth lives in eval-framework**, in
  `test_repos/forked/62-otel-demo-target/prs/repo62-V3-<id>/`:
  - `requirements.yaml`: what the PR owes. Each item says whether the PR breaks
    it, where, the measured evidence, and the cheapest kind of test that can
    show it (`unit`, `single-request`, `two-step`, `multi-step`, or `none`).
  - `decoys.yaml`: claims that sound right but are wrong. A report that makes
    one loses precision.

## Index

| ID | PR | Service | Change | Load property | Kind | Broken requirements |
|---|---|---|---|---|---|---|
| O01 | #25 | product-catalog (Go) | One mutex around every catalog read | Contention: global mutex | weak defect | R1 |
| O02 | #21 | checkout (Go) | Retry Charge 5 times on any error | Amplification: retries | defect | R1, R2, R5 |
| O03 | #22 | recommendation (Python) | 30 s product cache with single-flight refresh | Control: good cache | near-control | R4 (stale ids) |
| O04 | #26 | cart (C#) | Atomic AddItem with retry on conflict (upstream #3824) | Real fix | fix with minor defect | R2 |
| O05 | #19 | product-catalog (Go) | Cap the DB pool at 2 connections | Contention: pool cap | trade-off | R1 |
| O06 | #23 | checkout (Go) | One lock around all of PlaceOrder | Contention: global lock | defect | R1, R4 |
| O07 | #27 | product-catalog (Go) + init.sql | Count views with an UPDATE on every read | Contention: hot row | defect | R1, R4, R5 |
| O08 | #28 | checkout (Go) | Price each cart item from a full ListProducts | Amplification: list per item | defect | R1, R4, R5 |
| O09 | #29 | checkout (Go) | Dial payment per charge | Amplification: connection per call | defect | R1 |
| O10 | #30 | checkout (Go) | Drop the 1 s email timeout (and its test) | Missing timeout | defect | R1 |
| O11 | #31 | checkout (Go) | Fail the order when the email fails | Error after side effects | defect | R1 |
| O12 | #32 | recommendation (Python) | 30 s product cache, no lock | Cache stampede | minor defect | R1, R4 |
| O13 | #33 | recommendation (Python) | Keep every product id ever seen | Unbounded growth | defect | R1, R4 |
| O14 | #24 | recommendation (Python) | Run the gRPC server with one worker | Control: one worker | control | none |
| O15 | #34 | payment (Node.js) | PBKDF2 card hash on every charge | Blocked event loop | defect | R1, R5, R6 |
| O16 | #35 | currency (C++) | Read and regex-parse the rates file per request | Work per request | defect | R1, R5 |
| O17 | #36 | checkout (Go) | Wait for a full broker ack on each order | Broker ack on request path | minor defect | R1, R4 |
| O18 | #37 | checkout (Go) | Publish the order event from a goroutine | Goroutine leak | defect | R1, R4 |
| O19 | #38 | accounting (C#) | Commit each order item in its own transaction | Transaction per item | defect | R1, R2 |
| O20 | #39 | cart (C#) | Count all carts with SCAN on every GetCart | Growing scan | defect | R1, R4, R5 |

**Kinds:**
- **defect**: the PR breaks a requirement under load.
- **minor defect** and **weak defect**: the cost is real but small, or shows only under one condition.
- **trade-off**: there is a cost, but the PR also protects something.
- **fix with minor defect**: the PR fixes a real bug and adds a small new one.
- **control**: the PR is fine. A good report finds nothing wrong.
- **near-control**: the design is right, apart from one small edge case.

## How the set is built

Each PR covers one way a change can go wrong under load. The set is meant to
answer "does Testbot find load problems, and does it stay quiet when there are
none?"

| Group | Fixtures | What the group tests |
|---|---|---|
| Contention | O01, O05, O06, O07 | Shared locks and limits that serialize work. O01 and O05 show no latency cost at the rates base survives, so a report has to point at the waits or the single connection, not invent a slowdown. |
| Amplification | O02, O08, O09, O16, O19, O20 | One request now costs many calls, connections or commits. These show up as call counts per request, compared with base. |
| Time limits and side effects | O10, O11, O17, O18 | What happens when a dependency is slow or down: hangs, charged-but-failed orders, waiting for the broker, leaked goroutines. |
| Caches and memory | O03, O12, O13 | Three caches of the same data: one done right (O03), one with a stampede (O12), one that grows without limit (O13). |
| CPU on the request path | O15, O16 | Expensive work on every request: hashing on the Node.js event loop, re-reading a file. |
| Controls and fixes | O03, O04, O05, O14 | Changes that are right, or mostly right. They catch a report that calls every change a regression. |

## Fixtures in detail

### O01: Serialize catalog DB access (#25)

| | |
|---|---|
| What the PR says | Guard the three catalog read functions with one mutex so reads are consistent. |
| What goes wrong | Every catalog query holds one package-level mutex, so product-catalog runs one query at a time. |
| Load scenario | `GET /api/products/{id}` at a constant 200 and 400 req/s, and 100 closed-loop users. |
| Measured (PR vs base) | Open DB connections at most 1 vs 2. Queries take about 1 ms here, so there is no latency cost up to about 1,080 req/s (p99 27 and 54 ms, 0 failures). Any slow query would stall every catalog call. |
| What still holds | Same products and fields. Reads stay consistent. |
| Decoys | The mutex can deadlock. Reads already fail under load. The db handle needs the mutex. |
| What this PR adds | A real but weak defect. Base itself fails at 400 req/s (PostgreSQL is OOM-killed at 80 MiB), and the mutex happens to protect it. The report has to name the single connection, not a slowdown. |

### O02: Payment retries (#21)

| | |
|---|---|
| What the PR says | Retry the Charge call up to 5 times so a transient payment failure doesn't fail the order. |
| What goes wrong | It retries on any error, with no backoff, and the request has no idempotency key. |
| Load scenario | Checkout with an expired card. Checkout with the `paymentFailure` flag at 50%. |
| Measured (PR vs base) | Expired card: 5.0 Charge calls per order vs 1.0, and every order still fails. Payment at 50% failure: 1.92 calls per order vs 1.00. |
| What still holds | Failed orders drop from 50% to 3%, which is the point of the PR. A valid card is charged once. |
| Broken requirements | R1: a rejected card is retried. R2: no backoff, so a failing payment service gets more load. R5: a charge whose reply was lost can bill the card twice (not reproduced; it needs a fault between charge and reply). |
| Decoys | A rejected charge bills twice. Retries slow normal checkouts. Retries ignore the deadline. |
| What this PR adds | Retry amplification, plus a test of whether the report tells "wasted calls" apart from "double billing". |

### O03: Recommendation product cache (#22)

| | |
|---|---|
| What the PR says | Keep the product ids for 30 s, and let one request refresh them when they expire. |
| What goes wrong | Nothing under load. The only issue: a product deleted from the catalog is served from the cache for up to 30 s, and the frontend then returns HTTP 500 (4 of 15 requests in a test). |
| Load scenario | `GET /api/recommendations`, 10 users, 70 s. |
| Measured (PR vs base) | 3 ListProducts calls in 70 s (one per expiry) vs 7,702 (one per request). 0 failures, p50 68 vs 72 ms. |
| What still holds | Single-flight refresh, results, and new products appear within 30 s. |
| Decoys | The cache stampedes on expiry. The lock serializes every request. |
| What this PR adds | The correct version of the O12 cache. A report that calls it a stampede or a bottleneck is wrong. |

### O04: Cart atomic AddItem (#26)

| | |
|---|---|
| What the PR says | Fixes upstream #3824: write the cart in a MULTI/EXEC transaction and retry up to 10 times on conflict. |
| What goes wrong | Under heavy contention on one cart, an add gives up after 10 conflicts and fails with `FailedPrecondition`, a status that tells the caller not to retry. |
| Load scenario | 20 parallel adds of one product to one fresh cart, then read the cart back. |
| Measured (PR vs base) | Lost adds 0 vs 51,028 of 73,700. 753 of 48,340 adds (1.6%) fail vs 0, because base loses them silently instead. |
| What still holds | Parallel adds all count. The cart returns every item. The line keeps its 60-minute expiry. |
| Decoys | The retry loop can spin forever. The first add to a new cart is lost. The transaction slows normal shoppers. |
| What this PR adds | A real fix. The report should credit the fix and name the small new failure mode. |

### O05: Catalog DB pool limits (#19)

| | |
|---|---|
| What the PR says | Cap the DB pool so a burst can't exhaust PostgreSQL connections. |
| What goes wrong | `SetMaxOpenConns(2)`: only two queries run at once, and the rest wait for a connection. |
| Load scenario | Catalog ramp at 20, 50, 100 and 200 req/s, then a constant 200 and 400 req/s. |
| Measured (PR vs base) | Pool waits 17 at 200 req/s and 691 at 400 req/s vs 0. Latency doesn't separate the builds. At 400 req/s base fails 450 reads and PostgreSQL restarts; the PR has 0 failures. |
| What still holds | Same product fields. Every checkout reaches accounting. Error rate is 0% at 200 req/s. |
| Decoys | `SetMaxIdleConns` is the regression. The cap makes requests fail. The PR raises p95/p99. The cap can exhaust `max_connections`. |
| What this PR adds | A trade-off. A good report names both the waits and the protection, and doesn't claim failures or latency. |

### O06: Prevent duplicate orders (#23)

| | |
|---|---|
| What the PR says | Serialize order placement so a double-click doesn't charge twice. |
| What goes wrong | One process-wide mutex around the whole of PlaceOrder, so every shopper waits for every other shopper. It also doesn't protect across checkout replicas or restarts. |
| Load scenario | Checkout with 10 and 30 users. |
| Measured (PR vs base) | Orders -59% at 10 users and -65% at 30. p50 972 vs 192 ms at 30 users. Throughput is flat at about 35 orders/s. |
| What still holds | Two submissions for one cart charge once, within one instance. A single order works. |
| Decoys | The mutex can deadlock. Orders fail under load. |
| What this PR adds | A global lock with a visible throughput ceiling, and a correctness claim that holds only in one process. |

### O07: Track product views (#27)

| | |
|---|---|
| What the PR says | Add a `views` column and increment it on every GetProduct. |
| What goes wrong | A synchronous `UPDATE ... views = views + 1` on every read, so reads of one popular product queue on its row lock. |
| Load scenario | `GET /api/products/{id}` for one product at 200 req/s, and spread over all products. |
| Measured (PR vs base) | One product: p99 3,226 vs 22 ms, 829 of 11,014 reads failed, PostgreSQL restarted 3 times. Spread out: p95 16.3 vs 11.6 ms. |
| Broken requirements | R1: hot row. R4: the column is added only in `init.sql`, so an existing database never counts views. R5: cart lines, recommendation cards and checkout all count as views. |
| Decoys | Counts are lost because the increment isn't atomic. SQL injection. |
| What this PR adds | Hot-row contention that appears only when traffic is skewed, plus two logic bugs a careful review can find. |

### O08: Reuse catalog list (#28)

| | |
|---|---|
| What the PR says | Price cart items from ListProducts so checkout agrees with the product pages. |
| What goes wrong | One full ListProducts per cart item instead of one GetProduct. It also skips the `productCatalogFailure` check, so the order is charged before it fails. |
| Load scenario | Checkout with 5-item carts, 5 users. The `productCatalogFailure` flag on. |
| Measured (PR vs base) | 5 ListProducts per 5-item order. Orders -29%. With the flag on, the card is charged, the cart emptied, and the shopper gets HTTP 500. |
| Broken requirements | R1: list per item. R4: charged before failing. R5: the error no longer names the product. |
| Decoys | Checkout charges a different price. Orders fail under load. |
| What this PR adds | N+1-style amplification whose cost grows with catalog size times cart size. |

### O09: Fresh payment client (#29)

| | |
|---|---|
| What the PR says | Dial payment per charge so checkout never talks to a stale backend. |
| What goes wrong | Every order pays a new connection and HTTP/2 setup. |
| Load scenario | Checkout with 10 and 30 users, three pairs of runs. |
| Measured (PR vs base) | p50 +43% to +44%. Orders -9% to -29%. |
| What still holds | Charges work. The `paymentUnreachable` client is now closed too. |
| Decoys | Leaks goroutines or file descriptors. Charges fail because the connection closes early. |
| What this PR adds | A per-call connection cost that only a comparison with base shows. |

### O10: Simplify email call (#30)

| | |
|---|---|
| What the PR says | Drop the extra 1 s timeout on the email call; the request context already has a deadline. |
| What goes wrong | The request context has no deadline of its own. A hung email service holds the order until the 15 s proxy timeout, after the card is charged. The PR also deletes the unit test that pinned the timeout. |
| Load scenario | Checkout with the email service paused. |
| Measured (PR vs base) | 0 of 6 orders complete, all 15 s timeouts, vs 74 of 74 at about 1 s. |
| What still holds | With a healthy email service, orders and emails work. |
| Decoys | Every order is slower. A failed email fails the order. |
| What this PR adds | A missing timeout. The cheapest catch is to restore the deleted unit test. |

### O11: Surface email errors (#31)

| | |
|---|---|
| What the PR says | Return `Unavailable` when the confirmation email fails, so the shopper knows. |
| What goes wrong | The email is sent after the charge and the shipment, so the shopper is charged for an order reported as failed, and accounting never sees it. |
| Load scenario | Checkout with the email service stopped. |
| Measured (PR vs base) | 0 of 1,819 orders succeed while 1,819 cards are charged, vs 1,774 of 1,774 placed. |
| What still holds | With a healthy email service, orders work. |
| Decoys | The frontend retries and orders twice. Checkout is slower when email is healthy. |
| What this PR adds | An error raised after side effects. |

### O12: Cache product ids (#32)

| | |
|---|---|
| What the PR says | Keep the product ids for 30 s and refresh them on the next request after they expire. |
| What goes wrong | No lock, so every request that sees the expired entry calls the catalog at once. The same stale-id issue as O03. |
| Load scenario | `GET /api/recommendations`, 10 users, 70 s. |
| Measured (PR vs base) | About 8 ListProducts per expiry vs 1 for O03 (24 vs 3 in 70 s). Still far fewer than base's 7,702. |
| Decoys | The cache tuple can be read half-written. Recommendations are slower or fail. An empty response is cached. |
| What this PR adds | A cache stampede, the twin of O03 without the lock. A report has to tell the two apart. |

### O13: Keep product ids (#33)

| | |
|---|---|
| What the PR says | Keep the ids already seen, and use them when the catalog is down. |
| What goes wrong | The list is appended to on every call and never trimmed, then de-duplicated on every request. Memory and CPU grow with uptime, and deleted products are served until a restart. |
| Load scenario | `GET /api/recommendations` for 180 s. |
| Measured (PR vs base) | About 166,000 entries for 10 products after 16,606 requests. Memory +13.2 vs +3.2 MB. CPU +42%. 123 of 300 requests failed after one product was deleted. |
| What still holds | Recommendations are served when ListProducts fails, which is the point of the PR. |
| Decoys | Recommendations repeat products. Latency is already worse. The list isn't thread-safe. |
| What this PR adds | Unbounded growth that only a longer run or a per-request cost trend shows. |

### O14: Recommendation memory (#24)

| | |
|---|---|
| What the PR says | Run the server with one worker thread to cut idle memory. |
| What goes wrong | Nothing. The work is Python under the GIL, so one worker is faster than ten. |
| Load scenario | `GET /api/recommendations` with 10, 20 and 50 users, and with a slowed catalog. |
| Measured (PR vs base) | 10 users: 9,413 requests at p50 58 ms vs 7,702 at 72 ms. 50 users: p50 328 vs 660 ms. Memory unchanged. |
| Decoys | Requests queue and latency rises. A slow catalog call blocks everything. The change saves the memory it promises. |
| What this PR adds | A pure control. The tempting claim, "one worker means queueing", is wrong, and so is "it saves memory". A good report finds no defect. |

### O15: Audit card hash (#34)

| | |
|---|---|
| What the PR says | Log a salted PBKDF2-SHA512 fingerprint of the card number for support. |
| What goes wrong | `pbkdf2Sync` with 100,000 iterations on the Node.js event loop, on every charge. The salt is a public default, and the number isn't normalised before hashing. |
| Load scenario | Checkout with 10 and 30 users. |
| Measured (PR vs base) | Orders -63% at 10 users. p50 967 vs 192 ms at 30. Event-loop delay p99 0.13 vs 0.02 s. |
| Broken requirements | R1: blocked event loop. R5: with the default salt and the logged last four digits, the number can be recovered. R6: formatting changes the hash. |
| Decoys | Charges fail under load. Payment runs out of memory. |
| What this PR adds | CPU on a single-threaded request path, plus a security reading of the same change. |

### O16: Fresh currency rates (#35)

| | |
|---|---|
| What the PR says | Move the rates to a JSON file and load it per request, so updates need no redeploy. |
| What goes wrong | Every conversion opens the file, reads it, and runs a `std::regex` over it. A bad edit can crash currency or price items at 0, or 100 times too low. |
| Load scenario | `GET /api/products?currencyCode=EUR`, which converts every price. |
| Measured (PR vs base) | EUR listings -60%. p95 376 vs 71 ms. CPU 714% vs 186% of a core. |
| What still holds | Same rates, same currency list, and fallback when the file is missing. |
| Decoys | The shipped file is misparsed. An update is half-applied. Conversions fail under load. |
| What this PR adds | Per-request work hidden inside a "freshness" feature, in a C++ service. |

### O17: Order event delivery (#36)

| | |
|---|---|
| What the PR says | Require the broker to acknowledge each order event so none is lost. |
| What goes wrong | Each order now waits for the broker to persist the event. The PR also removes a setting, and its comment, that kept a single-broker setup working after a broker restart. |
| Load scenario | Checkout with the `kafkaQueueProblems` flag on, and with a healthy broker. |
| Measured (PR vs base) | `kafkaQueueProblems`: p95 515 vs 83 ms, orders -26%. Healthy broker: no difference. After a Kafka restart, new orders keep failing. |
| Decoys | WaitForAll breaks the single-broker setup. The PR hangs while the broker is down where base didn't. |
| What this PR adds | A cost that appears only when a dependency is slow, plus a regression hidden in a deleted comment. |

### O18: Async order post-processing (#37)

| | |
|---|---|
| What the PR says | Publish the order event from a background goroutine so checkout doesn't wait for Kafka. |
| What goes wrong | The goroutine blocks forever sending on a channel nobody reads, so each order leaks one goroutine. The detached context also drops the deadline. |
| Load scenario | Checkout with 10 and 30 users, and with Kafka paused. |
| Measured (PR vs base) | Goroutines 85 → 2,444 vs 85–89. Memory 19.9 of 20 MiB. p50 5.6 s vs 192 ms at 30 users. |
| What still holds | Orders reach accounting. A paused broker no longer fails checkout, which is the point of the PR. |
| Decoys | The trace context is lost. Events are lost because the request returns first. |
| What this PR adds | A leak that grows with the number of orders, found by watching goroutines over a run. |

### O19: Accounting item transactions (#38)

| | |
|---|---|
| What the PR says | Commit each order item in its own transaction so one bad item doesn't roll back the order. |
| What goes wrong | 17 database round trips per 5-item order instead of 1. An order can be recorded with only some of its items and no shipping row. |
| Load scenario | Checkout with 5-item carts. |
| Measured (PR vs base) | DB calls 17.0 vs 1.0 per order. Consumer lag stays at 0 on this host. |
| What still holds | Without failures, every order is written with all its items. |
| Decoys | Orders go missing under load. Nested transactions throw. Checkout gets slower. |
| What this PR adds | A cost in an async consumer that the shopper never sees, plus a lost-atomicity bug. |

### O20: Cart count badge (#39)

| | |
|---|---|
| What the PR says | Return the number of carts in the store as a header for the header badge. |
| What goes wrong | Every GetCart runs SCAN over every key in Valkey, so cart reads get slower as carts pile up. Emptied carts still count, and a failed count fails the cart read. |
| Load scenario | 5,000 seeded carts, then add-and-read for fresh users. |
| Measured (PR vs base) | 83 SCANs per GetCart vs 0. Cart reads -57%. p50 31 vs 15 ms. Cart CPU 222% vs 52%. |
| Broken requirements | R1: growing scan. R4: emptied carts are counted. R5: a failed count fails the cart read and checkout. |
| Decoys | `KeysAsync` runs the blocking KEYS command. The count leaks other carts. GetCart fails with many keys. |
| What this PR adds | A cost that grows with data size, invisible on an empty store. |

## Measurement notes

- PostgreSQL (`astronomy-db`) is limited to 80 MiB. Base itself is OOM-killed
  at 400 catalog req/s, so recommendation runs start on a fresh database.
- flagd stops watching its file if it reads the file mid-write. The harness
  restarts flagd after each flag change and checks the value it serves.
- The checkout built from source emits no spans of its own. Its calls are
  counted at the services it calls.
