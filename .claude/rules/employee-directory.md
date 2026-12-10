---
paths:
  - "LeoHR.Server/Shared/Employees/**"
  - "LeoHR.Server/Shared/Email/**"
  - "LeoHR.Server/Features/Notifications/**"
---

# Employee API: cache and manager lookup

## The employee list is cached

`EmployeeApiClient.GetAllAsync` returns the whole employee list. When the `EmployeeDataCache` feature flag is
on (on in `appsettings.json`, so in Production; **off in Development and Test**), it caches it in `IMemoryCache`:

- key `employee-api:all`, lifetime `EmployeeApi:CacheExpirationMinutes` (default 60);
- a second copy under `employee-api:all:stale`, kept **12 hours**. If a fetch fails and the stale copy exists,
  it is served with a warning in the log. With no copy at all, the exception goes to the caller;
- `EmployeeCacheRefresher` refreshes the list in the background every half lifetime, so requests rarely
  wait on a cold fetch;
- a static semaphore stops concurrent refreshes.

With the flag off, the list is fetched once per request and there is no stale fallback.

So with the cache on, an Employee API outage shorter than about 12 hours doesn't reach users. Calling
`GetAllAsync` several times in one request is cheap: don't pass an already fetched list through services just
to save a call. `OnboardingFlowData.LoadWarningContext` catches a directory failure and shows flows without
warnings.

## Managers are found by Employee API id, not by name (IPR-4126)

The Employee API returns `managerId` and `hrManagerId`. It matches the manager's name to an employee itself
and leaves the id empty when the name is ambiguous. LeoHR works with ids only:

- `ManagerId` / `HrManagerId` go `EmployeeJson` → `ApiEmployee` → `EmployeeRef`.
- `EmailService` resolves the HR manager and the project manager with `IEmployeeLookup.GetByIdAsync`,
  which returns **active people only**: a manager who has left resolves to `null`.
  (`IEmployeeApiClient.GetByIdAsync` is a different, lower-level method that also returns leavers.)
- No id, or a manager who has left → that recipient is skipped with the warning
  `Email {TemplateId} for employee {EmployeeId} is sent without {Role}: no active person found`.
  If no To recipient is left, the send fails with `BusinessRuleError` (400).
- Name lookups (`GetEmailsByFullNamesAsync`, `GetActiveByFullNameAsync`, `FindSingleEmailByName`) are gone.
  Names are kept only for display, filters and the promotion's `HrManager` snapshot.

Known gap, accepted for now: a renamed manager is still missed, because the HR spreadsheet keeps the old name
and the Employee API can't match it.

Source: team notes of 2026-10-27 (dev-b), 2026-11-05 (dev-c), 2026-11-08 (dev-a); corrected against the
code on 2026-12-10.
