# Pledge Tracking — Zoho Catalyst Developer Spec

CRY America Donor CRM · Dec 5, 2026 · all names and figures are dummy data

Screens: [PL1 New pledge](../PL-New.dc.html) · [PL2 Pledges list and detail](../PL-Track.dc.html)

A pledge is a promise to give, made mostly at galas or by high-net-worth donors. It is recorded by hand or imported from Givebutter, and it is marked Paid when donations of any payment type are linked to it. Pledges never post to QBO; only the money received does.

## How a pledge is created and closed

1. **Created:** by hand on the New Pledge form (Back Office or the Account Manager), or imported from Givebutter. Status Open.
2. **Paid down:** every donation that comes in for that donor, by any payment type (website, Givebutter, fiduciary platforms, checks, ACH or wire, stock), is checked for an open pledge. When it is linked, the pledge's Received goes up and its Balance goes down. Status Partly Paid.
3. **Closed:** when the Balance reaches 0 the pledge is marked **Paid**. A pledge past its fulfilment date with a balance shows Overdue until it is paid or written off.

The pledge itself never posts to QBO. Only the donations linked to it post, through their own payment-type workflow.

## New pledge form

Based on the Givebutter New Pledge form, with Fund and "Allow supporters to pay a custom amount" removed, and Account Manager and matching details added.

| # | Field | Type | Required | Rules |
| --- | --- | --- | --- | --- |
| 1 | Contact | Search + create | Yes | Searches existing donors by email (primary and secondary), mobile, full name, first name or last name; shows donor code, city and last gift; "Create new donor" opens the donor form |
| 2 | Send email to the contact immediately | Check box | No | Sends the pledge confirmation email when saved |
| 3 | Pledge type | Dropdown: Donation / Matching | Yes | Matching shows the matching section (next part) |
| 4 | Pledge amount (USD) | Currency | Yes | For Donation: entered. For Matching: read-only, Donor amount + Match amount |
| 5 | Pledged on | Date | No | Defaults to today; the gala date for gala pledges |
| 6 | Installment frequency | Dropdown: One-time, Monthly, Quarterly, Yearly | Yes | Not One-time: the CRM builds an installment schedule (equal amounts, last one takes any cents) |
| 7 | Intended fulfillment date | Date | Yes | On or after Pledged on; for installments, the last due date |
| 8 | Associated campaign | Dropdown, CRM Campaign Master | Yes | Active campaigns; carries the gala or appeal name |
| 9 | Account Manager | Dropdown | Yes | Employees with the Fund-raiser role; defaults to the donor's account manager in the CRM, can be changed for this pledge |
| 10 | Memo | Long text, 600 characters | No | Personal message, shown in the pledge email |
| 11 | Internal note | Long text, 600 characters | No | Staff only |
| 12 | Send automatic reminders | Toggle | No | Email reminder 48 hours before each due date |
| 13 | Count payments toward this campaign | Toggle, default On | No | Payments count in the campaign's raised total; turn Off for money that should not count as a gift |

**Buttons:** Cancel · Save and add another · Save. A pledge number is given on save (for example PL-2026-0101).

## Matching pledges

When Pledge type is **Matching**, the form asks:

| Field | Type | Required | Rules |
| --- | --- | --- | --- |
| Corporate donor | Dropdown, Corporate Company master | Yes | e.g. Northwind Corp, Contoso Ltd; the match is credited to its Corporate Donor Code |
| Donor amount | Currency | Yes | What the individual gives |
| Match amount | Currency | Yes | What the company matches; a "1:1" button copies the donor amount |
| Pledge amount | Read-only | Auto | Donor amount + Match amount |

The pledge keeps two parts, each with its own received and balance:

- **Donor part:** paid down by donations to the individual's donor code.
- **Match part:** paid down by matching donations to the corporate donor's code (usually from a platform disbursement match row, or a company check).

The pledge is Paid only when both parts reach 0. The donor's record shows the pledge; the company's record shows its match part, with the employee's name, so both sides see what is still due.

## Givebutter import

Gala pledges taken in Givebutter come in through the daily API sync (WF-10) or a pledge export file uploaded by the Back Office.

- Each Givebutter pledge becomes one CRM pledge, keyed by the Givebutter pledge ID; a repeat import updates it instead of creating a second one.
- Contact is matched to a donor by the same rules as other imports: email, then mobile, then full name with zip; anything unclear goes to the Back Office to link.
- The Givebutter campaign maps to a CRM Campaign through the Campaign Master (WF-16).
- Account Manager defaults to the donor's account manager; the Back Office can change it.
- Payments Givebutter records against its own pledge link to the CRM pledge automatically when the Givebutter transaction carries the pledge ID; other payments link as in the next section.
- Fund and custom-amount settings from Givebutter are ignored.

## Tracking payments against pledges

One rule runs in every payment workflow: when a donation is about to be created for a donor (or a corporate donor) who has an open pledge, the CRM suggests the pledge and the person creating the donation confirms or declines it.

| Payment type | Where the pledge is linked | Who confirms |
| --- | --- | --- |
| Website, Givebutter, Stripe (WF-6, WF-10) | Online import and donor match | Back Office; automatic when the payment carries the Givebutter pledge ID |
| Fiduciary platforms (Benevity, YourCause, CyberGrants, DAFs) | Platform Disbursements, Step 5 | Back Office; donor rows to the donor part, match rows to the match part |
| Checks | Check Deposit, Stage 2 | Back Office |
| ACH and wire | Direct credit processing | Back Office |
| Stock | Stock Donations, Stage 2 | Back Office |
| Manual donation entry | New donation form | Back Office |

Rules for every link:

- One donation can pay two or more pledges of the same donor, with an amount for each (as in the Check Deposit spec).
- A donation more than the balance: apply the balance and record the rest as a separate gift, or apply it all and mark Paid.
- A reversed, bounced or refunded donation takes its amount off the pledge, which reopens.
- With installments, a payment pays the oldest unpaid installment first.
- Only Paid closes a pledge; Partly Paid and Overdue pledges stay on the Account Manager's list.

**Pledge detail screen** shows the pledge, its installments, and every linked donation with its payment type, date, amount and document number, plus the received and balance for the donor and match parts.

## Statuses, reminders, QBO, permissions and data

| Status | When | Shown to |
| --- | --- | --- |
| Open | Saved, nothing received | Account Manager, Back Office |
| Partly Paid | Some received, balance left | Account Manager, Back Office |
| Overdue | Past the fulfillment date (or an installment due date) with a balance | Account Manager list and reminder |
| Paid | Balance 0 (both parts for Matching) | Closed |
| Written Off | Admin or Accountant, with a reason, e.g. donor withdrew | Closed |
| Cancelled | Entered in error, nothing received | Closed |

**Reminders:** with automatic reminders on, the donor gets an email 48 hours before each due date. The Account Manager gets a weekly list of Overdue pledges.

**QBO:** pledges are not receivables and never post to QBO. Only donations received post, through their own payment-type workflow; the pledge link is CRM-only.

**Permissions:**

| Role | Create / edit | Link payments | Write off | View |
| --- | --- | --- | --- | --- |
| Back Office | Yes | Yes | No | All |
| Fund-raiser (Account Manager) | Yes, own donors | No | No | Own pledges |
| Accountant | No | No | Yes | All |
| Admin | Yes | Yes | Yes | All |

**Reports:** pledged vs received by campaign or gala, by Account Manager, overdue pledges, and open match parts by corporate donor.

**Data Store:** `Pledge` (donor, type, amounts, dates, campaign, account manager, toggles, status, Givebutter pledge ID), `PledgeMatch` (corporate donor, donor amount, match amount), `PledgeInstallment` (due date, amount, paid), `PledgePayment` (pledge, donation, amount, part: donor or match).

## Points to confirm before build

1. **Givebutter pledges:** confirm they come through the Givebutter API or only as an export file, and whether Givebutter payments carry the pledge ID.
2. **Count payments toward this campaign:** keep this toggle (from the Givebutter form), or drop it too?
3. **Matching pledge without the company's commitment:** can the match part be recorded before the company confirms, or only once it does?
4. **Write-off:** who approves, and after how long overdue?
5. **Reminders:** email only, or also a call-list task for the Account Manager or tele-calling?
