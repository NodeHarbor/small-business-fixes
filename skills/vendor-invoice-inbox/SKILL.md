---
name: vendor-invoice-inbox
description: Set up one shared mailbox for vendor invoices in Microsoft 365 and a Power Automate flow that saves each attachment to SharePoint. Use when invoices arrive in several people's inboxes.
---

# One front door for vendor invoices

Help a small business get every vendor invoice arriving at one address and landing in one folder. This is groundwork: nothing reads or posts the invoices yet. It only makes sure none are lost.

## Ask first

1. Is their email hosted in Microsoft 365 (Exchange Online)? See "If email is not on Microsoft 365" below before going further.
2. Who is the Microsoft 365 admin?
3. Who handles payables (two or three names)? If more people receive invoices today, the others simply forward strays to the new address.
4. What address do they want? Suggest `ap@` or `invoices@` their domain.
5. Which SharePoint site should hold the files, and what time zone are they in?

If answers are missing, give the steps with placeholders and ask only for what is missing.

## If email is not on Microsoft 365

A shared mailbox only receives mail if their domain's email runs on Microsoft 365. If email is on Google Workspace or elsewhere, say this skill does not apply as written and give the two workable routes:

- Use the email system's own shared inbox (in Google Workspace, a collaborative inbox or group) and stop there, or
- If they also have a Microsoft 365 plan that includes Exchange, forward that address to a shared mailbox on their `onmicrosoft.com` address and build the flow there. Forwarding between two systems the company owns is not sending invoices outside the company.

## Steps to walk through

1. **Create the shared mailbox.** Microsoft 365 admin center → Teams & groups → Shared mailboxes → Add a shared mailbox (choose "Show all" if the menu is hidden). No licence is needed for the mailbox itself up to 50 GB. Each member needs their own licensed mailbox, and the plan has to include Exchange. Leave sign-in to the shared mailbox blocked.
2. **Add members.** Add the payables people one by one, not through a group. It appears in Outlook after they restart it; in Outlook on the web they add it by hand.
3. **Create the library.** A document library named `Vendor Invoices`. Invoices carry bank details, so do not put it on a company-wide site. If no suitable site exists, create a team site limited to the payables people.
4. **Build the flow.** In Power Automate, an automated cloud flow, built while signed in as one of the mailbox members. New mailbox permissions can take a couple of hours to reach Power Automate; an error saying the mailbox was not found usually means wait.
   - Trigger: *When a new email arrives in a shared mailbox (V2)*, with the new address. Under advanced options set *Only with Attachments* to Yes and *Include Attachments* to Yes. Both default to No, and leaving the second one off makes the save step fail.
   - *Apply to each* attachment (the newer designer calls it "For each").
   - Condition: *Is Inline* is false, AND the attachment name ends with `.pdf`. The inline test is what keeps logos and signature images out; the extension test alone does not once image types are allowed. Add `.png`, `.jpg`, `.tif` as extra "or" rows only if vendors send scans. The ends-with check ignores upper and lower case.
   - *Create file* (SharePoint): Site Address, Folder Path `/Vendor Invoices`, File Content from the attachment, and this File Name:
     `concat(formatDateTime(convertTimeZone(triggerOutputs()?['body/receivedDateTime'],'UTC','<Windows time zone name>'),'yyyy-MM-dd_HHmmss'),'_',substring(guid(),0,8),'_',replace(replace(item()?['name'],':','-'),'/','-'))`
   The date keeps files in order, the short random part stops two files with the same name overwriting each other, and the replacements remove characters SharePoint rejects. Use `item()` inside the loop, not the loop's name. Fill in their real time zone name, such as `Central Standard Time`.
   - Add a second payables person as co-owner so the flow survives someone leaving, and turn on failure emails for the owner.
   You have not run this in their tenant. Say so, and make the test below the proof.
5. **Test before telling anyone.** From an outside account send: one PDF; two PDFs with the same name in one email; an email with only a signature logo; and a file ending `.PDF` in capitals. Confirm the right files appear in the library within a few minutes and the logo does not.
6. **Tell the vendors.** Set the start date at least a week after the test passes. Draft the notice below. List where else to change the address: the PO template, email signatures, vendor portal profiles. Keep the old addresses working and have people forward strays.

## What the flow will not catch

Invoices sent as a link, pasted into the email body, inside a zip file, attached as a forwarded email, in messages over the size limit (about 50 MB), or in encrypted or digitally signed mail. Someone still has to look at the mailbox. For the first month, compare the mailbox against the library once a week.

## Vendor notice

> Starting {date}, please send all invoices to {address}. Invoices sent to individual staff may be delayed. Nothing else about how we pay you is changing.

## Do not

- Do not have the flow delete or move the emails. The mailbox is the backup.
- Do not auto-forward invoices to anyone outside the company.
- Do not describe this as invoice automation. It is the step before that.

## When this is not enough

Once invoices land in one place, the next step is reading them and matching them to purchase orders. That is a build, not a setting. Say so.
