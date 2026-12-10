# Calendar days are DateOnly; short lists aren't paged

2026-12-10 · tech lead, via the "List the flows created from a type" task

Two exceptions to architecture rules 10 and 11 in `CLAUDE.md`:

- **Calendar days stay `DateOnly`** in responses (`"2026-11-19"`), the way the entity stores them, e.g. a flow's `StartDate`. As a UTC timestamp a calendar day can show up as the day before. Moments (`CreatedAt`, `UpdatedAt`) stay UTC `DateTime`.
- **Bounded lists return a plain array**, no paging. Page only lists that keep growing, like promotions and employees. A type's flows (a few dozen at most) are a plain array.

First used on `GET /api/onboarding/types/{id}/flows` (`OnboardingTypesService.GetFlows`), which is also onboarding-admin only (`Policies.OnboardingAdmin`): it lists new hires' names, so it isn't open to every onboarding HR.
