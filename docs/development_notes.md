# AI tools, development process, and reflection



## AI tools used
- ChatGPT: used as an AI coding assistant to plan the architecture, explain implementation choices, and help draft/debug code.
- Groq (optional runtime integration): used only to classify a natural-language question into a supported analytics intent. It does not calculate metrics or generate executable SQL.

## How AI was used during development
- Helped break the assignment into data, backend, analytics, AI, UI, and testing tasks.
- Helped review input validation, error handling, and safe query design.
- All business metrics are computed by predefined SQL queries against the SQLite database.



## Debugging approach
Record the exact error, the command or test used to reproduce it, the code change, and the result after fixing it.

## What I would improve with one more day
- Add richer date-range and category filters.
- Add authentication and deployment configuration.
- Add more natural-language examples and stronger intent evaluation.
- Add data-quality reporting and query audit logs.
