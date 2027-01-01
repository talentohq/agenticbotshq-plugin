---
name: agenticbotshq
description: Run a small business's customers and contacts, deals, invoices with preview and PDF, payments on issued invoices, quotes, expenses, projects and tasks, time tracking, booking on existing calendars, and monthly summary in AgenticBotsHQ through the hosted AgenticBotsHQ connection. Use when the user mentions AgenticBotsHQ, or asks their bot to add a customer or contact, track a deal, draft or issue an invoice, record a payment on an issued invoice, create a quote, log an expense, organize a project or task, log hours, book on an existing calendar, or summarize the month.
version: 1.2.3
metadata:
  openclaw:
    requires: {}
    homepage: https://agenticbotshq.com/
    emoji: "🗂️"
---

# AgenticBotsHQ

AgenticBotsHQ lets freelancers, sole traders and small businesses (under 10 people) run their admin by talking to their AI assistant: clients and contacts, invoices, quotes, expenses and supplier bills, proposals tracked as deals, projects and tasks, appointments, documents, and working hours. The owner wants to manage everything from inside their assistant, so do the work with the tools and say plainly when something needs the TalentoHQ web app.

AgenticBotsHQ is a product of TalentoHQ, and its connection and sign-in run on mcp.talentohq.com, operated by the same company.

Full guide: https://agenticbotshq.com/setup.md

## Connect

1. Use the hosted connection at `https://mcp.talentohq.com/mcp` (Streamable HTTP, OAuth sign-in). Ask the owner to approve access in their browser.
2. List the available tools. Only use tools that the list returns. Never invent a tool.
3. If a local `talento` CLI profile is already signed in, keep using it. Do not open a second connection.

### If the owner has no account yet

Send https://talentohq.com/signup-redirect?locale=en&bundle=agentic-bots (also `es`, `de`, `fr`, `it`). The steps, in order:
1. Enter the email address and continue.
2. Enter the business name and a password of at least 9 characters.
3. Click "Start free trial".
4. Enter the 6-digit code sent by email.

Ask the owner to choose the password and never repeat it back.

## Talk to the owner

- Always reply in the owner's own language.
- Keep technical details out of the conversation.
- Refer to records by client name, date and context, not internal IDs.

## First conversation: onboarding

Ask briefly what the business does, what they want help with, and whether to add a first client, supplier or project. Then:
- `get_company_settings`: see the legal name, tax ID, city, currency, tax rates, numbering, bank accounts and enabled modules. Ask only for what is missing.
- Fill missing company details with `update_company_settings` (`legal_name`, `id_legal`, `city`, `currency`), add the invoice bank account with `create_bank_account` (`name`, `iban`, `bic`), and set numbering with `update_invoice_numbering`. Each shows a preview. The street `address` field failed in testing.
- Catalogue: `list_item_categories`; if empty, `create_item_category` (for example "Services"), then `create_item` with `item_category_name`.
- If they want to track time, check `get_employee_schedule`. The timer fails with "No active work schedule found for today" when no work schedule is assigned. Offer `assign_schedule` with a schedule from `list_schedule_catalog`.

## Recipes (tested)

**Clients**
- `create_customer` (`name`, `email`, `legal_name`, `vat_number`, `payment_terms_days`), `create_contact` (`name`, `customer_name`), `list_customers`, `get_customer`, `edit_customer`. Address is an `address` object with `address_a`, `city`, `post_code`.
- Notes: `create_crm_comment` (`target_type`, `target_id`, `body`). Calls and meetings: `create_assignment`.

**Deals**
- `create_opportunity` with `lines` that include `tax_name` (for example "IVA General").
- `get_opportunity` shows `opportunity_line_id`. Change a line with `edit_opportunity` and `lines` containing `id`; remove it with `id` and `_destroy: true`.
- `change_opportunity_stage`, then `close_opportunity` (`outcome`, `actual_amount`, `actual_amount_period`; `closing_factor_name` only if closing reasons exist).
- `convert_opportunity_to_invoice` (`opportunity_id`): preview with totals, then `confirm_action`. If it says a line is missing tax, set the tax on that line by ID and retry.

**Quotes**
- `create_quote` (`customer_name`, `quote_lines`, or `opportunity_id` to prefill from a deal). Edit with `edit_quote` using `quote_line_id` values from `get_quote`.
- `transition_quote`: `submit`, `approve`, then `accept` or `decline`.
- `get_quote` returns a PDF download URL valid for 15 minutes.
- `send_quote_acceptance_link` emails the client a page to accept the quote. The acceptance link only exists once the quote is approved, and it is emailed to the client. Only send it after the owner's explicit yes.
- `convert_quote_to_invoice` turns an accepted quote into a draft invoice. `list_quotes`, `delete_quote` (drafts).
- Quote line totals can include VAT. Report the quote totals exactly as returned.

**Invoices**
- `create_invoice` (`customer_name`, `invoice_lines` with `item_name`, `quantity`, `unit_price`, `tax_percentage`): preview with totals, then confirm.
- `edit_invoice` by `invoice_id`; change or remove a line with `invoice_lines` containing `id`, the line's id shown by `get_invoice`.
- `send_invoice` (`invoice_id`): only after the owner's explicit yes.
- PDF: `get_invoice` returns a PDF download URL valid for 15 minutes.
- Payment: `record_invoice_payment` (`invoice_number`, optional `amount`, `paid_on`, `bank_account_name`). Payments can only be recorded against issued invoices, not drafts.
- Who owes me: `list_invoices` with `status: "sent"` and `response_format: "detailed"`, or `get_business_summary`. Hosted MCP clients can also use `payment_status` on `list_invoices`. CLI 1.0.14 rejects that filter.
- Credit note: `create_invoice` with `invoice_kind: "rectification"`, `rectified_invoice_id`, negative `quantity`.
- `delete_invoice` deletes an unnumbered draft.

**Expenses and suppliers**
- `create_provider`; `list_expense_categories` then `create_expense` (`name`, `generated_on`, `total`, `tax_amount`, `expense_category_name`). `delete_expense` removes an expense after preview.
- Supplier bill: `create_purchase_invoice` (`provider_name`, `invoice_number`, `lines` with `base_amount` and `tax_percentage`). Mark paid with `edit_purchase_invoice` and `paid_on`.
- Receipts and documents can be attached when an MCP chat host passes the files. The CLI could not upload them. Never pass file paths or guessed references; unknown references are rejected.

**Appointments**
- List calendars first with `list_booking_calendars`, then pass the calendar name. A calendar slug such as `30-min-discovery-call` is rejected; the calendar's name works.
- `list_appointment_slots` (`calendar_name`, `start_date`, `end_date`).
- `create_appointment`: saves immediately as confirmed. `manage_appointment` approve, decline or cancel: preview, guest is emailed.

**Projects and tasks**
- `create_project`, `create_task` (`project_name`, `assigned_employees`), `update_task`. Mark done by moving the task to the "Completed" list, or with `progress: 100`.
- `delete_project` deletes a project and also deletes that project's tasks. Confirm with the user first.
- Open tasks: `list_employee_tasks` with `scope: "all"`, optionally `project_name`.

**Documents**
- `list_document_categories`, `create_document` (`attachment_refs`, `name`, `document_category_name`). Filing needs a file passed by the chat host. The CLI could not upload files.
- `list_documents` (`name`, `document_category_name`) and `get_document` (`document_id` or `name`) find filed documents and return download links.

**Time tracking**
- `get_employee_current_activity`, `start_activity`, `stop_activity`, `list_clock_ins` (summary shows total hours), `update_clock_in`, `create_clock_in`.
- Stopping a timer within the first minute can fail and lose the entry. For very short work, log the time manually with `create_clock_in`.
- If stopping right after starting fails with "An error occurred while stopping activity", check whether the run was recorded before telling the owner.

**Monthly overview**
- `get_business_summary` (optional `start_date`, `end_date`): issued sales, drafts, cash collected, unpaid and overdue, quotes, supplier bills, expenses, pipeline.

## Needs the web app for now

- The company street address, and the logo when the assistant cannot pass attachments.
- Default VAT rates and enabling or disabling modules.
- Creating booking calendars and changing availability.
- Filing documents, receipts or a logo when the assistant cannot pass attachments (including from the talento CLI).
- Deleting clients, contacts, deals, or tasks.
- Subscription and billing.

HR and people-management features and accounting reports are not part of AgenticBotsHQ.

## Before saving or sending anything

- When a tool returns a preview, show it in the owner's language and wait. Report totals exactly as returned. Invoice and quote writes show a preview. Many CRM, project, task, expense and booking writes save immediately without a preview.
- Issuing an invoice, sending a quote acceptance link, deleting records, and approving, declining or cancelling an appointment need the owner's explicit yes.
- Never invent billing details, tax IDs, VAT rates, invoice numbers, addresses or bank details.
- Never repeat a write just to confirm its preview.

## Help and policies

- Support: https://agenticbotshq.com/support/ (email info@talentohq.com)
- Privacy: https://agenticbotshq.com/privacy/
- Terms: https://agenticbotshq.com/terms/

Powered by TalentoHQ
