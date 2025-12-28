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
| Activity Types | Unlimited |
| Support | Community |

### How Users are Counted

A "user" is anyone who has logged at least one effort entry in your organization. The count is based on unique Azure DevOps user IDs across all projects.

Example:
- John logs effort in Project A → 1 user
- John logs effort in Project B → Still 1 user (same person)
- Jane logs effort in Project A → 2 users

### Staying on Free Tier

To stay within the free tier:
- Limit who logs effort to 5 team members
- If someone leaves, their historical entries remain
- New users cannot log effort if you're at 5 users

---

## Paid Plans

Paid plans are seat-based subscriptions managed through Paddle.

### Pricing

Visit [efforttracker.sinaware.com/pricing](https://efforttracker.sinaware.com/pricing.html) for current pricing.

### Features

All paid plans include:
- Unlimited users (based on seat count)
- Priority support
- All free tier features

### Seat-Based Licensing

- Each seat allows one user
- Users are counted by unique Azure DevOps user ID
- Seats are shared across all projects in the organization

Example:
- 10 seat subscription = up to 10 users
- If you have 10 users and need an 11th, add more seats

---

## Managing Your Subscription

### Purchasing a Subscription

1. Go to **Organization Settings** > **Effort Tracker**
2. Click **Add Seats** on the License Management tab
3. You'll be redirected to the Paddle checkout
4. Complete payment
5. Subscription activates immediately

![Purchase Flow](images/purchase-flow.png)
*The subscription purchase flow*

### Adding Seats

1. Go to License Management tab
2. Click **Manage Subscription**
3. In the Paddle portal, select "Change quantity"
4. Add seats as needed
5. Prorated charges apply

### Removing Seats

1. Access the Paddle billing portal
2. Reduce seat count
3. Changes apply at next billing cycle
4. Cannot reduce below current user count

### Updating Payment

1. Click **Manage Subscription**
2. Select "Update payment method"
3. Enter new card details
4. Changes apply immediately

### Canceling

1. Click **Manage Subscription**
2. Select "Cancel subscription"
3. Access continues until end of billing period
4. Falls back to free tier (5 user limit)

---

## Subscription Statuses

### Active

Normal operation. All features available up to your seat limit.

### Trialing

If trials are offered, full access during trial period. Payment required to continue after trial.

### Paused

Subscription temporarily paused:
- Existing users can view data
- New entries cannot be created
- Resume subscription to restore access

### Past Due

Payment failed:
- Grace period provided
- Update payment method to continue
- After grace period, may be canceled

### Canceled

Subscription ended:
- Falls back to free tier limits
- If over 5 users, new entries blocked
- Historical data preserved
- Can resubscribe anytime

---

## License Enforcement

### When Limits are Exceeded

If you exceed your license limit:

1. **Warning displayed**: Users see a license limit message
2. **New users blocked**: Users not yet in the system cannot log effort
3. **Existing users continue**: Users with existing entries can still add more
4. **Imports blocked**: CSV imports that would add new users are rejected

![License Warning](images/license-warning.png)
*License limit warning message*

### Resolving License Issues

**Option 1: Add Seats**
- Purchase additional seats via subscription management
- Takes effect immediately after refresh

**Option 2: Remove Users**
- Purge effort data from inactive users
- Their entries will be deleted permanently
- Frees up a seat for new users

**Option 3: Wait for Cancellation**
- If users have left the organization
- Their entries remain but no new seats consumed
- Only count users who are actively logging

---

## Billing

### Payment Methods

- Credit/debit cards (Visa, Mastercard, Amex)
- PayPal (where available)

### Invoices

- Invoices are sent to the subscription email
- Access invoice history in Paddle portal
- Download PDF invoices for accounting

### Billing Cycle

- Monthly or annual billing available
- Prorated charges for mid-cycle changes
- Cancel anytime, access until period end

---

## FAQ

### Do I need a subscription for testing?

No. The free tier allows full functionality for up to 5 users. Perfect for evaluation.

### What happens to my data if I cancel?

Your data is preserved. You just can't add new entries if over the free tier limit.

### Can I get a refund?

See our [Refund Policy](https://efforttracker.sinaware.com/refund.html) for details.

### Do you offer nonprofit discounts?

Contact support@sinaware.com for nonprofit and educational pricing.

### What's the difference between seats and users?

- **Seats**: What you pay for (license capacity)
- **Users**: Who has logged effort (actual usage)

Example: 10 seats with 7 users = 3 available seats for new users.

---

## Contact

For licensing questions:
- Email: support@sinaware.com
- Website: [efforttracker.sinaware.com](https://efforttracker.sinaware.com)
