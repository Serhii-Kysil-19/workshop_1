---
paths:
  - "LeoHR.Server/Features/EmployeeActivities/**"
  - "LeoHR.Server/Features/Promotions/**"
  - "LeoHR.Server/Shared/EmployeeActivities/**"
---

# `CarriedFromPromotionId` means two different things

`EmployeeActivityEntity.CarriedFromPromotionId` is set by two writers in `PromotionActivitiesService`, and the
code comments only describe the first:

- **Carry-over clone.** `AddCarryOverAsync` copies surplus points onto the next promotion as a new row,
  always `Approved`.
- **Adopted pending activity.** `AdoptOrphanedAsync` moves an employee's `SelfReported` activity from a
  finished promotion to the new one and sets the flag to the old promotion's id. It then shows as "carried"
  on the promotion page (`PromotionMapper` maps `IsCarriedOver` from the flag).

What follows:

- Reads that filter `CarriedFromPromotionId == null` (the employee's own list in `EmployeeActivitiesService`,
  `EmployeeActivityData`) also hide adopted activities from the employee.
- The flag alone can't tell a clone from an adopted activity. While pending, an adopted activity is
  `SelfReported` (clones never are). Once approved, both are `Approved` with the flag set. So don't block
  write paths on the flag alone: that blocks adopted activities by mistake. `RevertApprovalAsync` already
  does this (`CarriedOverNotRevertible`), so an approved adopted activity can't be reverted.
- If you add a write that makes an adopted activity editable again, clear the flag.
- `DeleteAllForPromotionsAsync` (called when promotions are soft-deleted because the employee left) deletes
  every activity by `PromotionId`, adopted ones included.

Source: team note of 2026-10-16 (dev-a); method names corrected against the code on 2026-12-10.
