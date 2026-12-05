# Check Deposit Form — Zoho Catalyst Developer Spec

CRY America Donor CRM · Nov 28, 2026 · all data in examples is dummy

Screens: [C1 Accountant entry](../CHK-Form-Entry.dc.html) · [C2 Back office mapping and bank credit](../CHK-Form-Mapping.dc.html) · Workflow: [WF-9 Check deposit](../WF9-Check-Deposit.dc.html)

## Purpose and flow

One Check Deposit record per check. It is filled in three stages by two roles: the CRY America Accountant (stages 1 and 3) and the CRY America Back Office Team (stage 2).

1. **Accountant enters the check:** fields in Stage 1, with the check image and donation form attached. Then Submit or Cancel.
2. **If Rejected is ticked:** the record stops at status Rejected. It is never sent to the back office and no donation is created.
3. **Back office maps the check:** Donor Code, Campaign, Cause, QBO Class, QBO Account and any pledge. Then Create Donation Transaction.
4. **Accountant enters the Bank Credit Date** once the bank statement shows the credit. This closes the record and makes it ready for QBO posting, which the accountant does after checking.

## Stage 1 — Accountant enters the check

All fields are editable by the Accountant until Submit. After Submit they are read-only to everyone except an Admin.

| # | Field | Type | Source / default | Required | Rules |
| --- | --- | --- | --- | --- | --- |
| 1 | Check Collected Date | Date | Entered | Yes | Not in the future |
| 2 | Check Transaction Date | Date-time, read-only | Server date and time when the record is created | Auto | Never editable, never taken from the browser |
| 3 | Check # | Text, up to 10 digits | Entered | Yes | Digits only; warn on a duplicate (same Check #, amount and donor name) |
| 4 | Check Date | Date | Entered | Yes; if the check has no date, the Accountant fills it in | Stale (more than 6 calendar months before the Collected Date, as UCC §4-404; or past the Void After days when filled): Submit is blocked unless Rejected is ticked with reason Stale check. Post-dated (after the Collected Date): allowed; the deposit and the Bank Credit Date must be on or after the Check Date |
| 4a | Void After (days) | Number, optional | Entered only when the check prints "Void after X days" | No | 1–365; if the Collected Date is more than this many days after the Check Date, the check is stale |
| 5 | Check Amount | Currency, USD, 2 decimals | Entered | Yes | Greater than 0 |
| 6 | Donor Name | Text | Entered, as printed on the check | Yes | Free text; the back office links it to a Donor Code in Stage 2 |
| 7 | Donor State | Dropdown | US state list (2-letter codes) | Yes | Used later to route unknown checks to the right Action Center |
| 8 | Deposited into Bank, then Payment Type | Dropdown (bank); read-only (payment type) | Accountant picks the bank (Payment Type master, which carries the QBO bank ID); the matching Payment Type fills in automatically | Yes | Payment Type cannot be edited; only banks with an active check payment type are listed |
| 9 | Notes | Long text | Entered | No | Up to 2,000 characters |
| 10 | Check Image | File | Upload | Yes | JPG, PNG or PDF; up to 10 MB |
| 11 | Donation Form | File | Upload | No | JPG, PNG or PDF; up to 10 MB |
| 12 | Rejected | Check box | Default unticked | No | See Rejection rules |
| 13 | Reject Reasons | Multi-select | Mismatch between words and figures · No signature · Stale check | Yes, if Rejected is ticked | Hidden unless Rejected is ticked |

US stale-check rule: under UCC §4-404 a bank is not obliged to pay an uncertified check presented more than six months after its date (it may still pay in good faith). CRY America does not receive Treasury checks as donations, so they are not handled.

**Buttons (Accountant only):**

- **Submit:** runs all checks above. If Rejected is unticked, the record goes to status Pending Back Office and the back office queue. If Rejected is ticked, the record goes to status Rejected.
- **Cancel:** closes the form without saving. If the record was saved as a draft, nothing is sent anywhere.

Both attachments go to Catalyst Stratus (file storage), not the Data Store. The check image shows the donor's account and routing numbers, so it can only be opened by the Accountant, the Back Office and Admin roles.

## Rejection rules

A rejected check is never sent to the back office, never creates a donation and never posts to QBO.

- Rejected ticked → at least one Reject Reason is required, or Submit is blocked.
- Mismatch between words and figures, No signature, or Stale check → status Rejected. The record stops there.
- No check date → not a rejection. The Accountant fills in the Check Date and adds a line in Notes saying the check was undated.
- A rejected record stays in the list, read-only, with its image, for the audit trail. The Accountant keeps the physical check (this is rare); it is not returned and the CRM sends the donor nothing.
- Only an Admin can reopen a rejected record, for example when the donor sends a corrected check under the same record. A new check gets a new record.

## Stage 2 — Back Office maps the check

The back office sees Stage 1 read-only (with both attachments) and fills the fields below, including whether the check is against a pledge.

| Field | Type | Source | Required | Rules |
| --- | --- | --- | --- | --- |
| Donor Code | Lookup | Donor master: search by name, state, email or phone | Yes | Suggest matches on Donor Name + Donor State; "New donor" opens the donor form and returns the new code |
| Campaign | Dropdown | Campaign master (WF-16) | Yes | Only campaigns active on the Check Date |
| Cause | Dropdown | Cause master, which carries the QBO account ID | Yes | Only active causes |
| Against Pledge | Yes / No | Default No; set to Yes automatically if the donor has an open pledge, back office confirms | Yes | Enabled only after Donor Code is filled |
| Pledge | Lookup, one or more | Open pledges of this donor: pledge no., campaign, pledged, received, balance, due date | Yes, if Against Pledge is Yes | One check can pay two or more pledges of the same donor: enter the amount for each; Campaign and Cause fill from each pledge; warn if an amount is more than that pledge's balance |
| QBO Class | Dropdown | QBO Class master (3 levels) | Yes | Back Office only; only active, lowest-level classes can be picked |
| QBO Account Name | Dropdown | QBO Account master | Yes | Back Office only; only active income accounts |

**Checks against a pledge:**

- When the back office picks a Donor Code, the CRM checks for open pledges (status Open or Partly Paid). If there is one, Against Pledge is set to Yes and the pledge is suggested; the back office confirms or changes it.
- On Create Donation Transaction, the donation links to the pledge. The pledge's Received goes up by the Check Amount and its Balance goes down.
- Pledge status updates on its own: Partly Paid while a balance remains, Fulfilled when the balance reaches 0.
- If the check is more than the balance, the back office chooses: apply the balance to the pledge and record the rest as a separate gift, or apply it all and mark the pledge Fulfilled.
- If the check later bounces or the donation is reversed, the amount comes off the pledge's Received and the status goes back to Open or Partly Paid.
- Pledges are tracked only in the CRM. They are not booked as receivables in QBO, so the QBO posting is the cash received as an ordinary donation, with no pledge link.

**Create Donation Transaction** (Back Office only):

- Enabled only when status is Pending Back Office and all required Stage 2 fields are filled.
- Creates one Donation record (one per pledge when the check pays several pledges): donor, amount, Check Date as the gift date, campaign, cause, payment type, QBO class and account, and a link back to this check.
- Gives the donation its document number: the CRM running serial with a year prefix (for example 2026-000123).
- Sets the check to status Donation Created and locks Stage 2.
- Clicking twice must not create two donations: disable the button on click and check on the server that no donation already links to this check.

If the donor cannot be identified, the back office leaves the record at Pending Back Office and the WF-9 unidentified-check process applies (fundraiser email, reminders, general gift after 90 days).

## Stage 3 — Accountant enters the Bank Credit Date

| Field | Type | Required | Rules |
| --- | --- | --- | --- |
| Bank Credit Date | Date | Yes, to close the record | Same day as the Check Date or later; must not be in the future; enabled only when status is Donation Created |

- On save, status becomes Bank Credited and the donation is ready for the Accountant to post to QBO.
- Error text if the date is before the Check Date: "Bank Credit Date cannot be before the Check Date (MM/DD/YYYY)."
- A check that bounces after deposit is not handled here: it goes to the returned-check process and reverses the donation.

## Statuses, permissions and data

**Statuses** (one field, set only by the server):

| Status | Set when | Next action by |
| --- | --- | --- |
| Draft | Accountant saves without submitting | Accountant |
| Rejected | Submit with Rejected ticked | None (Admin can reopen) |
| Pending Back Office | Submit without Rejected | Back Office |
| Donation Created | Create Donation Transaction | Accountant (Bank Credit Date) |
| Bank Credited | Bank Credit Date saved | Accountant (QBO posting) |
| Posted to QBO | QBO returns the voucher ID | None |

**Permissions** (Catalyst Authentication with Google sign-in; roles set in Catalyst):

| Role | Stage 1 | Stage 2 | Stage 3 | Attachments |
| --- | --- | --- | --- | --- |
| Accountant | Create, edit until Submit | View | Edit | View, upload |
| Back Office | View | Edit until donation is created | View | View |
| Admin | Reopen | Reopen | Reopen | View |
| Fundraiser | No access | No access | No access | Check image only, through the WF-9 email, with account and routing numbers masked |

**Data Store table `CheckDeposit`:** one row per check, with the Stage 1 fields, Donor Code, Campaign ID, Cause ID, QBO Class ID, QBO Account ID, Against Pledge, Donation ID(s), with pledge splits (Pledge ID, amount, Donation ID) in a child table `CheckPledgeSplit`, Bank Credit Date, Status, the two Stratus file IDs, and created/updated by and time. Masters are referenced by ID, not by name, so a renamed class or account does not break old records.

**Audit:** every save writes who, when, field, old value and new value to an audit table. Status changes are logged the same way.

## Points to confirm before build

1. **Donation Form:** optional, as written here, or required?
