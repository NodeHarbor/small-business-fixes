---
name: quote-follow-up
description: Set up automatic follow-ups on quotes a small business has sent, using Outlook, a SharePoint list and Power Automate. Use when someone says quotes go quiet, wants reminders to chase quotes, or asks for a quote follow-up flow or follow-up email wording.
---

# Follow up on every quote

Help a small business stop losing quotes to silence. There are two versions. Start with the simple one unless they ask for the automatic one.

## Ask first

1. How do quotes go out today (an email from Outlook, a PDF from estimating software, an ERP)?
2. Roughly how many a week?
3. Do they have Microsoft 365 with SharePoint and Power Automate? If unsure, a Business Basic, Standard or Premium plan includes both.
4. What would they say on a first, second and last follow-up? Get their words; do not write in a sales voice.

## Simple version (10 minutes, no setup)

When a quote is sent from Outlook, flag the sent email with a reminder three business days out. When it fires, reply on the same thread. Give them the first follow-up message, ready to paste.

## Automatic version (about an hour)

Walk them through building it. Give exact names so the flow works first time.

1. **The list.** A SharePoint list named `Quotes` with these columns:
   - `Customer` (single line of text)
   - `Email` (single line of text)
   - `Amount` (currency)
   - `DateSent` (date only)
   - `Status` (choice: Open, Won, Lost; default Open)
2. **The flow.** A scheduled cloud flow that runs every weekday morning:
   - *Get items* from `Quotes` with the filter `Status eq 'Open'`.
   - *Apply to each* item: work out the days since `DateSent`.
   - *Switch* on that number: 3, 7 and 14 each send a different message; anything else does nothing.
   - *Send an email (V2)* from the owner's own mailbox, to the `Email` column, replying with the right message.
3. **The stop.** Changing `Status` to Won or Lost removes the quote from the filter, so the emails stop.
4. **The dry run.** For the first week, have the flow send the drafts to the owner instead of the customer. Read them. Then switch the recipient.

Write out the expression for days since sent and the filter query in full. If their tenant's connector names differ from yours, tell them what to search for in the action picker rather than assuming.

## Messages

Write three, each shorter than the last, in their voice:

- Day 3: check in, offer to answer questions.
- Day 7: ask whether anything should change in the quote.
- Day 14: say this is the last note and the quote stays open until a date.

## Do not

- Do not send more than three follow-ups.
- Do not follow up on quotes marked Won or Lost, or on customers they asked to leave out.
- Do not claim a win-rate improvement. Suggest they count how many quotes got a second touch last month and compare in 60 days.

## When this is not enough

If quotes are created in an ERP or estimating tool, a second list kept by hand will drift. The right fix reads quotes from that system directly. Say so.
