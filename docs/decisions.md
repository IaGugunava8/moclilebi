# Design decisions (resolving gaps in the original spec)

| # | Topic | Decision |
|---|-------|----------|
| D1 | Day boundary | Local date changes at **midnight** (user time zone). The 03:00 rollover is only the time the background job runs. Between 00:00 and 03:00 "today" is already the new date but carried-over tasks have not arrived yet. |
| D2 | Rollover overfill | Carried-over tasks always land on today, even past capacity. A table over capacity refuses **new** additions until usage drops below capacity. |
| D3 | Done tasks and seats | Done tasks **keep** their seats; capacity limits what you schedule per day. |

## Still open (decide before the relevant phase)
- Postpone to full tomorrow: add Planned -> Backlog transition, clear PlannedDate, CHECK that Planned requires PlannedDate (Phase 1/2).
- DailyPlan is a read model, not an entity/table; toast link lives on Toasts (Phase 2).
- BreakToken gets a `Revoked` status in the domain; break end = ActivatedAt + Minutes (Phase 1).
- Uncomplete: only Available tokens are revoked; rejected while a break from that token runs (Phase 1).
- Lowering capacity below already-planned seats: reject vs apply to future days only (Phase 4).
- ProcrastinationSlots gets UpdatedAt, DeletedAt, RowVersion (Phase 2).
