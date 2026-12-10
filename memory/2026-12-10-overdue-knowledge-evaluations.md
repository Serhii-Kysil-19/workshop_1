# Overdue knowledge evaluations use HR's date from `?today=`

2026-12-10 · Serhii Kysil, via the "List overdue evaluations" task

`GET /api/knowledge-evaluations/overdue?today=yyyy-MM-dd` lists evaluations that are still Planned with an `EvaluationDate` before `today`, oldest first: `{ id, employeeName, evaluationDate }` (`KnowledgeEvaluationsService.GetOverdue`). The client must send `today` as HR's local date; without it the server falls back to its UTC date.

Why: the ticket defines "today" as HR's date, not the server's (UTC), and the page compares `evaluationDate` with HR's date as text. Same convention as the onboarding Overdue tab (`2026-10-28-today-in-filters.md`). Plain array, no paging: only a handful are overdue at a time (`2026-12-10-calendar-dates-and-short-lists.md`). Access matches `GET /api/knowledge-evaluations` (`Policies.Manage`).
