---
paths:
  - "**/*.csproj"
  - "global.json"
  - ".gitlab-ci.yml"
---

# Upgrade EF Core together with .NET

When the .NET major version goes up, move `Npgsql.EntityFrameworkCore.PostgreSQL`, `EFCore.NamingConventions`
and `Microsoft.EntityFrameworkCore.Tools` to the matching major version in the same change.
All three are on 10.x now (patch versions differ, which is fine).

Why: a C# version ahead of EF Core breaks queries at run time with no build warning. C# 14 binds
`array.Contains(x)` to `MemoryExtensions.Contains(ReadOnlySpan<T>, T)`, which EF Core 9 can't translate.
That gave 500s on Test on 22–23 Oct 2026 until IPR-4093 moved to EF Core 10.

On EF Core 10, arrays in `Contains` are fine: don't bring back the array-to-list workaround.

Source: team note of 2026-10-29 (dev-b).
