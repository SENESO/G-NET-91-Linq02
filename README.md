# G-NET-91-Linq02 — LINQ Assignment (Session 02)

Route Academy G-NET-91, session 2 LINQ assignment: a console runner that answers each question in order and prints the result.

## What is in it

- `DataSources/Source.cs` — the in-memory products, customers, orders and students the questions query
- `Models/` — `Product`, `Customer`, `Order`, `Student`
- `Program.cs` — one block per question, printing the answer under its question number

The queries cover ordering and paging (`Skip`/`Take`), `TakeWhile`, `All`/`Contains`, grouping, joins and projections.

## Run it

```bash
dotnet run
```

No database and no configuration: the data is in memory.
