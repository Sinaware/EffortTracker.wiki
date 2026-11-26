# Dashboard Widgets

Four widgets for Azure DevOps dashboards. On a dashboard, choose **Edit**, then **Add a widget**, and search for them.

![The four widgets on a team dashboard](images/widgets.webp)

## Hours this sprint

The team's hours in its current sprint against the capacity from Azure DevOps' Capacity tab, today's place in the sprint
and the pace. It compares with the previous sprint at the same day, and draws a bar for each working day, today's marked.

## Time by person

Each person's hours over the widget's period. Over every activity type, a bar turns amber below 8 hours a working day
before today.

## Time by activity type

Hours per activity type over the widget's period, as a ring.

## Budget

One work item's effort against the Original Estimate under it, with its pace, as [Budgets](Budgets) counts it. Its
settings take the work item's ID; without one, it asks for it.

## Settings

Each widget's settings choose the **team** (or everyone), the **period** (the team's current sprint, the last 7 days, or
this month) and the **activity types** to count. The preview follows each change, and **Save** keeps them. A new widget
counts the dashboard's team; a team without a dated current sprint is told so.
