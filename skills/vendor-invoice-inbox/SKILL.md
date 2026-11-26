---
name: vendor-invoice-inbox
description: Set up one shared mailbox for vendor invoices in Microsoft 365 and a Power Automate flow that saves every attachment to SharePoint. Use when invoices arrive in several people's inboxes, get lost or paid twice, or someone asks for an AP inbox or accounts payable mailbox.
---

# One front door for vendor invoices

Help a small business get every vendor invoice arriving at one address and landing in one folder. This is groundwork: nothing reads or posts the invoices yet. It only makes sure none are lost.

## Ask first

1. Do they have Microsoft 365, and who is the admin?
2. Who handles payables (two or three names)?
3. What address do they want? Suggest `ap@` or `invoices@` their domain.
4. Where should the files live? Suggest a SharePoint document library named `Vendor Invoices`.

## Steps to walk through

1. **Create the shared mailbox.** Microsoft 365 admin center → Teams & groups → Shared mailboxes → Add. A shared mailbox does not need a paid licence as long as it stays under the storage limit and nobody signs in to it directly.
2. **Add members.** The people from question 2. It shows up in their Outlook within about an hour.
3. **Create the library.** In SharePoint, a document library named `Vendor Invoices`.
4. **Build the flow.** In Power Automate, an automated cloud flow:
   - Trigger: *When a new email arrives in a shared mailbox (V2)*, pointed at the new address, with *Only with Attachments* set to Yes and *Include Attachments* set to Yes.
   - *Apply to each* attachment.
   - Condition: the attachment name ends in `.pdf` (add `.png`, `.jpg`, `.tif` if vendors send scans). This skips logos and signature images.
   - *Create file* in `Vendor Invoices`, named with the received date and the original file name so two files called `invoice.pdf` cannot overwrite each other.
5. **Tell the vendors.** Draft a short email announcing the new address. Also list where else to change it: the PO template, email signatures, the vendor portal profiles.
6. **Test.** Send a PDF to the address from an outside account and confirm it appears in the library within a few minutes.

Write the file-name expression out in full. If a connector or action name differs in their tenant, tell them what to search for.

## Vendor notice

> Starting {date}, please send all invoices to {address}. Invoices sent to individual staff may be delayed. Nothing else about how we pay you is changing.

## Do not

- Do not have the flow delete or move the emails. The mailbox is the backup.
- Do not auto-forward invoices outside the company.
- Do not describe this as invoice automation. It is the step before that.

## When this is not enough

Once invoices land in one place, the next step is reading them and matching them to purchase orders. That is a build, not a setting. Say so.
