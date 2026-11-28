# Sprint View

Azure DevOps' **Sprints** page has an **Effort** tab beside Taskboard, Backlog and Capacity. It shows the sprint that is
open there, for that team; switch team or sprint with Azure DevOps' own pickers.

![The Sprints page's Effort tab](images/sprint.webp)

- **Capacity** comes from the team's Capacity tab; before the team sets any, the tab says *No capacity set*.
- **Logged** is the effort the team's members logged in the sprint's dates, with its pace against the capacity and the
  share of the sprint gone.
- **People**: each person's capacity and effort in the sprint. Switch it between **Sprint**, **Days** and **Weeks**:
  - **Days** has a column per working day: each person's effort that day against their capacity for it, a ✓ when it is
    met, and the work item they spent the most effort on (its number opens it). A day off on the Capacity tab shows
    *Off*; a weekend day someone logged effort on gets a column of its own. A working day so far with nothing logged
    shows 0:00 and an empty meter, so it stands out from the days ahead, which show –.
  - **Weeks** adds each week up, the week in progress against its capacity so far.
  - Both end with each person's effort, their capacity up to today and how much of it is used, and, where the project
    has billable on, their effort in **Billable** and **Not billable** columns. The **Team** row adds everyone up.

  ![People by Days: each person's day against their capacity](images/sprint-days.webp)

- **Work items in the sprint** are measured against their Original Estimate the way [Budgets](Budgets) measures them:
  estimates and Remaining Work added up from the tasks, and everyone's effort under each item. The burndown runs to the
  sprint's end.
- **Moved out** lists items that were in the sprint and are in another iteration now, with where they are and the team's
  effort on them in the sprint's dates.

## Good to know

- Where the project lets each person see only their own records, the tab counts only yours and says so; Days and Weeks
  then show only your own row.
- A sprint without dates has nothing to count; the tab says how to give it some.
