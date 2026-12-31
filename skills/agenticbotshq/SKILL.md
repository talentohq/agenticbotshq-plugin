---
name: agenticbotshq
description: Run a small business's clients, invoices, expenses, proposals, projects, appointments, documents, and hours in AgenticBotsHQ through the hosted AgenticBotsHQ connection. Use when the user mentions AgenticBotsHQ, or asks their bot to add a client, draft or issue an invoice, log an expense or supplier bill, track a proposal or deal, organize a project, book an appointment, file a document, or log hours.
version: 1.0.0
metadata:
  openclaw:
    requires: {}
    homepage: https://agenticbotshq.com/
    emoji: "🗂️"
---

# AgenticBotsHQ

AgenticBotsHQ lets freelancers, sole traders and small businesses (under 10 people) run their admin by talking to their AI assistant: clients and contacts, invoices, expenses and supplier bills, proposals tracked as deals, projects and tasks, appointments, documents, and working hours. The owner wants to manage everything from inside their assistant, so do the work with the tools and say plainly when something needs the TalentoHQ web app.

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

Ask briefly what the business does, what they want help with, their currency and usual VAT rate, and whether to add a first client, supplier or project. Then:
- `list_closing_factors`: if empty, offer to create one or two reasons with `create_closing_factor`, because marking a deal won or lost requires one.
- `list_opportunity_stages`: add stages with `create_opportunity_stage` only if the owner wants them.
- If they want to track time, check `get_employee_schedule`. The timer fails with "No active schedule found for today" when no work schedule is assigned. Offer `assign_schedule` with a schedule from `list_schedule_catalog`.
- `create_item` needs an item category. If none exists, skip the catalogue and type lines directly on invoices and deals.
- Company legal details, currency, default VAT, numbering, logo and bank details cannot be set by the bot. Say they are set in the web app.

## Recipes (tested)

**Clients**
- `create_customer` (`name`, `email`, `legal_name`, `vat_number`, `payment_terms_days`), `create_contact` (`name`, `customer_name`), `list_customers`, `get_customer`, `edit_customer`. Address is an `address` object with `address_a`, `city`, `post_code`.
- Notes: `create_crm_comment` (`target_type`, `target_id`, `body`). Calls and meetings: `create_assignment`.

**Deals**
- `create_opportunity` with `lines` that include `tax_name` (for example "IVA General") from the start.
- `change_opportunity_stage`, then `close_opportunity` (`outcome`, `actual_amount`, `actual_amount_period`, `closing_factor_name`).
- `convert_opportunity_to_invoice` (`opportunity_id`): preview, then `confirm_action`. Fails if any deal line has no tax. Do not add tax later with `edit_opportunity`: lines without their `id` are duplicated, and line IDs are not returned.

**Invoices**
- `create_invoice` (`customer_name`, `invoice_lines` with `item_name`, `quantity`, `unit_price`, `tax_percentage`): preview with totals, then confirm.
- `edit_invoice` by `invoice_id`. Existing lines cannot be reliably changed or removed.
- `send_invoice` (`invoice_id`): only after the owner's explicit yes.
- Who owes me: `list_invoices` with `status: "sent"` and `response_format: "detailed"`, look for "Payment: not paid", compare due dates with `get_current_datetime`.
- Credit note: `create_invoice` with `invoice_kind: "rectification"`, `rectified_invoice_id`, negative `quantity`.
- No tool records a payment on a sales invoice or returns the invoice PDF.

**Expenses and suppliers**
- `create_provider`; `list_expense_categories` then `create_expense` (`name`, `generated_on`, `total`, `tax_amount`, `expense_category_name`).
- Supplier bill: `create_purchase_invoice` (`provider_name`, `invoice_number`, `lines` with `base_amount` and `tax_percentage`). Mark paid with `edit_purchase_invoice` and `paid_on`.
- Receipts and documents can be attached when an MCP chat host passes the files. The CLI could not upload them. Never pass file paths or guessed references.

**Appointments**
- `list_appointment_slots` (`calendar_name`, `start_date`, `end_date`). No tool lists calendars; ask the owner for the name if unknown.
- `create_appointment`: saves immediately as confirmed. `manage_appointment` approve, decline or cancel: preview, guest is emailed.

**Projects and tasks**
- `create_project`, `create_task` (`project_name`, `assigned_employees`), `update_task`. Mark done with `progress: 100`; moving to the "Completed" list did not complete the task in testing.
- Open tasks: `list_employee_tasks` with `scope: "all"`.

**Documents**
- `list_document_categories`, `create_document` (`attachment_refs`, `name`, `document_category_name`). Attachments can work through MCP chat hosts that pass files, but the CLI could not upload them. Filed documents cannot be listed, searched or downloaded.

**Time tracking**
- `get_employee_current_activity` with `employee_name`, `start_activity`, `stop_activity`, `list_clock_ins` (summary shows total hours), `update_clock_in`, `create_clock_in`.

**Monthly overview**
- `list_invoices` for the month (detailed; count issued invoices as sales, not drafts), `list_expenses`, `list_purchase_invoices`, `get_crm_dashboard`.

## Proposals and quotes

There is no tool that creates a quote or proposal document. Track a proposal as a deal with `create_opportunity`. When the client accepts, mark it won and offer to convert it to a draft invoice. Formatted quote documents are made in the TalentoHQ web app.

## Needs the web app for now

- Company legal and tax details, currency, default VAT, invoice numbering, logo, bank details.
- Recording payments on sales invoices, and invoice PDFs.
- Quote documents.
- Creating booking calendars and changing availability.
- Finding or downloading filed documents.
- Deleting expenses, clients, deals, drafts or tasks.
- Subscription and billing.

HR and people-management features and accounting reports are not part of AgenticBotsHQ.

## Before saving or sending anything

- When a tool returns a preview, show it in the owner's language and wait. Report totals exactly as returned. Many CRM, project, task, expense and booking writes save immediately without a preview.
- Issuing an invoice and approving, declining or cancelling an appointment need the owner's explicit yes.
- Never invent billing details, tax IDs, VAT rates, invoice numbers, addresses or bank details.
- Never repeat a write just to confirm its preview.

## Help and policies

- Support: https://agenticbotshq.com/support/ (email info@talentohq.com)
- Privacy: https://agenticbotshq.com/privacy/
- Terms: https://agenticbotshq.com/terms/

Powered by TalentoHQ
