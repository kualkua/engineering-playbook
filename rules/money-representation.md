# Money Representation

Monetary values are stored and computed as **integers in the smallest unit of the
asset**. This is language-agnostic — use the widest safe integer type the stack offers
(`bigint`, `int64`, or an arbitrary-precision integer).

## Rule

Store every monetary amount as an integer number of minor units:

```text
EUR  100.50  →  10050
USD   10.99  →  1099
BTC    0.5   →  50000000
USDT   1.25  →  1250000
```

## Forbidden

- `float` / `double` for money;
- `decimal` types inside business logic;
- any business rule that branches on a fractional value.

## Every Amount Carries Its Scale

An amount is meaningless without its asset. Store alongside each amount:

- `currency` (or asset code);
- `decimals` (the minor-unit scale).

```text
amount:   integer (minor units)
currency: string
decimals: integer
```

## Rates And Percentages

Rates are integers too. Store percentages in basis points (or finer) and define
rounding explicitly (for example, floor). Never compute commissions through floating
point.

## Serialization

When a value can exceed the transport's safe integer range (for example a JSON `number`
above 2^53), serialize it as a string of digits and document the contract.

## Related

- [Architecture Principles](architecture-principles.md)
- [Persistence and Data](persistence-and-data.md)
