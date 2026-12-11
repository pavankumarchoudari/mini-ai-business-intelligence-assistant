# AI tools, development process, and reflection

## AI tools used
- ChatGPT: used as an AI coding assistant to plan the architecture, explain implementation choices, and help draft/debug code.
- Groq (optional runtime integration): used only to classify a natural-language question into a supported analytics intent. It does not calculate metrics or generate executable SQL.

## How AI was used during development
- Helped break the assignment into data, backend, analytics, AI, UI, and testing tasks.
- Helped review input validation, error handling, and safe query design.
- All business metrics are computed by predefined SQL queries against the SQLite database.

## Problems encountered
- **Bad rows in the data.** The CSV has 51 rows, but 3 of them would give wrong revenue: TXN0033 is a returned order, one row has zero quantity, and TXN0051 has no unit price. These are removed before loading, so 48 rows go into SQLite.
- **Discount.** The discount is one amount per transaction, not per unit. Revenue is calculated as quantity × unit price − discount, and every revenue answer uses this net figure.
- **Dates.** Dates in the file are DD-MM-YYYY. If they are read the default way, day and month can get swapped and the monthly grouping goes wrong. They are parsed explicitly as DD-MM-YYYY.
- **Letting the LLM write SQL.** The first idea was text-to-SQL, but generated SQL can be wrong or even destructive (DROP, DELETE). So the LLM only picks one intent from a fixed list, and each intent runs a predefined read-only query.

## Debugging approach
- Tests are run with `pytest` (15 tests in `tests/`): analytics results, API responses, and question-to-intent matching.
- The tests include invalid input: an unsupported question returns 422, a too-short question is rejected, and an unknown question is not guessed into a wrong intent.
- The monthly trend test checks there are exactly 6 months, which catches date parsing mistakes.
- Totals were checked by hand against the cleaned data to confirm the SQL results.

## What I would improve with one more day
- Add richer date-range and category filters.
- Add authentication and deployment configuration.
- Add more natural-language examples and stronger intent evaluation.
- Add data-quality reporting and query audit logs.
