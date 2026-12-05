---
name: stl-convention
description: >
  Use when editing Stey Scala/Akka style: handlers/delegates, in-scope
  implicits, command companions, where shared logic lives (no *Support/*Helper
  objects), or Slick qXXXX/db.run. Not onion architecture (stl-arch-akka).
---

# Stey Scala Coding Conventions

Implementation style for Stey Scala / Akka services:

- **Scala style** — naming, for-comprehensions, command companions, surface delegates
- **Slick** — `qXXXX` construction, `db.run` boundaries, joins, filters, paging

Architecture (onion, Jackson, audits): **`stl-arch-akka`**.

## Workflow

1. Classify as **Scala style**, **Slick**, or both.
2. Read only the matching references (for Slick reviews use tracks A→G in `references/slick/tracks/track-index.md`).
3. Prefer/avoid patterns only — do not change domain or query semantics on naming/style-only edits.
4. Unclear boundaries → switch to `stl-arch-akka` (no mappers / shared ADTs).

## Guardrails

**Scala style** — `Either.cond` for boolean validation; assign-then-yield for multi-part results; intentful names (`resolve*`, `build*Events`, `maybe*` for `Option` locals — never `*Opt` / `xxxOpt`); delegate helpers `private` to the object; write-path in `*Internal`; fixed command companion order; prefer in-scope implicits over explicit `.toString` / `.asUUID` / `.asLocalDate` / `.asBigDecimal` / `toGrpc`/`fromGrpc` wrappers; keep `implicitly[RelativeFile]` / `implicitly[AbsoluteFile]` (avatarPath-style) as-is. Details: `references/topics/` (Option naming: `var-and-method-naming.md`).

**Behavior placement** — no free-standing `*Support` / `*Helper` / `*Utils` / `*Engine` objects taking `state` or a model first; put the function on its owner: model method, companion constructor, state case class, `Has<Domain>State` trait (`self: State =>`), or a `private def` in the one handler that uses it. Details: `references/topics/behavior-placement.md`.

**Slick** — Any `db.run` / `ctx.db.run`: flat `qXXXX = ...` then `<- db.run` (no block/`locally` query+execute); single-table filters stay direct; left joins as `joinLeft` chains; in `qBase`, join `if` on the generator line, filter `if` after all tables. Details: `references/slick/core-conventions.md`.

Do not duplicate onion / Jackson / package rules — **`stl-arch-akka`**.

## Reference Index

| Need | Start here |
|------|------------|
| Command handler validation, event yield, helper implicits | `references/topics/command-handler-coding-style.md` |
| Var / method naming | `references/topics/var-and-method-naming.md` |
| Where shared logic lives (no helper objects) | `references/topics/behavior-placement.md` |
| Command companion formatting | `references/topics/command-companion-formatting.md` |
| Surface delegate helpers | `references/topics/delegate-coding-style.md` |
| Prefer implicits over explicit type conversion | `references/topics/implicit-conversions.md` |
| Slick core + tracks A–G | `references/slick/core-conventions.md`, `references/slick/tracks/track-index.md` |
| Slick refactor report template | `assets/slick-refactor-report-template.md` |
| Onion / CQRS architecture | skill `stl-arch-akka` |

## Activation Keywords

`Either.cond`, `assign-then-yield`, `resolve*`, `build*Events`, `maybe*`, `xxxOpt`, `*Opt`, command companion, delegate helpers, `ElementaryTypeConversions`, `uuidToString`, `toGrpc`, `fromGrpc`, `asUUID`, `asLocalDate`, `asBigDecimal`, `AbsoluteFile`, `RelativeFile`, `implicitly[RelativeFile]`, `avatarPath`, `qXXXX`, `XXXXRows`, `db.run`, `ctx.db.run`, `filterOpt`, `filterIf`, `qBase`, `qJoined`, `joinLeft`, Slick, `*Support`, `*Helper`, `*Utils`, helper object, `Has*State`, companion constructor, behavior placement.
