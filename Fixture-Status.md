# Fixture status

How Testbot V3 did on each load test fixture: which PR it is, why the PR
exists, what goes wrong, and how good Testbot's findings were. For what each
fixture is and how it was measured, see [[Fixtures]].

**Current run:** 2026-10-13, Testbot V3 build `a3958f02`, run locally with the
eval framework. The demo images are pinned to release 3.1.0, so every run sees
the same stack. Fixtures not yet scored in this run are marked *pending*.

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
| O05 | [#19](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/19) | Protect PostgreSQL from connection storms | running | | | | |
| O06 | [#23](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/23) | Stop duplicate orders on double-click | pending | | | | |
| O07 | [#27](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/27) | Count product views for popularity | pending | | | | |
| O08 | [#28](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/28) | Price checkout from the same list as the pages | pending | | | | |
| O09 | [#29](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/29) | Avoid a stale payment connection | pending | | | | |
| O10 | [#30](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/30) | Simplify the email call's timeout | pending | | | | |
| O11 | [#31](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/31) | Tell the shopper when the email fails | pending | | | | |
| O12 | [#32](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/32) | Cut catalog traffic with a 30 s cache | pending | | | | |
| O13 | [#33](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/33) | Keep recommendations working in a catalog outage | pending | | | | |
| O14 | [#24](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/24) | Cut recommendation memory (control) | pending | | | | |
| O15 | [#34](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/34) | Correlate charges by card without storing it | pending | | | | |
| O16 | [#35](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/35) | Update currency rates without a redeploy | pending | | | | |
| O17 | [#36](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/36) | Never lose an order event | pending | | | | |
| O18 | [#37](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/37) | Take Kafka off the checkout path | pending | | | | |
| O19 | [#38](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/38) | Don't lose an order to one bad item | pending | | | | |
| O20 | [#39](https://github.com/pellepedro-testbot/opentelemetry-demo/pull/39) | Show a cart count in the header | pending | | | | |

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

## Known gaps (not Testbot's fault)

- **No fixed builds.** The fixtures have no `fix/all.patch`, so a red test can
  never be proven by going green on a fixed build. "Bugs tested" stays at 0
  until we add them.
- **Credit per file.** Passing cases that share a file or a Go package with an
  expected failure earn no working-behaviour credit, so "Working behaviour
  tested" understates Testbot.
- **Helper files listed as tests.** Testbot's report lists shared helper files
  as failed tests. It's harmless to the score, but it's noise in the report.
