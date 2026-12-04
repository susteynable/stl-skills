# Client-assigned identity & creation idempotency

**Rule:** A command that creates a top-level, externally-addressable aggregate entity takes the entity's UUID **from the caller** (in the request proto / command), not from `UUID.randomUUID()` inside the handler. The handler rejects a duplicate id before emitting any event. This makes creation idempotent under at-least-once command delivery and retries.

Load this when editing create/issue/post commands, their request protos, or their handlers. Pairs with Track A (api contracts), Track D (command model), Track E (command handlers).

## Why

- CQRS write path is async / sharded — there is no synchronous `RETURNING id`. The caller must own the id before the write to reference, link, or correlate the entity.
- Commands are delivered at-least-once and clients retry on timeout. A server-minted id would create a **second** entity on retry (duplicate financial document). A caller-reused id lets the handler recognize the retry and reject it.
- Handlers stay pure `(state, command) => Either[AggregateException, events]` — testable, no non-deterministic id inside.

## The two-part guard (required)

A surrogate-id guard alone only dedupes an honest retry that **reuses the same id**. A caller that mints a fresh UUID per attempt defeats it silently. So:

1. **Surrogate id guard** — reject if the id already exists:
   ```scala
   _ <- if (!state.accountingState.invoices.contains(invoiceId)) Right(())
        else Left(AccountingInvoiceIssue.DuplicateInvoiceId(invoiceId): AggregateException)
   ```
2. **Business-key guard** — wherever a natural key exists, also dedupe on it, so a regenerated id / same-intent resend is still caught. Example (payment post): reject on `(bookingId, amount, settlementTarget)` **and** on `paymentId`.

Both guards run before any event is emitted.

## Where it applies (and where it does not)

| Case | Identity source |
|------|-----------------|
| Top-level entity created via external RPC (invoice, credit note, payment, journal reversal, manual charge line, transfer) | **Caller-supplied** id + `Duplicate*Id` guard (+ business-key guard) |
| Child / value object inside an aggregate (invoice line, journal line) | Internal `UUID.randomUUID()` — not independently addressable; parent id already makes the op idempotent |
| Server-initiated command (night-audit TRNs, bank-payment auto-post) | Internal id; dedupe on business key / source id (no external caller to supply one) |
| Legacy old-path entities (`HotelBill`, `ApartmentBill`, `ReservationBill`) | Mixed; do **not** retrofit (being retired) |

## Implementation shape (across tiers)

1. **Proto request** carries the id with a contract comment:
   ```protobuf
   // client-generated UUID; resend the same value to retry idempotently
   string invoiceId = 2;
   ```
2. **ServiceImpl** parses and passes through: `invoiceId = in.invoiceId.asUUID` (no generation).
3. **Command** field holds the id; **handler** runs the duplicate guard(s) first.
4. **Event** records the id (`AccountingInvoiceCreateEvent(invoice = ...)`); read-side projections key on it.
5. **Response** echoes the id back.

## Pitfalls

- Omitting the proto-field comment → callers generate a fresh UUID per retry and defeat idempotency. The comment is the contract.
- Relying on the id guard with no business-key guard where a natural key exists.
- Caller-supplied is **not** caller-trusted: still validate (duplicate / id-squatting). Prefer unguessable random (v4; v7 if index locality matters).
- Derived/deterministic ids (UUID v5 from business key) give idempotency "for free" but a salt change orphans stored ids and needs a data migration.

## Canonical stey-finance examples

Commands already following this: `AccountingInvoiceIssue` (`DuplicateInvoiceId`), `AccountingCreditNoteIssue` (`DuplicateCreditNoteId`), `AccountingJournalEntryReverse` (`DuplicateReversalId`), `BookingPlanLineManualChargeAdd` (`DuplicateLineId`), `BookingPlanLineSplitTransfer` / `BookingDepositTransfer` (`DuplicateTransferId` / `DuplicateDepositTransferId`), all payment posts (`DuplicatePaymentId`, paired with a business-key guard).
