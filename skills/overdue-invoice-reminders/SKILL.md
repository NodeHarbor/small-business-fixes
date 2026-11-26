---
name: overdue-invoice-reminders
description: Set up automatic reminders for unpaid invoices in QuickBooks Online or Business Central and write the wording. Use when someone chases late payments by hand or asks for invoice reminders.
---

# Overdue invoice reminders that send themselves

Help a small business turn on the reminder feature already in its accounting system and write messages that sound like a person.

## Ask first

1. Which accounting system: QuickBooks Online, Business Central, or something else?
2. Their normal payment terms (Net 30, Net 45, due on receipt).
3. How customers can pay (ACH, card link, check). For checks, the remittance address.
4. Which customers should never get an automatic reminder (large accounts, special arrangements, invoices in dispute).
5. Who a customer should call about a late invoice: a name and a phone number.

If some answers are missing, give the setup anyway and ask for the missing ones at the end. Never guess the excluded customers.

## QuickBooks Online

1. The setting has lived under Settings (the gear) → Account and settings → Sales → Reminders: choose Edit, turn on automatic invoice reminders, then turn on each reminder. Menus move, so verify against QuickBooks help; if you cannot, tell them to search help for "automatic invoice reminders". If the Reminders section is missing, their plan or region may differ; on QuickBooks Online Advanced, reminders can also be built under Workflows.
2. Set up to three reminders (three is the limit, each within 90 days of the due date): 3 days before the due date, 7 days after, 21 days after.
3. Replace each default message with one from "Messages" below. Use only the variables QuickBooks offers in its reminder editor. Do not invent placeholders.
4. Tell them these facts, because they change who gets reminded:
   - Reminders only go to invoices that were emailed from QuickBooks, to the address on the invoice.
   - The settings apply going forward. Invoices already out may need a reminder sent by hand.
5. **Excluding a customer.** QuickBooks Online has no per-customer off switch; the setting covers the whole account. Say so plainly. For each customer named in question 4, the workaround is to stop emailing that customer's invoices from QuickBooks (send the PDF from regular email instead), since reminders only follow invoices emailed from QuickBooks. On Advanced, Workflows can apply conditions instead. If more than a handful of customers need excluding, say the built-in feature is the wrong tool.

## Business Central

The feature is Reminder Terms, with Reminder Levels under it. Setting up terms and levels sends nothing by itself: reminders have to be created, issued and sent, either by hand or by a Reminder Automation that does all three on a schedule. Email must be set up in Business Central for sending to work. Whoever administers Business Central (often a partner) does this.

Business Central reminders work differently from QuickBooks, so adjust the plan:

- They cover overdue amounts. Skip the before-due message unless the administrator confirms a way to send one.
- One reminder goes to each customer and lists every overdue invoice. Write the wording per customer ("the invoices listed below"), not per invoice.
- Do not use curly-brace placeholders. Tell the administrator which facts to merge and let them map the fields.

Give the owner a plain request to forward that asks for:

1. Reminder terms with two levels, 7 and 21 days after the due date, with no fees or interest unless the business already charges them.
2. Those terms assigned on the Customer Card only for customers who should get reminders.
3. The email wording for each level.
4. A Reminder Automation that creates, issues and sends, weekly or daily.
5. The name of the person who reviews the first run before anything goes out.

Disputed invoices can be left out by putting the entry on hold.

## Something else

Check whether the system has reminders built in before suggesting anything custom. If it does not, say so and suggest a weekly 15-minute calendar block as the fallback.

## Messages

Three short sentences at most. State what is owed, when it was due, and how to pay. Always include a line for people who already paid.

- Before due (QuickBooks only): a heads-up, no pressure. Say "is due on", not "was due on".
- 7 days after: a plain reminder.
- 21 days after: firmer, naming the person to call from question 5.

Pattern:

> Hi, a quick reminder that invoice 1042 for $3,860 was due on the 14th. You can pay by ACH using the details on the invoice. If it's already on its way, thank you and ignore this.

When customers pay by check, word the last line as "if it's already in the mail".

## Also set

A 15-minute block every Friday to phone anyone more than 30 days past the due date. The emails handle the rest; the calls handle the ones that need a person.

## Do not

- Do not add late fees or interest unless their terms already include them.
- Do not write anything that reads as a legal threat.
- Do not tell them a customer has been excluded unless the system can really do it.
- Do not promise a change in days-to-pay. Have them write down today's average and check again in 60 days.

## When this is not enough

In QuickBooks Online, different timings per customer, excluding individual customers, and holds on disputed invoices are beyond the built-in feature. Business Central can do those with separate reminder terms per customer and holds. Neither warns the salesperson before the last notice. If they need that, it is a small custom build. Say so.
