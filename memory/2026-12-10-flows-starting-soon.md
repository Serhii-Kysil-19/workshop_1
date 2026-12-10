# Flows starting soon use HR's date from `?today=`

2026-12-10 · Serhii Kysil, via the "Flows starting soon" task

`GET /api/onboarding/flows/starting-soon?today=yyyy-MM-dd` lists flows whose `StartDate` is from `today` to `today + 7` days, both included, earliest first: `{ id, fullName, startDate, responsiblePersonName }` (`OnboardingFlowsService.GetStartingSoon`). The client must send `today` as HR's local date; without it the server falls back to its UTC date.

- Onboarding-admin only (`Policies.OnboardingAdmin`), not the controller's `OnboardingWrite`: it lists new hires' names (`2026-10-08-employee-data.md`).
- Every flow in the window is listed, whatever its status; the ticket didn't ask to filter by status.
- The responsible person's name comes from the Employee API; if the directory is down, the name is empty rather than the request failing.
- Plain array, no paging: a week of new hires is a short list (`2026-12-10-calendar-dates-and-short-lists.md`).
