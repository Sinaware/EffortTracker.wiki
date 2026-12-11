# Licensing

Effort Tracker offers a free tier for small teams and paid plans for larger organizations.

## Free Tier

The free tier is available to all organizations:

| Feature | Free Tier |
|---------|-----------|
| Users | Up to 5 |
| Projects | Unlimited |
| Effort Entries | Unlimited |
| Reports | Full access |
| Data Export | Full access |
| Activity types | Unlimited |
| Support | Community |

### How Users are Counted

A "user" is anyone who has logged at least one effort entry in your organization. The count is based on unique Azure DevOps user IDs across all projects.

Example:
- John logs effort in Project A → 1 user
- John logs effort in Project B → Still 1 user (same person)
- Jane logs effort in Project A → 2 users

Only **active** users count. Deactivating someone frees their seat immediately while keeping every
entry they logged — see [Active and Inactive Users](#active-and-inactive-users).

### Staying on Free Tier

To stay within the free tier:
- Limit who logs effort to 5 team members
- If someone leaves, deactivate them: their seat is freed and their history stays intact
- New users cannot log effort if you're at 5 active users

---

## Active and Inactive Users

Every person who has logged effort is **active** or **inactive**, and only active users consume seats.
Manage this in **Project Settings > Effort Tracker Settings > Users**, or organization-wide in
**Organization Settings > Effort Tracker > License management**.

| | Active | Inactive |
|---|---|---|
| Consumes a seat | yes | no |
| Can log or edit entries | yes | no — the account is read-only |
| Can be imported for | yes | no — imports naming them are refused |
| History kept and reported | yes | yes |
| Can stop a running timer | yes | yes — deliberately, so tracked time is never lost |

**Deactivating** is the right move when someone leaves the team: it frees the seat without deleting
their work. **Reactivating** requires a free seat — at capacity the button reports that the
organization is at its licensed capacity, so free a seat or add one first.

### A timer takes its seat when it stops

Someone without effort records takes a seat with their first entry, so they can start a timer only while a seat is
free. If others take the last seat before they stop it, **Stop** doesn't save the time: the form says "The timer's 0:42 was
not saved. Free tier limit reached. Your organization has 5 active users and the free tier allows 5. ..." The same
happens when the timer is closed automatically after its maximum duration. So an organization never has more people
than seats. Free or add a seat, then the time can be added with **Add effort**. Anyone who already has records,
deactivated people too, always keeps a stopped timer's time.

Reports and purge both offer a **User type** filter (all / active / inactive) so you can separate
current team members from past ones.

---

## Paid Plans

Paid plans are seat-based subscriptions managed through Paddle at **$1 per seat per month**.

### Features

All paid plans include:
- Unlimited users (based on seat count)
- All free tier features

### Seat-Based Licensing

- Each seat allows one **active** user
- Users are counted by unique Azure DevOps user ID
- Seats are shared across all projects in the organization
- Minimum 6 seats, since the free tier already covers 5 users

Example:
- 10 seat subscription = up to 10 users
- If you have 10 users and need an 11th, add more seats

---

## Managing Your Subscription

### Purchasing a Subscription

Only an organization administrator (a Project Collection Administrator) can buy or change seats.

1. Go to **Organization Settings** > **Effort Tracker**
2. Navigate to the **License management** tab
3. In the subscription status panel, enter the number of seats needed (at least 6)
4. Click **Buy seats**: Paddle's checkout opens in a new browser tab
5. Pay there; Paddle is the merchant of record and sends the receipt
6. The subscription is active as soon as Paddle confirms the payment: click **Refresh** on License management if it does
   not show yet

### Updating Seat Count

For existing subscriptions:

1. Go to the **License management** tab
2. In the subscription status panel, find **Total seats:**
3. Enter the new seat count
4. Click **Update seats**
5. Paddle prorates the change at once: added seats are charged for the rest of the billing period, removed seats are
   credited

#### Increasing Seats

- Takes effect immediately
- Prorated charge for remaining billing period
- New users can log effort right away

#### Decreasing Seats

- You **CANNOT** reduce seats below your current active user count, and never below 6
- To free seats first, deactivate users you no longer need (their history is kept), or purge their data

**Example**: You have 15 active users with 20 seats:
- You can reduce to 15 seats (matches the active user count)
- You CANNOT reduce to 10 seats while 15 users are active
- Deactivate 5 of them and 10 seats becomes available to set

The **Total seats** field enforces this before you submit: it will not accept a number below the
floor, and **Update seats** stays disabled until the value is valid.

### Manage subscription

Click **Manage subscription** to access the Paddle billing portal where you can:

- Update payment method
- View billing history
- Cancel subscription
- Download invoices

### Canceling

1. Click **Manage subscription**
2. Select "Cancel subscription"
3. Your paid seats stay until the end of the billing period
4. Then the organization returns to the free tier. If more than 5 people are active, the ones over 5 who logged effort
   least recently are deactivated automatically: their history stays, and you can reactivate them after subscribing again

---

## Subscription statuses

### Active

Normal operation. All features available up to your seat limit.

### Paused

Subscription temporarily paused:
- Nobody who already logs effort is locked out
- The free tier's limit of 5 applies to new people until the subscription is resumed
- Contact Sinaware support at support@sinaware.com to resume your subscription

### Past Due

Payment failed:
- Nobody who already logs effort is locked out
- The free tier's limit of 5 applies to new people until the payment goes through
- Update the payment method via **Manage subscription** to restore your seats
- If all of Paddle's retries fail, Paddle cancels the subscription (see Canceled)

### Canceled

Subscription ended:
- The organization is on the free tier again (5 active users)
- If more than 5 people were active, the ones over 5 who logged effort least recently are deactivated automatically, so
  the 5 most recently active keep working
- Everyone's history is kept, and deactivated people can still see it
- You can subscribe again at any time and reactivate them

---

## License Enforcement

### Key Principles

1. **Single Subscription per Organization**: Each organization can only have one active subscription at a time. Use "Update seats" to modify capacity, not checkout.

2. **Seat Reduction Blocked**: You cannot reduce seats below your number of active users. To need fewer seats, deactivate the people who no longer log effort; their history is kept.

### When Limits are Exceeded

If you exceed your license limit:

1. **Warning displayed**: Users see a license limit message
2. **New users blocked**: Users not yet in the system cannot log effort
3. **Existing users continue**: Users with existing entries can still add more
4. **Imports blocked**: CSV imports that would add new users are rejected

### Resolving License Issues

**Option 1: Add Seats**
- Purchase additional seats via subscription management
- Takes effect immediately after refresh

**Option 2: Deactivate Users**
- Deactivate people who no longer log effort, in **License management** or **Project Settings > Users**
- Their seat is freed at once and their entries stay in reports
- Reactivate them later when a seat is free

---

## Billing

### Invoices

- Invoices are sent to the subscription email
- Access invoice history in Paddle portal
- Download PDF invoices for accounting

### Billing Cycle

- Monthly billing
- Seat changes are prorated at once
- Cancel anytime; your seats stay until the period ends

---

## FAQ

### Do I need a subscription for testing?

No. The free tier allows full functionality for up to 5 users. Perfect for evaluation.

### What happens to my data if I cancel?

Your data is kept. If more than 5 people were active, the ones over 5 who logged effort least recently are deactivated: they can still see their history but not add to it until you subscribe again and reactivate them.

### Can I get a refund?

See our [Refund Policy](https://efforttracker.sinaware.com/refund.html) for details.

### What's the difference between seats and users?

- **Seats**: What you pay for (license capacity)
- **Users**: Who has logged effort (actual usage)

Example: 10 seats with 7 users = 3 available seats for new users.

---

## Contact

For licensing questions:
- Email: support@sinaware.com
- Website: [efforttracker.sinaware.com](https://efforttracker.sinaware.com)
