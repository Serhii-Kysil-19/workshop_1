# Employee data is personal data

LeoHR holds employee records, promotions, activities and onboarding data. Under GDPR that is personal data.

- Never log personal fields (names, emails) and never put them in error messages. Log ids instead
  (`EmployeeId`, `TemplateId`).
- Treat logging, exports and new endpoints as sensitive.
- Only the HR roles that need the data should see it. Flag any change that widens who can.

Known exception: `Shared/Email/SmtpHttpClient.cs` logs the recipients' emails when a send fails
(`Failed to send email to {Recipients} ...`). Don't copy that pattern, and don't paste real addresses from
that log into docs or notes.

Source: team note of 2026-10-08 (dev-a).
