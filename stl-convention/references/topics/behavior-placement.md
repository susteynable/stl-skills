# Behavior placement (no helper objects)

Applies to aggregate code: command handlers, state, models, events. Put each function on the type that owns the data it reads or the value it builds. Do not add free-standing `*Support`, `*Helper`, `*Utils`, `*Builder`, `*Engine`, or `*Accounting` objects that take `state: State` (or a model) as their first parameter.

A companion object is fine: it belongs to its type, sits in implicit scope, and shows up under `Type.` / `value.` completion. A helper object is a second namespace that knows many types and that the next reader has to discover.

## Where it goes

| The function reads or builds | Home | Example |
|---|---|---|
| One value's own fields | Method on that case class / enum | `line.isLocked`, `line.isCancelable`, `line.canceled` |
| A new `T` from other values, or an id/number format for `T` | Function on `T`'s companion | `BookingPlanLineUpdateEvent.fromLine(...)`, `LegalEntity.defaultCurrency(countryCode)`, `AccountingPayment.depositLedgerPaymentId(paymentId)` |
| One domain's state slice only | Method on that state case class | `accountingState.hasActiveJournalEntry(maybeId)` |
| Several state slices (cross-domain) | Method on the domain's `Has<Domain>State` trait (`self: State =>`), mixed into `State` | `isPlanLineLocked(lineId, line)`, `resolveEditableBooking(bookingId)`, `postRevenueLines(...)` |
| Only one handler uses it | `private def` in that handler object | `private def resolveTargetWindow(...)(implicit state: State)` |
| Several handlers use one handler's function | Move it to a `Has*` trait; the owning handler's `handle` calls it like everyone else | `state.bookingPaymentEvents(...).intercept(state = state, by = by).reply(replyTo)` |
| The same operation over unrelated types | Type class with instances in the types' companions | rarely needed; do not introduce speculatively |

Large cross-domain engines (revenue posting, invoice emission, payment allocation) split into focused `Has<Concern>` traits in the service's `state/<domain>/` package that the domain's `Has<Domain>State` extends (`trait HasAccountingState extends HasRevenuePosting with HasInvoiceAccounting ...`), rather than one object with dozens of `state`-first functions.

Trait mechanics:

- Visibility: what handlers call is `private[aggregates]` (the module's existing scope). Internals are `private[<domain package>]`, not `private`: engines call them on other `State` values (`afterUpdate.recordPaymentPart(...)`), and a trait's `private` member is not visible through a `State`-typed reference.
- Loggers and constants live in the trait's companion (`object HasRevenuePosting { private val logger = ...; private val roomQuoteTaxTolerance = ... }`) with `import HasRevenuePosting._` inside the trait. Never add fields to `State`.
- Inside the trait, `events.foldLeft(state)(EventHandler.onEvent)` becomes `events.foldLeft[State](this)(EventHandler.onEvent)`.
- Names live in one `State` namespace: rename generic ones on the way in (`record` → `recordReservationPayment`, `preflight` → `reservationPaymentPreflight`, `refundEvents` → `invoiceRefundEvents`). Do not add parameterless `get*` / `is*` methods to `State`: it is Jackson-serialized.

## Shape

```scala
// Preferred — rules on the line, query on the state trait, handler composes
final case class BookingPlanLine(...) {
  def isCancelable: Boolean = status != BookingPlanLineStatuses.Canceled && lineType != BookingPlanLineTypes.CancellationFee
  def canceled: BookingPlanLine = copy(status = BookingPlanLineStatuses.Canceled)
}

// handler
cancelableLines = bookingState.bookingPlanLines.filter { case (_, line) => line.bookingId == bookingId && line.isCancelable }
lockedDates     = cancelableLines.collect { case (lineId, line) if isPlanLineLocked(lineId, line) => line.date }.toSeq
_              <- Either.cond(lockedDates.isEmpty, (), BookingCancel.PlanLinesLocked(bookingId, lockedDates))
planLineCancelEvents = cancelableLines.map { case (lineId, line) => BookingPlanLineUpdateEvent.fromLine(lineId, line.canceled, now, by) }.toSeq

// Avoid — a global object owning line rules and event building
object BookingPlanLineCancelSupport {
  def cancelableLines(state: State, predicate: BookingPlanLine => Boolean): Seq[(UUID, BookingPlanLine)] = ...
  def cancelEvents(lines: Iterable[(UUID, BookingPlanLine)], at: Instant, by: UUID): Seq[Event] = ...
}
```

Call sites read as `state.method(...)` (or unqualified after `import state._`), `value.method`, or `Type.constructor(...)` — never `XxxSupport.method(state, ...)`.

## Rules

- A function whose first parameter is `state: State` is a `Has*State` method; drop the parameter and use the self type.
- A function whose first parameter is a model value is a method on that model.
- A function that returns a `T` from primitives is a `T` companion constructor.
- A function that reads only one value's fields plus an argument is a method on that value (`legalEntity.fiscalYearOf(date)`, not `fiscalYearFor(date, legalEntity.fiscalYearStartMonth)`).
- When two handlers need different errors from shared logic, return data (locked dates, lines) and let each handler raise its own error; do not pass error constructors into shared code.
- Moving code to its owner is behavior-preserving: no logic edits in the same change.
- Existing helper objects: migrate when a change touches them, or in a dedicated refactor commit.

## Related

- Handler shape and implicit `state` helpers: `command-handler-coding-style.md`
- Naming (`resolve*`, `build*Events`, `maybe*`): `var-and-method-naming.md`
- Mapper / remap objects are separately forbidden by **`stl-arch-akka`** → `onion-model.md`
