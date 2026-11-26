---
name: quote-follow-up
description: Set up follow-ups on quotes a small business has sent, using Outlook, a SharePoint list and Power Automate, and write the follow-up wording. Use when quotes go quiet.
---

# Follow up on every quote

Help a small business stop losing quotes to silence. There are two versions. Start with the simple one unless they ask for the automatic one.

## Ask first

1. How do quotes go out today (an email from Outlook, a PDF from estimating software, an ERP)?
2. Roughly how many a week?
3. Do they have Microsoft 365 Business Basic, Standard or Premium? Those include SharePoint and Power Automate. If they don't know the plan, whoever pays the Microsoft bill can see it under Billing in the admin centre.
4. What time zone are they in?
5. How long is a quote valid?
6. What would they say on a first, second and last follow-up? Get their words; do not write in a sales voice.

If answers are missing, give the simple version now and ask only for what is missing.

## Simple version (10 minutes, no setup)

When a quote is sent from Outlook, flag the sent email with a reminder three business days out, or put a calendar reminder on that day if flags with dates are not available in their Outlook. When it fires, reply on the same thread. Give them the first follow-up message, ready to paste.

## Automatic version (about an hour)

Be straight about two things before starting:

- Someone has to add a row for every quote sent. Agree who and when. Above about 20 quotes a week, point to "When this is not enough".
- The follow-ups go out as new emails from the owner's mailbox, not as replies on the original thread. The built-in send action cannot reply on a thread. Put the quote number in the subject so the customer can match it.

### 1. The list

A SharePoint list named `Quotes`. Create the columns with these exact names and no spaces. A column renamed later keeps its first name underneath, and the flow needs that one.

- `Title` (already there): the quote number or job name
- `Customer` (single line of text)
- `Email` (single line of text)
- `Amount` (currency)
- `DateSent` (date and time, with "Include time" set to No)
- `Status` (choice: Open, Won, Lost, Paused, No reply; default Open)
- `FollowUpsSent` (number, default 0)

### 2. The flow

A scheduled cloud flow.

- **Trigger (Recurrence):** Frequency Week, Interval 1, their time zone, on Monday to Friday, at one morning hour.
- **Get items** from `Quotes`: Filter Query `Status eq 'Open'`, Top Count `5000`. Without Top Count only the first 100 rows come back.
- **Apply to each** over the items (the newer designer calls it "For each"). Inside it:
  - A Compose named `DaysSince`:
    `div(sub(ticks(startOfDay(convertFromUtc(utcNow(),'<Windows time zone name>'))),ticks(item()?['DateSent'])),864000000000)`
  - A Compose named `Next`, which picks the message that is due:
    `if(and(greaterOrEquals(outputs('DaysSince'),14),equals(int(item()?['FollowUpsSent']),2)),3,if(and(greaterOrEquals(outputs('DaysSince'),7),equals(int(item()?['FollowUpsSent']),1)),2,if(and(greaterOrEquals(outputs('DaysSince'),3),equals(int(item()?['FollowUpsSent']),0)),1,0)))`
  - A **Switch** on the output of `Next`, with cases 1, 2 and 3 and an empty default. In each case:
    - **Send an email (V2)**: To is the `Email` column, Subject includes `Title`, Body is that case's message.
    - **Update item**: add 1 to `FollowUpsSent`. In case 3, also set `Status` to `No reply` so finished quotes leave the list of open ones.

Why it is built this way: never send on an exact day count. A quote sent on a Wednesday reaches day 3 on a Saturday, and a weekday-only flow would skip it for good. "At least 3 days and none sent yet" catches it on Monday, and survives a missed run or a holiday.

Use `item()` inside the loop, not the loop's name; the name differs between designers. Fill in their real time zone name, such as `Central Standard Time`. A row with a blank `DateSent` will make that run fail, so say so.

These expressions are the tested shape, but you have not run them in their tenant. Say that, and make the dry run below the proof.

### 3. Stopping

The flow cannot see a customer's reply. Tell them to change `Status` to Won, Lost, or Paused the moment a customer answers or asks to be left alone. Any status other than Open stops the emails.

### 4. The dry run

Add a Compose named `TestRecipient` at the top holding the owner's own address, and use it in the To field of all three send steps. Run it for a week and read what arrives. Then replace it with the `Email` column in each of the three steps, and check all three.

## Messages

Write three, each shorter than the last, in their voice:

- First (3 days or more): check in, offer to answer questions.
- Second (7 days or more): ask whether anything should change in the quote.
- Last (14 days or more): say this is the last note and the quote stays open until the date from question 5.

## Do not

- Do not send more than three follow-ups.
- Do not describe the emails as replies on the original thread.
- Do not claim a win-rate improvement. Suggest they count how many quotes got a second touch last month and compare in 60 days.

## When this is not enough

If quotes are created in an ERP or estimating tool, a second list kept by hand will drift. The right fix reads quotes from that system directly. Say so.
