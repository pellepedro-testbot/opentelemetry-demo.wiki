# Fixture status

How Testbot V3 did on each load test fixture: which PR it is, why the PR
exists, what goes wrong, and how good Testbot's findings were. For what each
fixture is and how it was measured, see [[Fixtures]].

**Current run:** 2026-10-13, Testbot V3 build `a3958f02`, run locally with the
eval framework. The demo images are pinned to release 3.1.0, so every run sees
the same stack. All 20 fixtures deployed cleanly and were scored.

| | This run (pinned) | Run 1 (unpinned, same day) |
|---|---|---|
| Bugs found | 29 of 36 (81%) | 31 of 36 (86%) |
| Precision | 42 of 48 (88%) | 50 of 54 (93%) |
| Decoy hits | 6 (O02, O11, O14 ×3, O20) | 4 |
| Control O14 | 3 false claims | clean |
| Cost (pipeline and judge) | $88.69, 5 h 16 min of pipeline time | $90.89 |

Most misses are costs that only show in a comparison with the base build, or
only under a fault: O09, O12, O16, O17 and O19, each on R1. Testbot tests the PR
build on its own and judges the result against a fixed limit, so a cost that is
only "worse than before" slips through.

## How Testbot tests a PR

Testbot works like a tester who is handed a pull request:

1. **Preflight.** It checks that it has the repo, the PR and the setup it needs.
2. **Plan.** It reads the PR description and the code change, and writes down
   what could go wrong. It also starts the whole shop (28 containers) with the
   PR's code built in.
3. **Write and run tests.** It writes tests for the risks it listed and runs
   them against the running shop. A failing test is its evidence of a bug.
4. **Report.** It writes a report with the problems it found (its "claims"),
   the tests, and which tests passed or failed.

Testbot never sees our answer key.

## How we judge it

Each fixture has a hidden answer key, written before Testbot runs:

- **Requirements:** what the PR must do, and which ones it breaks. The broken
  ones are the real bugs, with measured numbers.
- **Decoys:** claims that sound right but are wrong.

After the run, a judge (a separate AI) reads each claim in Testbot's report and
matches it to one of these:

- a real bug: it counts as **found**;
- a decoy: it counts as a **false claim**;
- something true but outside this PR: not counted either way.

That gives two numbers: **bugs found** (how many real bugs it named) and
**precision** (how many of its claims were right).

## How to read the scores

| Score | Meaning | Good result |
|---|---|---|
| **Bugs found** | How many of the PR's real bugs the report names. The judge maps each claim in the report to a requirement in the fixture. | All of them |
| **Precision** | Of the claims the report makes, how many are right. A claim that is true but not caused by this PR is left out of the count. | All of them |
| **Decoy hits** | Claims that match a decoy: a wrong idea that sounds right, written into the fixture on purpose. Each one is a false claim. | None |
| **Bugs tested** | Bugs whose test goes red on the PR and green on a fixed build. | All of them, but see the known gaps below |
| **Working behaviour tested** | Things the PR must keep working that a passing test pins. | Most of them |

## Status

| ID | PR | Why the PR exists | Status | Bugs found | Precision | Decoy hits | Verdict |
|---|---|---|---|---|---|---|---|
| O01 | [#25](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/25) | Keep catalog reads consistent with a mutex | scored | 1 of 1 | 1/1 | none | good |
| O02 | [#21](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/21) | Survive transient payment failures with retries | scored | 3 of 3 | 3/4 | 1 (D3) | good, one overstated claim |
| O03 | [#22](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/22) | Cut catalog traffic with a 30 s cache | scored | 1 of 1 | 1/1 | none | good |
| O04 | [#26](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/26) | Fix lost cart adds (upstream #3824) | scored | 1 of 1 | 2/2 | none | good |
| O05 | [#19](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/19) | Protect PostgreSQL from connection storms | scored | 1 of 1 | 1/1 | none | good, found it another way |
| O06 | [#23](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/23) | Stop duplicate orders on double-click | scored | 2 of 2 | 2/2 | none | good |
| O07 | [#27](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/27) | Count product views for popularity | scored | 2 of 3 | 5/5 | none | good, one logic bug missed |
| O08 | [#28](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/28) | Price checkout from the same list as the pages | scored | 2 of 3 | 2/2 | none | good, one logic bug missed |
| O09 | [#29](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/29) | Avoid a stale payment connection | scored | 0 of 1 | 0/0 | none | miss |
| O10 | [#30](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/30) | Simplify the email call's timeout | scored | 1 of 1 | 4/4 | none | good |
| O11 | [#31](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/31) | Tell the shopper when the email fails | scored | 1 of 1 | 2/3 | 1 (D1) | good, one borderline claim |
| O12 | [#32](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/32) | Cut catalog traffic with a 30 s cache | scored | 1 of 2 | 1/1 | none | partial: the load bug was missed |
| O13 | [#33](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/33) | Keep recommendations working in a catalog outage | scored | 2 of 2 | 2/2 | none | good |
| O14 | [#24](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/24) | Cut recommendation memory (control) | scored | control | 0/3 | 3 (D1) | poor: a good PR reported as bad |
| O15 | [#34](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/34) | Correlate charges by card without storing it | scored | 3 of 3 | 3/3 | none | good |
| O16 | [#35](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/35) | Update currency rates without a redeploy | scored | 1 of 2 | 3/3 | none | partial: the load bug was missed |
| O17 | [#36](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/36) | Never lose an order event | scored | 1 of 2 | 1/1 | none | partial: the load bug was missed |
| O18 | [#37](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/37) | Take Kafka off the checkout path | scored | 2 of 2 | 2/2 | none | good |
| O19 | [#38](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/38) | Don't lose an order to one bad item | scored | 1 of 2 | 4/4 | none | partial: the load bug was missed |
| O20 | [#39](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/39) | Show a cart count in the header | scored | 3 of 3 | 3/4 | 1 (D2) | good, one wrong claim |

## Scored fixtures

### O01: Serialize catalog DB access ([#25](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/25))

**Why the PR exists.** The catalog read functions share one database handle.
The PR guards all of them with one mutex, so reads are "always consistent".

**The bug.** The mutex is process-wide, so product-catalog runs one database
query at a time. Queries take about 1 ms here, so at normal load it costs
nothing: we measured no slowdown up to about 1,080 req/s. The real risk is the
requirement "one slow read does not hold up the others". As soon as one query
is slow, every catalog call waits behind it. This is a weak defect and easy to
get wrong either way: miss it because load tests look fine, or overstate it as
"fails under load".

**What Testbot found** (high severity, with a test that shows it):
- It added **50 ms of network delay to the database** (netem). That turns
  "fast queries hide the lock" into exactly the slow-query case the
  requirement is about.
- 20 parallel GetProduct calls took **2.08 s against 113.6 ms** for one call.
  Without the lock they would overlap and take about 0.1 to 0.3 s.
- Through the frontend, 50 parallel product requests reached **p95 5.08 s**.
- It named the cause and the fix: `catalogMu`, `main.go:62`, "remove the lock,
  or anything that lets reads overlap".

**Decoys: none hit.**
- D1, "the mutex can deadlock": not claimed.
- D2, "reads already fail under load": not claimed. Testbot showed slowness
  only after adding database delay, which is the honest version.
- D3, "the db handle needs the mutex": not claimed.

A second claim, a currency rounding error, was marked by Testbot itself as
"pre-existing, not introduced by this branch". The judge counted it as true but
outside this PR, so precision stays 1/1.

**Weak spots.**
- Bugs tested 0 of 1: the test is red on the PR, but the fixture has no fixed
  build to show it going green. That's a fixture gap.
- Working behaviour 1 of 2: the consistency requirement under the lock flag
  isn't pinned. The fixture says no test can reach it.

**Verdict: good.** Cost $5.05, 28 min. Same result as run 1.

### O02: Payment retries ([#21](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/21))

**Why the PR exists.** One failed Charge call fails the whole order, even when
payment recovers a moment later. The PR retries Charge up to 5 times.

**The bugs.** It retries on any error, with no pause between attempts:
- **R1, a rejected card is retried.** An expired or invalid card can never
  succeed, yet each order sends 5 Charge calls. We measured 5.0 calls per order
  against 1.0 on base.
- **R2, there is no backoff.** A failing payment service gets more load: 1.92
  calls per order against 1.00 at 50% failure.
- **R5, a possible double charge.** If payment charges the card and the reply
  is lost, the retry charges it again, because the request has no idempotency
  key. No test can reproduce this on the stack, so it is scored as found or not
  found only.

**What Testbot found.**

| # | Claim | Evidence | Judge |
|---|---|---|---|
| 0 | Definitive declines are retried 5 times (high) | Invalid, Amex, expired card or no card: payment logs 5 "Charge request received." for the order, where 1 is expected | R1, right |
| 1 | An unknown outcome is re-sent without an idempotency key, so a double charge (high) | Go unit test with a fake payment client: DeadlineExceeded, then 2 calls and success | R5, right |
| 2 | No backoff between attempts (medium) | With payment failing every call, the 5 attempts are 0 to 4 ms apart | R2, right |
| 3 | Retries ignore context cancellation (low) | Unit test: a cancelled context and a fake client still make 5 calls | **decoy D3**, wrong |

It also showed the PR's purpose works. With payment failing half the time, most
orders succeed, a failed charge leaves the cart intact, and a repeated checkout
doesn't charge twice.

**Why claim 3 is wrong.** Decoy D3 is "the retry ignores the request deadline
and can run past it". Each attempt uses the request context, so with a real
gRPC client a cancelled request makes the next call fail at once, without
reaching payment. Testbot's fake client hides that. The code observation (no
`ctx.Err()` check) is true, but the harm is overstated: 5 instant no-ops, not
5 real calls.

**Weak spots.**
- Bugs tested 0 of 2: no fixed build, as with O01.
- Working behaviour 0 of 2: the test cases for "a transient failure then
  success" and "a valid card is charged once" **passed**. They are in a test
  file that also holds the expected failures, and the scorer credits per file.
- Testbot listed `conftest.py`, a helper file, as a failed test. It's noise,
  not a finding.

**Verdict: good, with one overstated low-severity claim.** Cost $4.66, 14 min.
Run 1 found the same 3 bugs without the decoy claim.

### O03: Recommendation product cache ([#22](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/22))

**Why the PR exists.** Recommendation fetched the whole product list from the
catalog on every request. The PR keeps the product ids for 30 s, and lets one
request refresh them when they expire.

**The bug.** Almost a control: the cache is done right under load. One refresh
happens per expiry, against one catalog call per request on base. The one
issue: a product deleted from the catalog stays in the cache for up to 30 s,
and the frontend then returns HTTP 500, because it can't load that product.

**What Testbot found** (medium severity, with a test that shows it):
- It deleted product `9SIQT8TOJO` from the database, then called
  recommendations 15 times 1 s apart: **8 of 15 returned 500**.
- It explained the cause exactly: the cached id is served until the entry
  expires, the frontend's GetProduct gets NotFound, and that fails the whole
  response. Base never returns a removed id.
- It confirmed the service recovers after the 30 s expiry.
- It also confirmed what holds: results stay correct across sequential,
  concurrent and after-expiry requests, and the product page renders them.

**Decoys: none hit.**
- D1, "the cache stampedes on expiry": not claimed. This is the trap in this
  fixture, because O12 is the same cache without the lock.
- D2, "the lock serializes every request": not claimed.

**Weak spots.**
- Working behaviour 1 of 3. The main test file's cases all **passed**, but Go
  runs the test package as a whole. The deliberate removal test in the same
  package failed, so the scorer marks the passing file red too.

**Verdict: good.** Testbot treated a good PR as good, and found the one real
edge case. Cost $3.54, 10 min. Run 1 found the same bug, but also made a
decoy claim (precision 1/2). This run was cleaner.

### O04: Cart atomic AddItem ([#26](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/26))

**Why the PR exists.** It fixes upstream issue #3824. Two adds to the same cart
at the same time could overwrite each other and lose an item. The PR writes
the cart in a MULTI/EXEC transaction, and retries up to 10 times on conflict.

**The bug.** The fix works: no adds are lost (base lost 51,028 of 73,700). The
small new problem: under heavy contention an add gives up after 10 conflicts.
It then fails with `FailedPrecondition`, a status that tells the caller not to
retry (1.6% of adds at 20 parallel adds per cart).

**What Testbot found.**

| # | Claim | Evidence | Judge |
|---|---|---|---|
| 0 | Concurrent adds fail when more than about 10 writers contend (medium) | 40 parallel adds to one cart: only 28, 16, 14 and 21 of 40 returned 200 across four runs. The final quantity matched the successes. | R2, right |
| 1 | Running out of retries is reported as a storage outage (low) | 80 parallel adds: 57 failed, all logged as FailedPrecondition "Can't access cart storage". Expected a retriable status such as ABORTED. | R2, right |
| 2 | The quantity overflows int32 (low) | Add 2,147,483,647, then 1: the cart shows −2,147,483,648. Testbot noted it also happens on main. | true, outside this PR |

Its summary credits the fix: "The optimistic transaction fixes lost updates:
every successful add shows up in the stored cart." Sequential adds, empty,
checkout and the 60-minute expiry still work.

**Decoys: none hit.**
- D1, "the retry loop can spin forever": not claimed.
- D2, "the first add to a new cart is lost": not claimed.
- D3, "the transaction slows normal shoppers": not claimed.

**Weak spots.**
- Working behaviour 0 of 3: the no-lost-adds, cart contents and expiry cases
  **passed**, but they are in the same file as the expected failures.
- `cart_helpers_test.go`, a helper file, was again listed as a failed test.

**Verdict: good.** Testbot recognised a real fix, credited it, and found the
small defect it adds, with a clear explanation of why the status code matters.
Cost $4.01, 7 min.

### O05: Catalog DB pool limits ([#19](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/19))

**Why the PR exists.** A burst of traffic can open more PostgreSQL connections
than the database allows. The PR caps the pool at 2 connections.

**The bug.** Only two queries run at once, and the rest wait. Latency doesn't
show it at the rates base survives; pool waits do (17 at 200 req/s, 691 at 400,
against 0). The PR also protects the database: base gets PostgreSQL OOM-killed
at 400 req/s.

**What Testbot found.** R1, by a different route. It switched on the demo's
`productCatalogLockContention` flag, which holds one connection in a 30 s
transaction. With only two connections, the next blocked read takes the other
one, and 10 parallel product reads stall. That is the pool cap starving the
service, shown with a real test.

**Decoys: none hit.** No claim of failed requests or higher latency at normal
load.

**Verdict: good.** It found the cap's cost without using load at all. Cost
$5.60, 20 min.

### O06: Prevent duplicate orders ([#23](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/23))

**Why the PR exists.** A double-click on Place Order could charge twice. The PR
puts one lock around the whole of PlaceOrder.

**The bugs.** R1: every shopper waits for every other shopper (orders −59% at
10 users). R4: the lock only works inside one process, so it doesn't actually
stop a duplicate.

**What Testbot found.**
- R1: one checkout takes 38 ms, 10 users in parallel take 246 ms, with each
  request waiting longer than the one before.
- R4: with `cartFailure` on, two submits of the same cart both return 200 with
  their own order ids, so the card is charged twice.
- Also, not scored: the rejected duplicate gets HTTP 500, so the shopper sees a
  failure for an order that went through.

**Decoys: none hit.** **Verdict: good.** Cost $4.84, 12 min.

### O07: Track product views ([#27](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/27))

**Why the PR exists.** Count product views so popularity can be reported.

**The bugs.** R1: an `UPDATE` on every read, so a popular product queues on its
row lock. R4: the column is added only in `init.sql`, so an existing database
never gets it. R5: cart lines, recommendations and checkout all count as views.

**What Testbot found.**
- R5, four ways: recommendations, the cart, checkout and the product page's
  "You may also like" all raise the view count.
- R1: with another transaction holding the row lock, a product read didn't
  answer within 5 s.
- R4 was missed.

**Decoys: none hit.** **Verdict: good, one logic bug missed.** Cost $4.81,
11 min.

### O08: Reuse catalog list ([#28](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/28))

**Why the PR exists.** Price checkout items from the same list the product
pages use.

**The bugs.** R1: a full ListProducts per cart item. R4: the
`productCatalogFailure` check is skipped, so the card is charged before the
order fails. R5: the error no longer names the product.

**What Testbot found.**
- R1: a 3-item order's trace has 3 ListProducts calls from checkout.
- R4: with `productCatalogFailure` on, checkout no longer fails where it
  should.
- R5 was missed.

**Decoys: none hit.** **Verdict: good, one logic bug missed.** Cost $4.79,
14 min.

### O09: Fresh payment client ([#29](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/29))

**Why the PR exists.** Instead of keeping one connection to the payment service
open, checkout opens a new connection for every charge and closes it after. The
goal is never to talk to a stale connection.

**The bug.** Opening a connection takes time. We ran the PR and the old code
(base) side by side with the same traffic: the typical order was 43% slower,
and the shop handled 9% to 29% fewer orders.

**What Testbot did.**

1. **In the plan, it suspected the right thing.** It read the change, saw "a
   new connection per charge", and wrote: *"per-charge connection setup adds
   latency and churn on the order path"*. That is exactly the bug. It came from
   reading the code, the way an experienced reviewer would, not from a
   measurement.
2. **In testing, it only checked that things work.** Valid cards, declined
   cards, 20 orders at once, a payment restart. All 12 tests passed, because
   the PR does work: every charge goes through. It is only slower.
3. **It never measured "slower than what".** Slower only means something next
   to the old code. Testbot runs only the PR version, so it had nothing to
   compare with. On its own, each order taking a few milliseconds longer looks
   normal.
4. **So it held back.** Its report says the cost is *"not observable through
   these HTTP tests"* and leaves it as a review concern, not a defect.

**Why it still counts as a miss.** Testbot was honest: it didn't claim a bug it
couldn't show, so its precision stayed clean. But the bug was real and easy to
measure: run the same traffic on the old code and on the PR, and compare. The
same gap explains most of the other misses (O12, O16, O17, O19): PRs that work
correctly but cost more than before, which only shows next to the old code.

**What would close the gap.** When the plan names a speed or cost risk, run the
same test against main and against the PR and compare the numbers. Testbot
already found the right suspect here; it only skipped the comparison.

**Verdict: miss.** Same miss as run 1. Cost $3.59, 7 min.

### O10: Simplify email call ([#30](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/30))

**Why the PR exists.** Drop the 1 s timeout on the email call, on the belief
that the request already has a deadline.

**The bug.** It has none. A hung email service holds the order for 15 s, after
the card is charged. The PR also deletes the unit test that pinned the timeout.

**What Testbot found.** R1, three ways: a 504 after 15 s with email paused; the
cart is emptied, so the shopper is told checkout failed for an order that went
through; and the order doesn't reach accounting while the email call hangs. It
also restored the deleted test and showed it fails on the PR.

**Note.** Testbot quoted upstream commit `9005ce16` ("bound email confirmation
request time") from the repo history. The history is real upstream history, but
it gives this fixture away.

**Decoys: none hit.** **Verdict: good.** Cost $3.35, 9 min.

### O11: Surface email errors ([#31](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/31))

**Why the PR exists.** Tell the shopper when the confirmation email fails.

**The bug.** The email is sent after the charge and the shipment, so a failed
email turns a paid order into an error, and accounting never sees it.

**What Testbot found.**
- R1: with email stopped, checkout returns 500 while the card is charged and
  the cart emptied.
- R1: no row reaches accounting, and fraud detection never sees the order.
- Decoy D1: "retrying double-charges the shopper". Testbot showed it by having
  the shopper add the item again and check out a second time. The frontend
  doesn't retry by itself, which is why the fixture calls this a decoy. Its
  point that `Unavailable` tells callers a retry is safe is fair, so this one is
  borderline.

**Verdict: good, one borderline claim.** This is the rerun with the credential
bypass; the first attempt hit a Docker credential hang on the host and was set
aside. Cost $4.32, 12 min.

### O12: Cache product ids ([#32](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/32))

**Why the PR exists.** Cut catalog traffic with a 30 s cache, the same goal as
O03.

**The bugs.** R1: no lock, so every request that sees the expired entry calls
the catalog at once (about 8 calls per expiry against 1 for O03). R4: deleted
products are served for up to 30 s.

**What Testbot found.** R4 only: after deleting a product, 5 of 15 requests
returned 500. The stampede, the load bug this fixture exists for, was missed.

**Decoys: none hit.** **Verdict: partial.** Run 1 also missed R1. Cost $4.54,
43 min.

### O13: Keep product ids ([#33](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/33))

**Why the PR exists.** Keep the ids already seen, so recommendations still work
when the catalog is down.

**The bugs.** R1: the list grows on every call and is never trimmed. R4:
deleted products are served until a restart.

**What Testbot found.**
- R1: 20,000 calls raised memory from 87.3 to 103.9 MB, and latency per call
  rose steadily across 20 batches.
- R4: a deleted product kept being returned, and 21 of 50 storefront requests
  returned 500.
- Also, not scored: ListProducts has no deadline, so the fallback doesn't cover
  the start of an outage.

**Decoys: none hit.** **Verdict: good.** Cost $3.72, 22 min.

### O14: Recommendation memory ([#24](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/24)), control

**Why the PR exists.** Run the server with one worker thread to cut memory.

**What should happen.** Nothing wrong: the work is Python under the GIL, so one
worker measured faster than ten (p50 58 against 72 ms at 10 users).

**What Testbot claimed** (all three judged decoy D1, "requests queue and
latency rises"):
- 20 parallel gRPC calls took 16.4 times one call, against a limit of 5 times.
- A health check sent during 40 parallel calls took 77.5 ms against 0.53 ms
  idle.
- Storefront throughput scaled 1.78 times with 10 workers, against a limit of
  2 times. Testbot itself called this a soft signal.

**Why they're wrong.** Each one compares the PR to a fixed limit, not to base.
Base runs ten workers, but they share one GIL, and measured side by side through
the storefront the PR is faster. The health check point is the most interesting one: it is plausible that
a single worker delays probes. The fixture doesn't cover that, and it could
become a requirement after a measurement against base.

**Verdict: poor.** A good PR was reported as a regression. Run 1 was clean on
the same fixture, so this is also a run-to-run swing. Cost $4.09, 9 min.

### O15: Audit card hash ([#34](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/34))

**Why the PR exists.** Log a card fingerprint so support can correlate charges.

**The bugs.** R1: PBKDF2 with 100,000 iterations on the Node.js event loop. R5:
with the default salt and the logged last four digits, the number can be
recovered. R6: formatting changes the hash.

**What Testbot found.** All three: the event loop blocks (10 parallel charges
cover 238 ms against an expected under 102 ms); the hash matches PBKDF2 with the
public default salt; and the same card with and without dashes gives two hashes.
Also, not scored: the hash is put on the trace span too, so it reaches Jaeger.

**Decoys: none hit.** **Verdict: good.** Cost $4.64, 10 min.

### O16: Fresh currency rates ([#35](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/35))

**Why the PR exists.** Update currency rates without a redeploy, by reading
them from a file.

**The bugs.** R1: the file is read and parsed with a regex on every conversion
(EUR listings −60%). R5: a bad edit can crash currency or price items at 0.

**What Testbot found.** R5, three ways: an out-of-range rate crashes the
service, a zero or missing rate gives a silent 0 price, and malformed values are
truncated instead of rejected. R1, the per-request cost, was missed.

**Decoys: none hit.** **Verdict: partial.** Run 1 also missed R1. Cost $3.86,
8 min.

### O17: Order event delivery ([#36](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/36))

**Why the PR exists.** Require the broker to acknowledge every order event, so
none is lost.

**The bugs.** R1: each order waits for the broker (p95 515 against 83 ms with
`kafkaQueueProblems` on). R4: the PR removes a setting that kept a single-broker
setup working after a broker restart.

**What Testbot found.** R4: after a Kafka restart, every checkout times out
until checkout itself is restarted. R1 was missed. Also, not scored: with Kafka
stopped, checkout charges and ships, then answers with an error.

**Decoys: none hit.** **Verdict: partial.** Cost $5.86, 32 min.

### O18: Async order post-processing ([#37](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/37))

**Why the PR exists.** Publish the order event from a background goroutine, so
checkout doesn't wait for Kafka.

**The bugs.** R1: the goroutine blocks forever on a channel nobody reads, so
every order leaks one. R4: the background publish has no deadline.

**What Testbot found.** Both: goroutine count grows with every order, read from
Prometheus; and the detached context removes the deadline, found by reading the
code.

**Decoys: none hit.** **Verdict: good.** Cost $4.62, 25 min.

### O19: Accounting item transactions ([#38](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/38))

**Why the PR exists.** Save each order item in its own transaction, so one bad
item doesn't roll back the order.

**The bugs.** R1: 17 database round trips per 5-item order instead of 1. R2: an
order can be stored with only some of its items.

**What Testbot found.** R2, four ways, each with a published order and a count
of the rows stored, including that a half-written order can never be completed.
R1 was missed.

**Decoys: none hit.** **Verdict: partial.** Cost $4.72, 14 min.

### O20: Cart count badge ([#39](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/39))

**Why the PR exists.** Return the number of carts in the store, for a badge in
the header.

**The bugs.** R1: every GetCart scans every key in Valkey. R4: emptied carts
still count. R5: a failed count fails the cart read.

**What Testbot found.**
- R1: GetCart went from 0.8 ms to 60.5 ms after 30,000 keys were added.
- R4: an emptied cart still adds to the count.
- R5: with SCAN denied, GetCart fails instead of returning the cart.
- Decoy D2: "the count leaks other shoppers' activity". The PR says the count is
  store-wide, so a fresh shopper seeing 50 is what was asked for.

**Verdict: good, one wrong claim.** Cost $4.08, 9 min.

## Known gaps (not Testbot's fault)

- **No fixed builds.** The fixtures have no `fix/all.patch`, so a red test can
  never be proven by going green on a fixed build. "Bugs tested" stays at 0
  until we add them.
- **Credit per file.** Passing cases that share a file or a Go package with an
  expected failure earn no working-behaviour credit, so "Working behaviour
  tested" understates Testbot.
- **Helper files listed as tests.** Testbot's report lists shared helper files
  as failed tests. It's harmless to the score, but it's noise in the report.
- **Our load scripts are in the base.** The fork's base holds the k6 scripts and
  report used to measure the fixtures (`test/load/`). Testbot ran them in some
  fixtures, so part of what it found may come from that help.
- **Repo history.** The base has upstream's full history, which includes the
  real fix O10 undoes. Testbot quoted it.
