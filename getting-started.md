---
title: Getting started
---

The Delivery Notes module lets you create delivery notes for your clients: documents that list the goods or
items delivered, without prices, with space for the client to confirm receipt. You can create a delivery note on
its own or from an invoice, record who received the delivery and when, download a PDF with a sign-off section,
and share it with the client through a link.

## Requirements

None. The module doesn't send emails and has no scheduled tasks.

## Where to find it

| Who | Where | What |
|---|---|---|
| Team members | **Delivery Notes** (main menu) | Every delivery note, with search, filters and bulk delete. See **[Delivery notes list](/delivery-notes-list)**. |
| Team members | An invoice's page → edit menu | **Generate Delivery Note**, or **View Delivery Note** when one is linked. See **[Linking invoices](/linking-invoices)**. |
| Clients and anyone with the link | The delivery note's public link | The delivery note and its PDF, without logging in. See **[Sharing and PDF](/sharing-and-pdf)**. |

There is no client portal page and no settings page for delivery notes.

## How it works

1. **Create.** Create a delivery note for a client, or generate one from an invoice with the invoice's lines
   copied. See **[Creating delivery notes](/creating-delivery-notes)**.
2. **Edit.** Add or change the items delivered: description, quantity and unit. See
   **[Editing delivery notes](/editing-delivery-notes)**.
3. **Deliver.** Download the PDF and take it with the delivery. The client signs the sign-off section. See
   **[Sharing and PDF](/sharing-and-pdf)**.
4. **Record receipt.** Enter who received the delivery, the date, and any comments. See
   **[Receipt and sign-off](/receipt-and-sign-off)**.

## Key concepts

| Term | Meaning |
|---|---|
| **Delivery note** | A document listing the items delivered to a client. It shows quantities, not prices. |
| **Linked invoice** | The invoice a delivery note belongs to, shown as **Invoice ID**. Optional. |
| **Received By**, **Date Received** | Who accepted the delivery, and when. |
| **Public link** | A link that shows the delivery note without logging in. |

Delivery notes are numbered automatically, for example `DN000012`.

## Permissions

Access for team members is set per role in **Settings → User Roles**, under the role's module
permissions. The Delivery Notes module has four levels:

| Level | What the team member can do |
|---|---|
| `None` | No access. The **Delivery Notes** menu and the invoice menu items are hidden. |
| `View` | See all delivery notes, open them and download PDFs. On invoices, **View Delivery Note**. |
| `Manage` | Everything in `View`, plus create, edit, generate from invoices, link and unlink invoices, and delete. |
| `Admin` | The same as `Manage`. |

## Uninstalling

Uninstalling the module deletes all delivery notes. Their public links stop working. Invoices are not changed.

## What is not included

Delivery notes are not emailed from the CRM: share the link or the PDF yourself. There are no delivery
statuses, no partial deliveries tracked against an invoice, no electronic signatures and no client portal page.

## Next steps

- **[Creating delivery notes](/creating-delivery-notes)**: on their own or from an invoice.
- **[Editing delivery notes](/editing-delivery-notes)**: the items delivered.
- **[Receipt and sign-off](/receipt-and-sign-off)**: recording the delivery.
