# Maintainability decisions in practice

These are fragments of larger programs. Each comparison states the assumptions
that make a choice reasonable. Use the same reasoning with the conventions of
the language and project at hand.

- [How much belongs in one expression?](#how-much-belongs-in-one-expression)
- [Which rule deserves a name?](#which-rule-deserves-a-name)
- [When is a section comment enough?](#when-is-a-section-comment-enough)
- [Where should validation stop?](#where-should-validation-stop)
- [When should two copies stay separate?](#when-should-two-copies-stay-separate)
- [How much flexibility is worth adding now?](#how-much-flexibility-is-worth-adding-now)
- [When is a faster implementation worth the complexity?](#when-is-a-faster-implementation-worth-the-complexity)

## How much belongs in one expression?

In TypeScript, a filter followed by a projection reads in execution order.
The callbacks are simple enough to see the whole operation at once.

```ts
const adminIds = users
    .filter(user => user.isActive && user.isAdmin)
    .map(user => user.id);
```

Now consider a different task. The first occurrence of each user ID determines
its position in the result.

```ts
const uniqueIds = [...new Set(users.map(({ id }) => id))];
```

The reader has to start in the middle and work outward. Separating projection
from deduplication gives a useful place to inspect the IDs before duplicates
disappear.

```ts
const userIds = users.map(user => user.id);
const uniqueIds = [...new Set(userIds)];
```

The same distinction matters more when operations can fail. A breakpoint on
the save now shows the exact record about to be written.

```ts
const customer = await loadCustomer(customerId);
const normalizedCustomer = normalizeAddress(customer);

return saveCustomer(normalizedCustomer);
```

Keep the existing error and resource lifetime semantics when splitting an
expression. For example, inside a JavaScript `try` that handles a rejected
save, retain `return await saveCustomer(normalizedCustomer)`.

## Which rule deserves a name?

In this C# example, cancellation takes precedence even if a shipment has
already left. A compact expression hides the order of those decisions.

```csharp
return order.IsCancelled ? Status.Cancelled
    : order.ShippedAt != null ? Status.Shipped
    : order.IsPacked ? Status.Packed : Status.Pending;
```

Inside the existing status calculation, make the precedence explicit.

```csharp
// A shipment can still be cancelled while the carrier has it.
if (order.IsCancelled)
{
    return Status.Cancelled;
}

if (order.ShippedAt != null)
{
    return Status.Shipped;
}

return order.IsPacked ? Status.Packed : Status.Pending;
```

A single yes-or-no decision often reads better as a local predicate.

```csharp
var canReleaseOrder = customer.IsActive
    && !customer.IsSuspended
    && customer.AvailableCredit >= order.Total
    && !order.IsCancelled;

if (canReleaseOrder)
{
    await ReleaseOrderAsync(order);
}
```

Keep the predicate here if this is the only decision point. If manual and
scheduled release must obey the same policy, give both paths one authoritative
implementation of that policy.

## When is a section comment enough?

A customer import accepts an email address once per file. A later duplicate
invalidates the file. The existing parser normalizes addresses, and the store
supports a single atomic batch write.

```python
def import_customers(rows: Iterable[CsvRow], store: CustomerStore) -> int:
    """Insert a customer batch and return the number inserted.

    Invalid rows and duplicate emails reject the entire file before any write.
    """
    # Validate the full file before opening a database transaction.
    customers = []
    first_row_by_email = {}

    for row in rows:
        customer = parse_customer(row)
        email = customer.email

        if email in first_row_by_email:
            first_row = first_row_by_email[email]
            raise ValueError(f"Rows {first_row} and {row.number} share an email")

        first_row_by_email[email] = row.number
        customers.append(customer)

    # Commit the accepted rows as a single batch.
    with store.transaction():
        store.insert_many(customers)

    return len(customers)
```

The comments give a skimming reader the transaction boundary. Blank lines
separate preparation, the rejection path, and the write. Keeping the map and
its use together makes the duplicate rule easy to change.

**Keep it here** while the rule fits those few lines. A new validator, mapper,
factory, and repository would make the reader visit several files to learn
when the first write occurs.

**Extract locally** if matching expands to aliases and multiple identifiers.
A private helper can explain how two rows match while the caller still shows
the consequence of a match.

**Split the implementation** when, for example, matching becomes a substantial
policy used by imports and interactive edits. Both callers can then rely on
one independently understandable rule.

## Where should validation stop?

This C# importer accepts only positive whole quantities within the range of
an `int`. The quantity comes from a file. The caller supplies a validated price.

```csharp
/// <summary>Returns the line total in the same currency as the unit price.</summary>
/// <exception cref="FormatException">
/// The quantity is missing, outside the supported range, or not a positive integer.
/// </exception>
public decimal ReadLineTotal(string? quantityText, decimal unitPrice)
{
    if (!int.TryParse(quantityText, out var quantity) || quantity <= 0)
    {
        throw new FormatException("Expected a positive whole quantity.");
    }

    return unitPrice * quantity;
}
```

Parsing establishes that the value is an integer. The second check establishes
that the domain accepts it. There is no need to recheck the quantity before
multiplication or substitute zero on failure.

If a separate public calculation accepts an ordinary `int`, its callers can
pass a negative quantity without a type error. Enforce the constraint at that
entry point or accept an existing domain type that guarantees it. Introducing
a wrapper solely for this multiplication would add little.

## When should two copies stay separate?

A trial and an invoice both last 30 days today. Sales sets the trial duration.
Finance sets payment terms. A single `DEFAULT_DAYS` would let a promotion
silently change invoice due dates.

```python
TRIAL_DURATION = timedelta(days=30)
PAYMENT_TERMS = timedelta(days=30)
```

Keep each value with its policy. Conversely, if the invoice PDF and reminder
job both compute the same due date, use the same authoritative due date in
both. A one-line rule can deserve a shared home.

## How much flexibility is worth adding now?

An interactive export needs a header. An upcoming partner feed consumes the
same CSV rows without a header. The existing writer already handles escaping.

```python
def write_customers(
    writer: CsvWriter,
    customers: Iterable[Customer],
    *,
    include_header: bool = True,
) -> None:
    """Write customers in feed order. Omit the header for partner uploads."""
    if include_header:
        writer.writerow(["id", "email"])

    for customer in customers:
        writer.writerow([customer.id, customer.email])
```

The default preserves existing calls. At the second call site,
`include_header=False` conveys the choice directly. This small option covers
the known variation. A registry of export formats requires stronger evidence.
If every consumer needs the header and there is no credible exception, leave
the option out.

## When is a faster implementation worth the complexity?

In this Go service, the report lists orders in input order. Many orders can
belong to one customer. Loading a name per row is simple but makes a remote
call for every order.

```go
for _, order := range orders {
	name, err := customers.Name(ctx, order.CustomerID)
	if err != nil {
		return nil, fmt.Errorf("load customer %d: %w", order.CustomerID, err)
	}

	rows = append(rows, Row{OrderID: order.ID, CustomerName: name})
}
```

Suppose the service already supports a batch lookup for the maximum report
size, accepts repeated IDs, and returns a map that omits missing customers.
The report requires one consistent name per customer. A missing customer
must still fail the report.

```go
if len(orders) == 0 {
	return rows, nil
}

// Fetch names in one round trip for the whole report.
ids := make([]int, 0, len(orders))
for _, order := range orders {
	ids = append(ids, order.CustomerID)
}

names, err := customers.Names(ctx, ids)
if err != nil {
	return nil, fmt.Errorf("load report customers: %w", err)
}

// Keep the input order, including repeated customers.
for _, order := range orders {
	name, found := names[order.CustomerID]
	if !found {
		return nil, fmt.Errorf("customer %d is missing", order.CustomerID)
	}

	rows = append(rows, Row{OrderID: order.ID, CustomerName: name})
}
```

For a remote service, avoiding hundreds of round trips can justify the extra
pass and allocation. If the original lookup already reads an in-memory map,
keep the simpler loop. If callers distinguish error types, preserve those
types as well as the visible failure behavior.
