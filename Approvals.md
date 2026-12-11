# Approvals

When approval of effort is on, members submit their effort for a week or a month, and approvers approve it or send it
back with a reason. Approved effort is locked, and every decision is logged.

## Turning it on

A project administrator sets it in **Project Settings › Effort Tracker › Options**:

- **Approval of effort**: *Off* (the default), *Weekly* or *Monthly*.
- **Approvers group**: an Azure DevOps group whose members approve; groups nested in it count too. With none chosen, the
  project's administrators approve.
- **Who approves a submission**: *Anyone in the approvers group* (the default: every approver sees every submission) or
  *A specific approver the member picks*: members pick their approver when they submit, and only that approver and the
  administrators see it. Weeks submitted before the change go on as they were: anyone in the group decides them. Switched back, every approver sees and decides
  everything again.
- **Approvers may approve their own effort**: off by default. Tick it where one person approves alone: approvers then
  approve, send back and reopen their own periods as they do anyone else's.

Turning it off unlocks everything; turned on again, what was approved is still approved.

**Switching between weekly and monthly** takes effect from the 1st of the current month. Before it is saved, the admin
sees how many periods it takes back (approved, waiting and sent back) and of how many people; Cancel keeps the setting.
Every period of the old kind from the 1st on is taken back, approved ones included: the effort stays, and its people
submit those days again in the new kind. A week across the 1st keeps its days before the 1st, in its state, as a short
week. Periods before the month stay as they were, in their own kind, and switching back restores nothing. A page opened
before the switch can't submit the old kind: it says so and takes the new one. Each period taken back is written to the
audit log with who had approved it.

## Submitting your effort

My Effort Records shows a bar above the grid with the period's state: *Not submitted*, *Waiting for approval*, *Sent
back* or *Approved*.

- **Submit week for approval** (or **month**) sends it to the approvers. It is locked while it waits; **Withdraw** takes
  it back to change it. A week or month with nothing logged can't be submitted: there's nothing to approve.
- **Sent back**: the approver's reason shows. Change what's needed and submit again.
- Where a specific approver approves, **Approver** beside the button picks who: the group's people, yourself only where
  approvers may approve their own. The one you picked last comes first.

![A submitted week, waiting for approval](images/member-week.webp)

## Approving

**Boards › Effort Approvals** shows one week or month at a time, starting with this one: **‹** and **›** step to the
one before or after, **This week** comes back. It has three tabs: *Waiting*, *Sent back* and *Approved*.

- Periods waiting from other weeks or months are named on a line under the list; **Show them** lists them under
  *Waiting*, so nothing waiting is out of sight.
- **People** narrows the list to one person, and **All people** shows everyone again; the person picked stays picked
  from one period to the next.

- **Show entries** lists a person's entries for the period, with their work items' titles and notes; it says
  *Loading entries…* until they are in.
- **Approve**, or **Send back** with a reason. Tick several and **Approve selected** to approve them at once.
- **Reopen** opens an approved period again.
- Where a specific approver approves, approvers see only what was sent to them (and what was submitted before the
  change). Administrators among the approvers (only approvers open Approvals) see everything: an **Approver** column and filter show whom each went to, and **Reassign**
  sends a waiting one to another approver; the audit log keeps who it went from and to.
- Nobody approves, sends back or reopens their own period, unless the project lets approvers: your own row then says
  *Someone else approves this*.

![Effort Approvals](images/approvals.webp)

## What an approval locks

- An approved period refuses new and changed effort, for administrators too: on the work item's Effort tab, in My
  Effort Records and in Reports' bulk change.
- A Quick Timer stopped into an approved week saves nothing, and a new timer won't start there; the control says why.
- A project administrator's CSV import may still add effort to an approved period.

## In Reports

Where approval of effort is on, Reports' List View has an **Approval** column with each record's approval, Reports has
an **Approval** filter (*All*, *Approved*, *Not approved*) for the list and
the pivot, and the CSV download has an **Approval** column. A CSV with that column can be imported in Project Settings;
the column is ignored.
