# <Feature>: review decisions

Findings that have been ruled on. Reviewers read this first and don't raise these again unless the code changes enough to break the recorded `why`.

**Repos / branches:** api `feat/…` · web `feat/…`
**Docs:** [Requirements](<name>.brd.md) · [Design](<name>.design.md)

## Decisions

<!-- One entry per finding. Keep ids stable; never renumber. -->

```yaml
- id: D-001
  repo: api
  where: src/foo/foo.service.ts, FooService.bar()
  concern: No transaction around foo + bar insert
  verdict: accepted-as-is        # accepted-as-is | fixed:<how> | deferred:<ticket> | out-of-scope | rejected | pending-data
  why: bar rows are written by an async job after the insert; the nightly sweep removes orphans
  decided: 2026-01-15 (round 1)

- id: D-002
  repo: api
  where: src/foo/foo.export.ts, FooExport.rows()
  concern: Rows of a soft-deleted parent are left out of the export
  verdict: rejected
  why: no such rows exist
  data: 2026-01-16, measured, 0 parents soft-deleted with live rows   # only when real data decided it; counts only
  # data_question: the ask, the query, its source and what each outcome means, with the severity and fix options, kept on a `pending-data` or `deferred` entry until it is answered; `request` is the query runner's id when it went through one
  decided: 2026-01-16 (round 2)
```

## Rounds

<!-- Appended by review-loop: "Round N (date): X found, Y dropped by ledger, Z auto-fixed, W asked, fixes +A −B lines: ids", then "Simplify: X proposed, Y applied, Z asked, R reverted, net −N lines" -->
