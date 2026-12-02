# Approvals

When approval of effort is on, members submit their effort for a week or a month, and approvers approve it or send it
back with a reason. Approved effort is locked, and every decision is logged.

## Turning it on

A project administrator sets it in **Project Settings › Effort Tracker › Options**:

- **Approval of effort**: *Off* (the default), *Weekly* or *Monthly*.
- **Approvers group**: an Azure DevOps group whose members approve; groups nested in it count too. With none chosen, the
  project's administrators approve.
- **Approvers may approve their own effort**: off by default. Tick it where one person approves alone: approvers then
  approve, send back and reopen their own periods as they do anyone else's.

Turning it off unlocks everything; turned on again, what was approved is still approved.

## Submitting your effort

My Effort Records shows a bar above the grid with the period's state: *Not submitted*, *Waiting for approval*, *Sent
back* or *Approved*.

- **Submit week for approval** (or **month**) sends it to the approvers. It is locked while it waits; **Withdraw** takes
  it back to change it.
- **Sent back**: the approver's reason shows. Change what's needed and submit again.

![A submitted week, waiting for approval](images/member-week.webp)

## Approving

**Boards › Effort Approvals** has three tabs: *Waiting*, *Sent back* and *Approved*.

- **Show entries** lists a person's entries for the period, with their work items and notes.
- **Approve**, or **Send back** with a reason. Tick several and **Approve selected** to approve them at once.
- **Reopen** opens an approved period again.
- Nobody approves, sends back or reopens their own period, unless the project lets approvers: your own row then says
  *Someone else approves this*.

![Effort Approvals](images/approvals.webp)

## What an approval locks

- An approved period refuses new and changed effort, for administrators too: on the work item's Effort tab, in My
  Effort Records and in Reports' bulk change.
- A Quick Timer stopped into an approved week saves nothing, and a new timer won't start there; the control says why.
- A project administrator's CSV import may still add effort to an approved period.

## In Reports

Where approval of effort is on, Reports has an **Approval** filter (*All*, *Approved*, *Not approved*) for the list and
the pivot, and the CSV download has an **Approval** column. A CSV with that column can be imported in Project Settings;
the column is ignored.
