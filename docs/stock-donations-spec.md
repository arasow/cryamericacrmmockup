# Stock Donations — Zoho Catalyst Developer Spec

CRY America Donor CRM · Dec 5, 2026 · all names and figures are dummy data

Screens: [S1 Accountant: stock gift, sale and bank receipt](../SD-Entry.dc.html) · [S2 Back office mapping, stock receipt, QBO](../SD-Mapping.dc.html)

A stock gift is recorded when the donor's form arrives, and credited only when the broker's sale proceeds reach CRY America's bank: shares × rate per share = amount donated.

## Flow and who does what

1. **Form arrives** (Accountant): the Gift of Stock Pledge Form comes by email, from the support mailbox or from the stock financial advisor at the brokerage. The Accountant opens a Stock Gift record and attaches the form. Status Form Received.
2. **Shares sold** (Accountant): the broker sells the shares and reports the sale. The Accountant enters each security sold: name, symbol, quantity and rate per share. The CRM totals quantity × rate. Status Shares Sold.
3. **Money in the bank** (Accountant): the Accountant enters the amount received and the date it reached CRY America's bank. Status Pending Back Office.
4. **Donor, campaign and pledge** (Back Office): the Back Office links the donor, picks the CRM Campaign, knocks off a gala pledge if the gift is against one, and clicks Create Donation. Status Donation Created.
5. **Stock receipt and QBO** (system, then Accountant): the CRM sends the stock receipt (its own template) and the thank-you. The Accountant posts to QBO. Status Posted to QBO.

The donor is credited only after step 3: no donation exists while the shares are unsold.

## Stage 1 — Accountant enters the stock gift and the sale

**From the donor's form**

| # | Field | Type | Required | Rules |
| --- | --- | --- | --- | --- |
| 1 | Form Received Date | Date | Yes | Not in the future |
| 2 | Received From | Dropdown: Support mailbox / Stock broker / Donor directly | Yes | |
| 3 | Donor Name (as on form) | Text | Yes | Individual, corporation or foundation; the Back Office links the Donor Code in Stage 2 |
| 4 | Donor State | Dropdown, US states | No | Helps the Back Office find the donor |
| 5 | Transfer Date | Date | Yes | Date the shares moved to CRY America's brokerage account |
| 6 | Donor's Broker | Text | No | Broker firm as on the form |
| 7 | Signatures complete | Check box | Yes | All account owners signed (joint accounts need two) |
| 8 | Stock Donation Form | File (PDF, JPG, PNG) | Yes | Up to 10 MB |

The donor's phone, email and street address on the form are not typed into this record. If the donor is new, the Back Office creates the donor record in Stage 2.

**Securities sold** (one line per security; most gifts have one)

| Column | Type | Required | Rules |
| --- | --- | --- | --- |
| Company / Security Name | Text, with lookup of names used before | Yes | e.g. "Example Large Cap ETF" |
| Stock Symbol | Text, upper case | Yes | 1–6 letters |
| Number of Shares (Qty) | Number, up to 4 decimals | Yes | Greater than 0; fractional shares allowed |
| Sale Date | Date | Yes | On or after the Transfer Date |
| Rate per Share (USD) | Currency, up to 4 decimals | Yes | Sale price from the broker's report |
| Line Amount | Currency, read-only | Auto | Qty × Rate, rounded to cents |

**Money received**

| Field | Type | Required | Rules |
| --- | --- | --- | --- |
| Amount Donated | Currency, read-only | Auto | Sum of Line Amounts |
| Broker Fees | Currency | No | Default 0 |
| Amount Received in Bank | Currency | Yes | Must equal Amount Donated − Broker Fees; a difference under $1.00 needs the Accountant's reason, $1.00 or more blocks saving |
| Bank Account | Dropdown, Bank master | Yes | Where the proceeds arrived |
| Bank Received Date | Date | Yes | On or after the latest Sale Date; not in the future |
| Broker Sale Report | File | Yes | The broker's sale confirmation or email |

**Buttons:** Save · Send to Back Office (enabled when the money-received fields are complete) · Cancel.

## Stage 2 — Back Office: donor, campaign and pledge

The Back Office sees Stage 1 read-only and fills:

| Field | Type | Required | Rules |
| --- | --- | --- | --- |
| Donor Code | Lookup, Donor master | Yes | Suggests matches on the form's name and state; "New donor" creates one from the form |
| CRM Campaign | Dropdown, Campaign master | Yes | Gala campaigns are common; carries the QBO Class |
| Cause | Dropdown, Cause master | Yes | Carries the QBO account |
| Against Pledge | Yes / No | Yes | Set to Yes when the donor has an open pledge |
| Pledge(s) | Lookup, one or more | If Against Pledge | Open pledges of this donor, e.g. a gala pledge; amount per pledge; works exactly as in the Check Deposit spec (Partly Paid, Fulfilled, split allowed) |

**Create Donation** (Back Office): one donation per pledge split (or one if not against a pledge), payment type Stock, amount = Amount Donated, gift date = Transfer Date, with the securities lines attached so the receipt can list them. Document number from the CRM running serial.

## Stage 3 — Stock receipt, thank-you and QBO

**Stock receipt** (separate template from cash receipts), sent by email or post once the donation is created. It follows CRY America's current Stock Donation Receipt, top to bottom (placeholders in braces):

1. Letterhead line: CRY America's address, phone, email and website; "Page 1 of 1".
2. Title: **Stock Donation Receipt**.
3. Donor name and postal address block, in capitals (from the Donor master).
4. "Dear {Donor Name}," and "Thank you for your generous contribution towards our {Campaign name}." with the receipt date.
5. Two standard thank-you paragraphs (children's education, health, protection; happy childhood).
6. "Received with thanks from {Donor Name}, sum of USD {Amount Donated}."
7. Federal ID No.
8. One sentence per security: "Received with thanks from {Donor Name}, {Qty} shares {Symbol} stock valued at {Line Amount} towards Donation on {Transfer Date, MM-DD-YYYY}."
9. The fixed line: "Please consult your advisor about how the tax rules apply to your contribution."
10. Signature: Executive Director's name and title (a setting, so it can change).
11. IRS Code Section 170(f)(8) statement that no goods or services were received.
12. 501(c)(3) deductibility note.
13. Footer: CRY America's mailing address and "Donorid: {Donor Code}".

Receipt number = the donation's document number (e.g. 2026-000412); the PDF file name is {Document number}-{Donor name}-Stock_Donations.pdf. Wording comes from the receipt template set up by Admin, not typed per gift.

**QBO posting** (Accountant, after checking): one deposit to the bank account for the Amount Received, income at Amount Donated under the campaign's QBO Class and the cause's account, and Broker Fees as an expense line. QBO returns the voucher ID; status Posted to QBO and the record locks.

## Statuses, permissions, data and privacy

| Status | Set when | Next action by |
| --- | --- | --- |
| Form Received | Stage 1 form fields saved | Accountant (sale details) |
| Shares Sold | At least one security line saved | Accountant (bank receipt) |
| Pending Back Office | Amount Received and Bank Received Date saved | Back Office |
| Donation Created | Create Donation | System (receipt), Accountant (QBO) |
| Posted to QBO | QBO voucher ID returned | None |
| Cancelled | Admin, e.g. the transfer never arrived | None |

| Role | Stage 1 | Stage 2 | QBO | Attachments |
| --- | --- | --- | --- | --- |
| Accountant | Create, edit | View | Post | View, upload |
| Back Office | View | Edit until donation created | View | View |
| Admin | Reopen, cancel | Reopen | Reopen | View |

**Data Store:** `StockGift` (form fields, totals, bank fields, status), `StockGiftLine` (security, symbol, qty, rate, sale date, line amount), `Security` (name and symbol lookup), plus `Donation` and `Pledge`.

**Privacy:** the donation form and broker report go to Catalyst Stratus, encrypted, readable only by the Accountant, Back Office and Admin roles. CRY America's own brokerage account number is never stored in the CRM or shown on screens or receipts. Demo and test data are dummy.

## Points to confirm before build

1. **Several securities in one gift:** list them in one receipt (as written) or one receipt per security?
2. **Amount on the receipt:** the form says the deduction equals the cash proceeds from the sale. IRS rules for gifts of publicly traded stock usually value them at fair market value on the transfer date. Confirm the wording with Michelle or the tax advisor.
3. **Broker fees:** is the amount donated Qty × Rate before fees (as written), or the net amount received?
4. **Gift date:** Transfer Date (as written), Sale Date or Bank Received Date?
5. **Mutual fund and non-brokerage gifts:** same screen, or handled outside the CRM?
6. **Employer matching of stock gifts:** the form invites donors to ask for a match; should a matching pledge be created when the donor says one is coming?
