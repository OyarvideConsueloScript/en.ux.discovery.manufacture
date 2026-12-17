# Process map: as-is / to-be

- **As-is**: how it works today, exactly as observed (including shortcuts and workarounds).
- **To-be**: how it would work with the proposed improvement.

The value is in **the comparison**: it shows what gets eliminated, what changes and who is impacted.

## How to build it

1. Define the **start and end** of the process (e.g., from the moment the production order arrives until the batch is shipped).
2. List the **roles** involved (each one is a row or "swimlane").
3. Draw the steps in order, one verb per step ("Load order", "Check plate").
4. Mark **decisions** (does it comply? yes / no).
5. At each step, note: the system or tool used, time, and problems.
6. Validate the as-is with the people who do the work, not just with supervision.
7. Only then design the to-be.

## Table template (as-is)

| # | Role | Step | Tool / system | Typical time | Pain or waste | Evidence (interview / data) |
|---|---|---|---|---|---|---|
| 1 | | | | | | |
| 2 | | | | | | |

**Types of waste to look for:** waiting, rework, scrap, unnecessary transport, double data entry, approvals that block, searching for information, overproduction, overprocessing.

## Table template (to-be)

| # | Role | New or modified step | What changes vs. as-is | Expected benefit | Risk / requirement |
|---|---|---|---|---|---|
| 1 | | | | | |

## Mermaid diagram (renders directly on GitHub)

```mermaid
flowchart LR
  subgraph AS-IS
    A1[Order arrives on paper] --> A2[Operator enters data in a spreadsheet]
    A2 --> A3{Is the data complete?}
    A3 -- No --> A4[Calls supervision]
    A4 --> A2
    A3 -- Yes --> A5[Machine starts]
  end
  subgraph TO-BE
    B1[Digital order on tablet] --> B2[Automatic data validation]
    B2 --> B3{Complete?}
    B3 -- No --> B4[On-screen alert with the missing data]
    B4 --> B2
    B3 -- Yes --> B5[Machine starts]
  end
```

## Summary of the change (complete at the end)

| Indicator | As-is | To-be | How it is measured |
|---|---|---|---|
| Total steps | | | |
| Cycle / setup time | | | |
| Double data-entry points | | | |
| Scrap at start-up | | | |
| Roles whose tasks change | | | |

## Checklist

- [ ] The as-is was validated with the people who do the work.
- [ ] There are real times (measured or observed), not just estimates.
- [ ] Each pain point has evidence.
- [ ] The to-be doesn't fix everything: it targets the 2-3 main pain points.
- [ ] We identified which roles change tasks and how they will be trained.
