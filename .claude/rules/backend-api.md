---
paths:
  - "LeoHR.Server/**"
  - "leohr.client/src/**"
---

# Backend API conventions

## 409 is only for duplicates

`ResultExtensions.DetermineStatusCode` maps `DuplicateResourceError` to `409 Conflict`
(body `errorCode: DUPLICATE_RESOURCE`). Every other broken business rule is `BusinessRuleError`, `400`.

- Return `DuplicateResourceError` for every "this already exists" failure, so all endpoints answer the same.
- Rules that only look like duplicates (`OverallActiveSubmittedOnce`, `AlreadyCompletedInLevel`) stay
  `BusinessRuleError` / 400.
- Don't add another conflict or "in use" error class for 409. One existed (`ConflictError`, IPR-4026) and
  gave the same error different codes on different endpoints; IPR-4040 removed it.

## "Today" in server filters comes from the browser

When the server filters or counts by a date relative to today (Overdue, Due today), the client sends its
local date as a query parameter `today=yyyy-MM-dd` (`DateOnly? Today` on the filter model). The server falls
back to `DateOnly.FromDateTime(DateTime.UtcNow)` only when it's missing.

Why: the status pills on each row are computed in the browser from the local date. With the server's UTC date,
between about 00:00 and 03:00 Kyiv time the Overdue tab and its counts disagree with the pills.

This is an input, so it doesn't break the "API dates are UTC `DateTime`" rule, which is about responses.
Reference: `OnboardingTaskFilterModel.Today`, `OnboardingTaskQueries.TodayFor`.

Source: team notes of 2026-10-19 (dev-b) and 2026-10-28 (dev-c).
