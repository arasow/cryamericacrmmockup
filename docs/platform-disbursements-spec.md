# Platform Disbursements (Fiduciaries) — Zoho Catalyst Developer Spec

CRY America Donor CRM · Dec 5, 2026 · all names and figures are dummy data

Screens: [PD1 Disbursement entry](../PD-Entry.dc.html) · [PD2 CRM file and tally](../PD-File.dc.html) · [PD3 Manual donor identification](../PD-Match.dc.html) · [PD4 Create donations, bank and QBO](../PD-Create.dc.html)

Gifts that reach CRY America through giving platforms (Benevity, YourCause, CyberGrants, Fidelity Charitable, Chariot, Bright Funds and others) are recorded per disbursement, checked against the money sent, then turned into donations for each donor and each matching company.

## Flow

```mermaid
flowchart LR
  A[1 Disbursement<br/>from platform email] --> B[2 Load CRM file<br/>upload prepared file]
  B --> C{3 Tallies?}
  C -- "yes" --> D[4 Match donors<br/>file code, email, name+zip]
  C -- "under $1: Accountant approves with reason" --> D
  C -- "$1 or more" --> F[Fix file, re-upload]
  F --> B
  D --> M[Manual ID queue<br/>rows not auto-matched]
  M --> E[5 Create donations<br/>gift, match, pledge, tele-calling]
  E --> G[6 Thank-you<br/>no receipt: fiduciary]
  G --> H[7 Received date<br/>Accountant, from bank]
  H --> Q[Posted to QBO]
```

A file that does not tally goes back to the Back Office and nothing is processed. Only rows the rules cannot match go to the manual queue.

## Masters

Three masters, maintained by Admin and the Back Office. Every disbursement and every CRM file row refers to them by ID.

**Platform Master**

| Field | Type | Rules / example |
| --- | --- | --- |
| Platform Name | Text, unique | Benevity, YourCause, CyberGrants, Fidelity Charitable, Fidelity Marketplace, Chariot, Bright Funds, DAF (other), Other |
| Fiduciary | Yes / No | Yes for all except Fidelity Marketplace |
| Receipt sent by | Platform / CRY America | Platform when Fiduciary = Yes; drives the thank-you rule |
| Payment Methods | Multi-select: EFT, Check | Benevity: EFT; CyberGrants: EFT and Check |
| Default Bank Account | Lookup: Bank master (QBO bank ID) | Auto-fills on the disbursement; can be changed there |
| Report Source | Email / Platform URL | Where the back office gets the report |
| Column Map | Child table | Platform column → CRM file column (Step 2); lets the CRM build a pre-filled CRM file from the platform's own report |
| Active | Yes / No | Inactive platforms are hidden in dropdowns |

**Grantor (Disbursement From)** — child of Platform. Who actually sends the money. Examples: American Online Giving Foundation and UK Online Giving Foundation (Benevity), Charities Aid Foundation America (CyberGrants), Fidelity Charitable Gift Fund. Fields: Grantor Name, Platform, Currency, Active.

**Corporate Company** — the matching companies, each one a Corporate donor in the Donor master.

| Field | Type | Rules / example |
| --- | --- | --- |
| Company Name | Text | Northwind Corp |
| Corporate Donor Code | Lookup: Donor master (type Corporate) | US-2015-004210; matches are credited here |
| Platforms | Multi-select: Platform | Northwind Corp gives through Benevity |
| Name aliases | List of text | Spellings seen in platform files ("Northwind Corporation", "Northwind Rewards") so rows map without retyping |
| Default Campaign | Lookup: Campaign | Used when a row has no CRM Campaign Code |
| Active | Yes / No | |

**Default cause and QBO posting rules for platform gifts**

- Every platform donation and matching gift takes the default cause **CCF – Contribute to Child Future** (a setting, editable by Admin). The Back Office does not pick a cause.
- QBO Class comes from the CRM Campaign Master, as for all donations.
- QBO Account (Chart of Accounts) normally comes from the Cause master. Platform gifts post by their own rules instead, kept in a **Platform Posting Rule** table:

| Gift type | How the CRM knows | QBO account (examples, to confirm with Michelle) |
| --- | --- | --- |
| Donor gift (employee or individual) | Donation Amount > 0 | Contribute to Child Future (CCF) income account – to confirm |
| Employee giving match | Match Amount > 0, company match programme | Corporate Matching Donations:EG Matching |
| Other company match | Match Amount > 0, campaign marked "Other matching" | Corporate Matching Donations:Other Matching |
| Volunteer hours match | Platform donation method "Volunteer" (Benevity) | Event Donations:Hours Matching |
| Event match through an Action Center | Match on a campaign of type Event with an Action Center | Event Donations:Corp. Match Action Center |

Each rule has: Platform (or All), Gift type, Campaign type (optional), QBO Account ID, Active. The most specific rule wins (platform + campaign type before All). A row no rule covers stops at Create Donations until the Accountant adds the rule.

## Step 1 — Enter the disbursement

Done by the Accountant or the Back Office as soon as a platform's disbursement email arrives. One record per disbursement (Benevity Disbursement ID, YourCause or CyberGrants Payment Number, Fidelity ACH Group ID, Chariot Deposit ID).

| # | Field | Type | Source / default | Required | Rules |
| --- | --- | --- | --- | --- | --- |
| 1 | Platform | Dropdown | Platform Master | Yes | Active platforms only |
| 2 | Disbursement From (Grantor) | Dropdown | Grantors of the chosen platform | Yes | Filters when Platform changes |
| 3 | Payment Method | Dropdown: EFT / Check | Platform's methods | Yes | Only the methods the platform uses |
| 4 | Bank Account Received | Dropdown | Auto-fills from the Platform's default bank | Yes | Can be changed to the bank the money actually reached |
| 5 | Disbursement ID | Text | Entered from the email | Yes | Unique per platform; a repeat is blocked |
| 6 | Disbursement Date | Date | Entered | Yes | Not in the future |
| 7 | Bank Reference # | Text | Entered (ACH trace or check number) | Yes for EFT | For Check, the check number |
| 8 | Bank Transfer Date | Date | Entered | Yes | On or after the Disbursement Date |
| 9 | Sent Amount (USD) | Currency | Entered from the email | Yes | Greater than 0; used by the tally rule |
| 10 | Received Date in CRY America Bank A/c | Date | Accountant, from the bank statement | Yes, before QBO posting | On or after the Bank Transfer Date; Accountant only |
| 11 | Platform report | File (CSV, XLS, XLSX) | Upload | Yes, before Step 2 | Up to 10 MB; more than one file allowed |
| 12 | Notes | Long text | Entered | No | |

**Buttons:** Save draft · Save and continue to Step 2 · Cancel.

Payment Method Check: the check itself is entered once, in the Check Deposit form, with Payment Type "Platform check"; this disbursement links to that check record instead of a second bank entry (see Points to confirm).

## Step 2 — Prepare and upload the CRM file

The Back Office loads one CRM file per disbursement, in one fixed format. Two ways to get it:

- **Upload a prepared file (default):** the Back Office prepares the CRM file in Excel and uploads it, as today. This is the default because fiduciary reports do not carry the CRM Campaign Code; the Back Office adds it while preparing the file.
- **Download a pre-filled file (optional helper):** the CRM builds an Excel file in the CRM file format from the report attached in Step 1, using the platform's Column Map. The Back Office downloads it, adds the CRM Campaign Code and the Donor Code, then loads it with Upload a prepared file.

**CRM file columns** (one row per transaction; a match-only row has Donation Amount 0)

| # | Column | Required | Rules |
| --- | --- | --- | --- |
| 1 | Company / Corporate Name | If a match or employee gift | Must resolve to a Corporate Company (name or alias) |
| 2 | Corporate Donor Code | If Match Amount > 0 | Filled from the Corporate Company; the match is credited here |
| 3 | Donor First Name | Yes | "Not shared by donor" allowed |
| 4 | Donor Last Name | Yes | "Not shared by donor" allowed |
| 5 | Donor Full Name | Auto | First + space + Last; blank parts left out |
| 6 | Donor Email | No | "Not shared by donor" allowed |
| 7 | Donor Code | No | Filled by the Back Office where known and checked against the Donor master; rows left blank are matched by the donor matching rules |
| 8–12 | Donor Address, City, State, Zip, Country | No | "Not shared by donor" is never stored |
| 13 | Donor Comments | No | Designation, dedication or comment from the platform |
| 14 | CRM Campaign Code | Yes | Must exist in the Campaign master; carries tele-calling and gala details |
| 15 | Transaction ID | Yes | Unique per platform; a repeat is blocked (already processed) |
| 16 | Transaction Date | Yes | Date of the donor's gift, not the disbursement |
| 17 | Donation Amount | Yes | 0 or more, 2 decimals |
| 18 | Match Amount | Yes | 0 or more, 2 decimals |
| 19 | Cause Support Fee | Yes | 0 or more |
| 20 | Merchant Fee | Yes | 0 or more |
| 21 | Check Fee | Yes | 0 or more; deducted in the tally |

**Where each platform's report supplies the columns** (column names only, checked against sample reports)

| CRM column | Benevity | YourCause (company sheets) | CyberGrants (donation sheets) | Fidelity Charitable | Chariot |
| --- | --- | --- | --- | --- | --- |
| Company | Company Name | Company Name | Company Name | — (DAF) | Company |
| Donor names | Donor First / Last Name | Donor First / Last Name; on match rows, Match Donor First / Last Name | Donor First / Last Name | Primary Name or Addressee Name (split by Back Office) | Donor First / Last Name |
| Donor Email | Donor Email | Donor Email Address / Match Donor Email Address | Donor Email Address | — | Donor Email |
| Address | Donor Address, City, State / Province, Zip, Country | Donor Address … Postal Code, Country | Donor Address … ZIP, Country | Acknowledgement Address Line 1–3, City, State, ZipCode, Country | Donor Address Line 1–2, City, State, Zip |
| Comments | Donor Comment | Designation, Dedication | Donation Designation | Special Purpose | Notes / message column |
| Campaign hint | Corporate / Peer Campaign | QBO Class column on payment sheet | Program Name, Proposal Type | Special Purpose | DAF Program |
| Transaction ID | Transaction ID | Transaction Id | CyberGrants Donation ID | Grant Id | Donation ID |
| Transaction Date | Donation Date | Donation Date | Donation Start Date | Effective Date | Created On |
| Donation Amount | Donation Amount | Transaction Amount where Transaction Type starts "Individual" | Donation Amount | Grant Amount | Individual Gift Amount |
| Match Amount | Match Amount | Transaction Amount where Transaction Type starts "Employer Match" | Match Amount | 0 | Corporate Match Amount |
| Cause Support Fee | Cause Support Fee | Fee Amount | Processing Fee | 0 | Platform Fees |
| Merchant Fee | Merchant Fee; Check Fee to the Check Fee column | Disbursement Fee Amount | Merchant Fee | 0 | 0 |
| Disbursement link | Disbursement ID | Processor Payment Identifier = Payment Number | Payment Number | ACH Group Id | Deposit ID |

YourCause and CyberGrants send a payment summary sheet plus one detail sheet per company or donation. The CRM reads every detail sheet whose payment number equals this disbursement's ID and ignores the summary sheet.

## Step 3 — Tally against the Sent Amount

No donation is created unless the CRM file tallies with the Sent Amount entered in Step 1.

Σ Donation + Σ Match − Σ Cause Support Fee − Σ Merchant Fee − Σ Check Fee = Sent Amount

- The CRM shows the five totals, the calculated net, the Sent Amount and the difference.
- Difference 0.00 → status File Tallied; the Back Office can go on to donor matching.
- Difference under $1.00 (round-off or cents) → status Awaiting Approval. The Accountant approves it with a reason (required) or sends it back; user, time, amount and reason are logged, and the difference posts to a rounding line in QBO. Difference of $1.00 or more → status Tally Failed. Nothing is processed. The Back Office fixes the file (a missing row, a wrong fee) and uploads it again; each upload is kept as a version.
- Gross amounts are stored on each donation; the fees are stored per row so QBO can post them as expenses (see Step 7).

## Step 4 — Match each row to a donor

A Donor Code given in the uploaded file is used as it is, once the CRM confirms it exists. The rules below run, in this order, on every row left blank. The first rule that applies decides. Text comparisons ignore case, extra spaces and punctuation.

| # | When | Then | Result |
| --- | --- | --- | --- |
| 1 | First Name AND Last Name are "Not shared by donor" | Donor Code = Anonymous donor US-2009-000777 (setting, editable by Admin) | Auto-matched |
| 2 | Email is given | Look it up in the Donor master's primary AND secondary emails | One donor → Auto-matched. More than one → Manual identification |
| 3 | Email is "Not shared by donor" or blank, or the email found no donor | Search the Donor master by Full Name + Zip | Always goes to Manual identification, with the matches as suggestions |
| 4 | Any address field says "Not shared by donor" | That field is never written to the Donor master; the master keeps the address it has | — |

**Manual identification queue** (Back Office): shows each row with its suggestions (donor code, name, city, zip, last gift). Actions: Link to this donor · Search another donor · Create new donor (from the row's details) · Use Anonymous. The disbursement cannot move on while any row is unmatched.

When a row is linked by name and the platform gave an email the donor master doesn't have, it is added as a secondary email, so next month rule 2 finds the donor.

The matching company in column 1 is resolved the same way, through the Corporate Company master and its aliases. An unknown company name stops the row until the Back Office maps it or adds the company.

## Step 5 — Create donations, matches, pledge knock-off and tele-calling credit

The Back Office clicks **Create Donations** once every row is matched. For each row:

1. **Donor gift:** if Donation Amount > 0, one donation to the donor's code, with cause CCF, the row's campaign, transaction ID and date, payment method and bank from the disbursement.
2. **Matching gift:** if Match Amount > 0, a separate donation to the Corporate Donor Code, never to the employee. It links to the donor gift it matches.
3. **Relationship:** on the employee's donor record, the Companies tab gets (or updates) the link to the company, and a matching line is logged: company, amount matched, date of the donation matched, campaign. The company's record shows the same line from its side.
4. **Pledges:** if the donor, or the company, has an open pledge (for example a gala pledge or a company matching pledge), the CRM suggests it. The Back Office confirms; the amount is knocked off the pledge exactly as in the Check Deposit spec (Partly Paid, Fulfilled, split across pledges allowed).
5. **Tele-calling credit:** if the CRM Campaign Code is a tele-calling campaign, the CRM looks for the donor on that campaign's call list.
    - Credited only if the donor is on the list AND the date of the first call by that tele-caller or agency is on or before the Transaction Date.
    - Otherwise no credit, and the row shows the reason ("not on call list" or "first call after gift").
    - Anonymous donor rows are never credited.

Each disbursement gets one batch number. Every donation keeps its platform, grantor, disbursement ID and transaction ID, so the platform report can always be traced back.

## Step 6 — Thank-you and receipts

| Platform type | Tax receipt | Thank-you |
| --- | --- | --- |
| Fiduciary (Benevity, YourCause, CyberGrants, Fidelity Charitable, Chariot, Bright Funds, other DAFs) | Never from CRY America: the fiduciary sends it | Thank-you email or letter only, with no amount-as-receipt wording |
| Fidelity Marketplace (through Stripe) | CRY America sends it | Receipt and thank-you, as for website gifts |

- No thank-you to the Anonymous donor, or where neither email nor postal address is known.
- Matching companies get no receipt and no thank-you from CRY America; the fiduciary sends any receipt.
- DAF gifts (Fidelity Charitable, Chariot, other DAFs): the gift is credited to the person behind the fund. The fund's name is stored on the donation, and the thank-you mentions it, for example "Thank you for your grant of $500 from the Nair Family Giving Fund".

## Step 7 — Bank received date and QBO posting

- The Accountant enters the Received Date in CRY America Bank A/c from the bank statement. It must be on or after the Bank Transfer Date.
- The Accountant then posts the disbursement to QBO after checking: one deposit to the received bank for the Sent Amount, income lines by QBO Class (from the campaign) and QBO Account (from the Platform Posting Rule, not the cause), and the fee totals as expense lines, so the deposit equals the money received.
- QBO returns the voucher ID; status becomes Posted to QBO and the disbursement is locked.

## Statuses, permissions, data and privacy

**Disbursement statuses** (set only by the server):

| Status | Set when | Next action by |
| --- | --- | --- |
| Draft | Step 1 saved | Accountant or Back Office |
| Awaiting CRM File | Step 1 complete | Back Office |
| Awaiting Approval | File net differs from Sent Amount by less than $1.00 | Accountant (approve with a reason, or send back) |
| Tally Failed | File net differs from Sent Amount by $1.00 or more | Back Office (fix and re-upload) |
| Matching Donors | File tallied; some rows need manual identification | Back Office |
| Ready to Create | Every row matched | Back Office |
| Donations Created | Create Donations done | Accountant (Received Date) |
| Bank Received | Received Date saved | Accountant (QBO posting) |
| Posted to QBO | QBO voucher ID returned | None |

**Permissions** (Google sign-in, Catalyst roles):

| Role | Step 1 | Steps 2–5 | Received Date and QBO | Masters |
| --- | --- | --- | --- | --- |
| Accountant | Create, edit | View (approves tally differences under $1.00) | Edit, post | View; adds Platform Posting Rules |
| Back Office | Create, edit (not Received Date) | Edit | View | Edit Corporate Company and aliases |
| Admin | All | All | Reopen | All |
| Fundraiser, Tele-caller | No access | No access | No access | No access; they see only their credited gifts in their own reports |

**Data Store tables:** `Platform`, `Grantor`, `PlatformColumnMap`, `PlatformPostingRule`, `CorporateCompany`, `CompanyAlias`, `Disbursement`, `DisbursementFile` (each upload, versioned), `DisbursementRow` (the CRM file rows, with match status and reason), `MatchingLog` (the relationship lines), plus the existing `Donation`, `Pledge` and `TeleCallCredit` tables.

**Donor data protection:** platform reports hold donor names, emails and home addresses.

- Uploaded reports go to Catalyst Stratus, encrypted, readable only by the Accountant, Back Office and Admin roles.
- Reports are deleted from Stratus 90 days after Posted to QBO; the CRM keeps only the rows it imported.
- Reports are never emailed onward, never exported in bulk except by Admin, and never used for anything beyond processing these gifts.
- Demo and test environments use dummy data only. No real platform report is stored in this repository.

## Points to confirm before build

1. **Platform checks:** when a platform pays by check (CyberGrants does), enter the check in the Check Deposit form and link it here, as written, or enter it only here?
2. **Email found but name differs** (for example a shared family email): auto-match, or send to manual identification?
3. **Name + Zip finds exactly one donor:** keep it manual, as written, or auto-match?
4. **Tele-calling window:** besides first call on or before the gift, does the 3-month credit window from the fundraising discussion apply here too?
5. **Non-USD grantors** (UK Online Giving Foundation): record the original amount and rate, or USD only?
6. **Bright Funds and other platforms:** no samples yet; their column maps are set up when the first report arrives.
7. **Chart of Accounts mapping (Michelle):** the QBO account for each gift type in the Platform Posting Rule table, including the account for donor gifts under CCF, and whether any platform needs its own rule.
