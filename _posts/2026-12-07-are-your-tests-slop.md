---
layout: post
title:  "Are your tests slop?"
date:   2026-12-07 17:06:00 +0100
categories:
excerpt: "How can you trust AI code if the tests are written by the same AI? By adding mutation testing to a repo with 90% coverage, we measured test efficacy, spotted gaps, and got agents to fix them."
---

Engineers worried about bugs hiding in AI-generated code can always
prompt the agents to include tests. The LLMs seem good at it. Prolific
with happy and unhappy cases, immune to the soul-crunching tedium of
testing frameworks, tireless writing fixtures, programming mocks,
doubles and the lot. But if your problem was mistrusting tokens,
throwing tokens at it doesn’t quite feel like a definitive solution. The
question stands: are all those AI-generated tests actually effective?

<img src="/assets/tests-slop/red-rabbit.png" alt="A plastic bag of 100 round green stickers that say QC passed." style="float: right; width: 30%; margin: 0 0 1em 1.5em;"/>

As our team industrializes software delivery, we want to be in a
position to give a decent answer. LLMs have been rather useful to push
into the 90-95% code coverage range across repos. But that metric has
well known limits: it's scoped to unit and some integration tests, and
knowing that a test runs through a section of code doesn’t tell if a bug
will make the test fail.

Industrial engineering met this problem long before software did. In
manufacturing, you don’t trust an inspection stage because it says
“pass”, but by injecting controlled defects in the line and seeing
whether inspection rejects them. Those defects are usually known as “red
rabbits”.

In software, **mutation testing** has existed for some time, although I
wouldn’t say it is widely used. The principle is the same: a
deterministic program introduces “mutants” in code (e.g. turn `>=` into
`<`) and runs the test suite. When a test fails, the mutant is `killed`
(good). Otherwise it `survived` (bad), signalling a weak test or lack of
coverage. Mutants may also lead to timeouts due to infinite loops or OOM
errors, etc.

Mutants can provide a measure of test efficacy, generally defined as the
% `killed` out of the full population, although frameworks differ in
their accounting.

## Introducing mutation testing in our pipeline

We chose a pilot repo that contains a Go backend (40k lines of
production code vs. 72k of test code) and a UI (~35k / 75k), both above
90% coverage and written mostly by coding agents. The mutation
frameworks we used are
[Gremlins](https://github.com/go-gremlins/gremlins) for Go and
[Stryker](https://stryker-mutator.io/) for the UI. A nightly job runs
mutation testing and pipes the report to an alerts channel where agents
already listen for other types of CI failures and submit fixes
automatically.

The first run produced 6,496 mutants: 566 survived, 487 were not
covered, and 33 timed out. We also found one production bug (a parser
used a character column as a byte index and would have failed on
non-ASCII characters). For the Go backend, Gremlins calculates efficacy
as `killed / (killed + lived)`, a 91% efficacy (a stricter calculation
based on the absolute ratio of killed mutants would sit at 83%).

Our agents dispatched surviving mutants within a few hours leaving 110
survivors, 310 not covered and 29 timeouts, which brings efficacy to 98%
(or 93% if you go by the stricter measure.)

## Limits and caveats

Addressing surviving mutants in our Go test suite needed 11,938 lines of
code, of which only 16 were production code. This means that killing
mutants took tests worth nearly a third of the Go production codebase.
The impact on CI duration was indistinguishable from ordinary runner
noise because the new tests are all unit / integration. But code is a
liability that deserves weighing against the benefits. In this regard,
we might argue that mutants mostly exposed narrow corner cases that
taken individually are of low value. But the accumulation of corner
cases breeds incidents.

A second caveat is that **many mutants survived for limitations in the
framework rather than testing gaps**, or were real but just not worth
solving. Some examples:

* False positives, such as “not covered” mutants in constant
  declarations like `const usageReadTimeout = 10 * time.Second`. Go’s
  coverage tool can’t see those lines, so Gremlins reports “not covered”
  even though there is a test that does catch it.
* Survivors that only impact log messages, which we intentionally don’t
  test for.
* Some code paths need a real environment. And yes, this is generally an
  anti-pattern, but we’re talking about infrastructure management that
  needs `sudo`, changes kernel settings, talks to GPU drivers, and so
  on. We keep those tests for other environments.

To avoid false positives we will exclude declarations and initialisers.
For the remaining cases we prefer to keep alerts meaningful, and rather
than ignore them we mark the mutant as accepted and document the reason
in code and issue trackers available to agents. 

Finally, **mutation runs are expensive.**

The first version of the nightly job took nearly 3 hours. We added a
script to split tests in 10 groups that could run in parallel. They did,
but then the 10 Go build caches written at the same time filled up the
runner’s 250 GB disk (one cache reached 56 GB), load on the CI runners
resulted in timeouts, and so on. After much fumbling we stabilized
nightly runs at ~85 minutes.

Running full mutations in PR gates is clearly unrealistic. [Gremlins
supports](https://gremlins.dev/latest/usage/commands/unleash/#diff)
`--diff <git ref>` so a PR only tries a few tens of mutants instead of
6,500, and takes minutes instead of hours. Still, our PR gate latency
isn’t exactly in a position to be throwing minutes away. The mutation
gate is likely to disappear: if new tests come with gaps we’re happy to
capture them nightly on main, and see them fixed automatically the next
morning.

We did, however, get an agent to scour all mutation fixes, and propose
improvements on our coding and review agent prompts.

## Examples of mutants catching poorly tested branches and bounds, for the curious

We merged this LLM generated code that came with test cases for HTTP
statuses `200`, `404`, `502` and `503`.

```go
if resp.StatusCode != http.StatusOK {
    err := fmt.Errorf("unexpected status %d fetching %s", resp.StatusCode, url)
    if resp.StatusCode >= 400 && resp.StatusCode < 500 &&
        resp.StatusCode != http.StatusRequestTimeout &&
        resp.StatusCode != http.StatusTooManyRequests {
        return &permanentError{err}  // give up at once
    }
    return err                       // retry
}
```

Those values were enough to make line coverage look fine, but there
wasn’t any test that made `>= 400`, `!= 408` or `!= 429` false. A future
change that altered those conditions would silently modify the retry
behaviour.

Condition coverage does help with this type of situations, but the
built-in `go test -cover` only [counts statements, not branches or
conditionals](https://go.dev/blog/cover). And even 100% condition
coverage has weaknesses. Without a test for exactly `400` and `500`, a
change from `>= 400` to `> 400` or from `< 500` to `<= 500` would lead
to silent behaviour changes.

## A more subtle case

This one hid inside a different repo: an internal python tool to manage
maintenance windows. The tool validates times to prevent operators from
scheduling maintenance at times that don’t exist or would repeat due to
a clock change. When this happens, it gives guidance (e.g. `Give the
time with an offset: 2026-11-01T01:30-05:00`.) Now, that sign comes
from:

```py
sign = "+" if minutes >= 0 else "-"
```

The framework we used for Python code,
[Mutmut](https://mutmut.readthedocs.io/en/latest/index.html), helped
discover that our tests only checked messages in time zones east of UTC,
where the offset is always positive. That meant that introducing this
bug would go undetected:

```py
sign = "+" if minutes >= 0 else "+"
```

An operator would have ended up running maintenance work 10 hours off
from the window announced to users.

## Wrap up

Mutation testing has proven useful for identifying testing gaps across
our codebase. It provides evidence to defend that our agents aren’t just
generating test slop, and helps us hold the bar on incoming tests.
Issues are concrete and reproducible, so even [a cheap self-hosted
model](/2026/11/03/we-review-every-pr-with-a-27b-model-on-self-hosted-infra.html)
can fix them with minimal human intervention.

The drawbacks are that it’s very resource intensive and detects mostly
corner cases. In a way, both cancel out: as most surviving mutants
aren’t critical, we can afford to run the job on a daily schedule and
have agents fix them within hours.

In any case, I would only consider mutation testing complementary to a
core of practices that should be well covered in advance. That includes
some amount of unit / integration tests, and most importantly e2e,
canaries and long-running tests that exercise the system in conditions
as close to production as possible, or production itself.

## Further reading

- **Thoughtworks Technology Radar, vol. 35 (Nov 2026): [Mutation
  testing](https://www.thoughtworks.com/radar/techniques/mutation-testing)**
  moved to "adopt" on the argument that AI assistants make coverage easy
  to inflate with shallow tests, which is the problem we set out to
  measure.
- **Birgitta Böckeler, [Maintainability sensors for coding
  agents](https://martinfowler.com/articles/sensors-for-coding-agents.html)**
  (martinfowler.com, May 2026). Published earlier this year, and
  supporting the case for tools to complement code coverage.
- **Petrović, Ivanković, Fraser and Just, [Practical Mutation Testing at
  Scale: A view from Google](https://arxiv.org/abs/2102.11378)** (IEEE
  TSE, 2021).  Google also hit the resource intensiveness problem. At
  their scale, our solution of a nightly run doesn't work. They went for
  checking only lines changed in each change set.
- **Mark Harman and others (Meta), [LLM-powered bug
  catchers](https://engineering.fb.com/2025/02/05/security/revolutionizing-software-testing-llm-powered-bug-catchers-meta-ach/)**
  (FSE 2025, [paper](https://arxiv.org/abs/2501.12862)). Meta generates
  mutants first and then asks an LLM for tests that kill them. A similar
  approach to us, at a much larger scale.
- **Laura Inozemtseva and Reid Holmes, [Coverage Is Not Strongly
  Correlated with Test Suite
  Effectiveness](https://cs.ubc.ca/~rtholmes/papers/icse_2014_inozemtseva.pdf)**
  (ICSE 2014). In our case coverage and efficacy were high (both
  above 90%), but we could only prove it after we ran the mutation tests.
- **Kent Beck, [Genie Wants to
  Leap](https://tidyfirst.substack.com/p/genie-wants-to-leap)** (Tidy
  First?, May 2025). Agents can "fix" tests by deleting assertions.
  Mutation runs are one way to notice.
