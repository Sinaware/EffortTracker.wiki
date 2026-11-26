# Budgets

Budgets compare effort with Azure DevOps' **Original Estimate**, from epics down to tasks: how much is logged, how much
is left, and whether the work is on pace.

## Reports › Budgets

Open **Boards › Effort Reports** and choose **Budgets**. It shows the trees under the effort your filters match, from the
top: every item with an estimate, folded below the first level.

- **Estimate** adds up the Original Estimate under each item. **Logged** counts all effort ever logged under it,
  **Left** what remains, and **Used** the share of the estimate.
- **Pace** says whether the item is on track or heading over, from its Remaining Work. Over the estimate, it says *Over
  by* and Left turns negative.
- Click a row's pace for its **burndown**: the estimate left day by day, an even pace to the Target Date, and the
  forecast from Remaining Work.
- **Download CSV** has every row, folded or not, with decimal hours.

![Budgets with an epic's burndown](images/budgets.webp)

## The estimate card on a work item

A work item's **Summary** tab has an **Estimate** card: the Original Estimate under the item (its own when nothing under
it has one), the effort against it with Remaining Work and the forecast (*on track*, or *heading over* in amber), each
child against its own estimate, and how many items have none. Over the estimate, it says by how much, in red. An item
with nothing estimated looks as before.

![An epic's Summary with its estimate](images/summary.webp)

## Good to know

- Where each person sees only their own records, a member's Budgets view counts only their own effort and says so.
- The **Budget** dashboard widget shows one work item's effort against its estimate: see [Dashboard Widgets](Dashboard-Widgets).
- A sprint's work items against their estimates are on the Sprints page: see [Sprint View](Sprint-View).
