# WF-17 Event Espresso and Charitable: campaigns, registrations, reconciliation and refunds

The CRM takes campaigns and gifts from Event Espresso and Charitable, checks every payment against Stripe or PayPal, and only then posts it to QuickBooks Online. When the website and the gateway disagree, the gateway wins and the CRM puts the website right; refunds start in the CRM. Events move to Stripe with the new website in H1 2027; until then the same rules run on the Auth.net Events account.

Workflow board: `WF17-Event-Espresso-Charitable.dc.html`.

## 1. Campaigns from the events site

| From the website | CRM Campaign Master field |
| --- | --- |
| Event Espresso EVT_ID, or Charitable campaign ID | Website link (Event Espresso code or Charitable ID) → CRM campaign code |
| Event or campaign name | Campaign name |
| Fundraising event, or campaign | Type (Category · Sub-category → QBO class group) |
| Event date and venue | Start date; Action Center (QBO class level 3) |
| Charitable goal and end date | Goal; end date |

- A new event arrives as a draft campaign in the unmapped-campaign queue. The back office sets its category and Action Center, which fixes its QBO class, before its first gift can post.
- Later changes on the website (name, date) update the campaign. They never change its code, class or account.
- Event Espresso has no built-in webhooks: a small WordPress hook on event save sends the event to the CRM, and an hourly pull of the events API catches anything missed. Charitable Automation Connect sends campaign data (ID, title, goal, end date); whether it fires on campaign creation is being checked with Charitable.

## 2. Event Espresso registrations

Sent by a WordPress hook when a payment is approved, with the daily pull as the safety net. Only the paying (primary) registrant becomes a gift.

| Field | Use in the CRM |
| --- | --- |
| REG_ID | Registration reference on the gift |
| EVT_ID | Campaign (through the website link) |
| STS_ID | Registration status: only RAP (approved) becomes a gift |
| TKT_ID and ticket name | Ticket type on the gift |
| TXN_ID | Event Espresso transaction; joins payment and line items |
| Registrant name | Donor match or new donor |
| Amount paid | Gift amount |
| Is sponsorship | Sponsorship flag → Event Donations:Sponsorships |
| Payment gateway ID | PAY_txn_id_chq_nmbr: the Stripe or PayPal transaction ID used to match |
| Donation amount | Add-on donation (a separate line item), split from the ticket amount for the receipt |

## 3. Charitable donations

Charitable Automation Connect (Charitable Pro 1.8.13 or later; CRY America has Charitable Pro) sends a webhook on a new donation, a refund and a cancelled recurring plan. The donation payload holds the donation ID, donor name, email, address, phone, subtotal, total, date, status, gateway and gateway transaction ID. The campaign ID and a sponsorship flag are not listed in the donation payload; CRY America is checking with Charitable how to add them. If they cannot be added, set one webhook per campaign.

## 4. Match with Stripe and PayPal

The gateway is the record of the money. Every Event Espresso payment and Charitable donation is matched to its Stripe or PayPal transaction on the gateway transaction ID and amount. Stripe also gives the fee and the payout each charge belongs to; one Stripe payout is one bank credit, so the CRM posts one QuickBooks Online deposit per payout. PayPal works the same way through its transaction search.

## 5. Mismatches

| Case | CRM action | Website update |
| --- | --- | --- |
| Paid in Stripe or PayPal, failed or pending in Event Espresso | Record the gift from the gateway | CRM sets the registration to approved and adds the payment, by the Event Espresso REST API |
| Paid in Stripe or PayPal, failed or pending in Charitable | Record the gift from the gateway | Back office marks the donation complete in Charitable (task from the CRM); Charitable has no documented API for this |
| Approved on the website, no matching charge | Gift not posted; exception queue | After review, CRM sets the registration to pending or not approved |
| Amounts differ | Exception queue | As decided by the back office |

**Emails:** registrations that succeed at checkout keep Event Espresso's normal emails. When a registration failed on the website but the gateway shows it paid, the confirmation email goes only after the CRM has reconciled the payment and set the registration to approved. If the REST update does not send it by itself, the CRM asks Event Espresso to resend it (to test).

## 6. Refunds

All refunds are requested in the CRM, with a reason, and approved by the accountant.

1. The CRM refunds the charge through the Stripe or PayPal API.
2. Charitable updates itself: Stripe and PayPal notify Charitable, which marks the donation Refunded, and Automation Connect confirms it to the CRM.
3. Event Espresso: the CRM records the refund and cancels the registration through the Event Espresso REST API.
4. QuickBooks Online: the refund is a negative line in the Stripe payout deposit it comes out of; in a locked month, a journal entry in the open month. A tax receipt already sent is voided and reissued.
5. A refund made directly in Stripe, PayPal, Charitable or Event Espresso is picked up from the gateway the same day and goes through steps 2–4.

## Access

Event Espresso accepts REST writes (since version 4.9.36) only from site administrators, so the CRM uses one dedicated administrator account with a WordPress Application Password, and every write is logged in the CRM.

## To confirm with Charitable

- A campaign-created trigger in Automation Connect.
- How to send the campaign ID and sponsorship flag with each donation.

## Sources

- [Event Espresso REST API, writing data](https://github.com/eventespresso/event-espresso-core/blob/master/docs/C--REST-API/ee4-rest-api-writing-data.md)
- [Charitable Automation Connect](https://www.wpcharitable.com/documentation/charitable-automation-connect/)
- [Charitable: how to refund a donation](https://www.wpcharitable.com/documentation/how-to-refund-a-donation/)
- [Event Espresso registrations](https://support.eventespresso.com/article/492-registrations-ver-4-1)
