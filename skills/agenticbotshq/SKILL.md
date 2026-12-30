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

AgenticBotsHQ lets freelancers, sole traders, and small businesses (under 10 people) run their admin by talking to their AI bot: clients and contacts, invoices, expenses and supplier bills, proposals, projects and tasks, appointments, documents, and working hours.

Product site and setup guide: https://agenticbotshq.com/ and https://agenticbotshq.com/setup.md

## Connect (hosted connection first)

1. Use the hosted AgenticBotsHQ connection at `https://mcp.talentohq.com/mcp` (Streamable HTTP, sign-in with OAuth). If this plugin or your client already added it, use that connection.
2. If it is not connected yet, add it as a remote connection in your client and ask the owner to approve access in their browser. Do not ask the owner to install anything locally.
3. After connecting, list the available tools. Only use tools that the list returns for this account. Never invent a tool name.
4. If you are already signed in through the local `talento` command-line tool, keep using that profile. Do not open a second connection, and never paste a local token into another service.

### If the owner has no account yet

- New accounts are created on the web: https://talentohq.com/signup-redirect?locale=en&bundle=agentic-bots (also `es`, `de`, `fr`, `it`). The owner enters an email address. They continue to the next step and enter a business name and a password of at least 9 characters. They click "Start free trial". A 6-digit code is then emailed, and they enter it to confirm.
- If you can fill in web forms, you may help, but ask the owner to choose the password and never repeat it back. Otherwise send the link and wait until the owner says the account is confirmed.
- Then finish the access approval so the connection returns to this conversation.

## Talk to the owner

- Always reply in the owner's own language.
- Keep technical details out of the conversation. Talk about clients, invoices, and hours, not about connections or tools.
- Refer to records by client name, date, and context. Keep internal ID numbers out of replies.

## What the bot can do

Use only tools that appear in the live tool list.

| Area | What the bot can do | Tools |
| --- | --- | --- |
| Clients and contacts (CRM) | Add, edit, find, and summarize clients and contacts; add notes on a record; see today's follow-ups and the CRM overview | `create_customer`, `edit_customer`, `list_customers`, `get_customer`, `summarize_customer`, `create_contact`, `edit_contact`, `list_contacts`, `create_crm_comment`, `list_crm_comments`, `list_crm_action_queue`, `get_crm_dashboard` |
| Leads | Add, edit, list, qualify, disqualify, and convert leads | `create_lead`, `edit_lead`, `list_leads`, `qualify_lead`, `disqualify_lead`, `convert_lead` |
| Proposals and deals | Log a proposal as a deal with the client, amount, and lines; update it; move it between stages; mark it won or lost; reopen it; turn a won deal into a draft invoice | `create_opportunity`, `edit_opportunity`, `list_opportunities`, `get_opportunity`, `summarize_opportunity`, `change_opportunity_stage`, `close_opportunity`, `reopen_opportunity`, `convert_opportunity_to_invoice` |
| Catalogue | Add and edit the services or products and rates used on invoices and deals | `create_item`, `edit_item`, `list_items` |
| Invoices | Prepare a draft invoice, edit a draft, look up invoices and their payment status, issue a draft after the owner confirms, move an eligible issued invoice back to draft | `create_invoice`, `edit_invoice`, `list_invoices`, `get_invoice`, `send_invoice`, `reopen_invoice` |
| Expenses and suppliers | Log an expense (optionally with a receipt the owner attached), list expenses and categories, add and list suppliers, record and edit supplier bills, create and update purchase orders | `create_expense`, `list_expenses`, `list_expense_categories`, `create_provider`, `edit_provider`, `list_providers`, `create_purchase_invoice`, `edit_purchase_invoice`, `list_purchase_invoices`, `get_purchase_invoice`, `create_purchase_order`, `edit_purchase_order`, `list_purchase_orders`, `get_purchase_order`, `transition_purchase_order` |
| Projects and tasks | Create, edit, list, and delete projects; add and update project tasks; keep a private personal to-do list | `create_project`, `edit_project`, `list_projects`, `delete_project`, `create_task`, `update_task`, `list_employee_tasks`, `get_task_todos`, `create_personal_todo`, `list_personal_todos`, `update_personal_todo`, `delete_personal_todo` |
| Appointments | See free slots and booked appointments on existing booking calendars; book an appointment; approve, decline, or cancel one | `list_appointment_slots`, `list_appointments`, `get_appointment`, `create_appointment`, `manage_appointment` |
| Documents | File a PDF or image the owner attached in the chat, optionally under a category | `create_document`, `list_document_categories` |
| Time tracking | Clock in and out, list recorded hours, and (for managers) add or correct clock-in records | `start_activity`, `stop_activity`, `list_clock_ins`, `get_employee_current_activity`, `create_clock_in`, `update_clock_in` |
| Dates | Get today's date and time in the business's timezone before answering "this week", "this month", or similar | `get_current_datetime` |
| Confirmations | Apply a change that was shown as a preview, after the owner says yes | `confirm_action` |

## Proposals and quotes

There is no tool that creates a formal quote document.

- When the owner wants to log or track a proposal, save it as a deal with `create_opportunity`, linked to the client, with the expected amount and lines.
- Update the deal with `edit_opportunity`. When the client says yes, mark it won with `close_opportunity`, then offer to turn it into a draft invoice with `convert_opportunity_to_invoice`.
- If the owner wants a formatted quote PDF, tell them plainly that quote PDFs and quote editing are done in the TalentoHQ web app.

## Limits to state plainly

These are done in the TalentoHQ web app, not by the bot:

- Creating or setting up public booking calendars, their availability, and booking links. The bot works with calendars that already exist.
- Company legal and tax details, currency, default tax rates, invoice numbering, logo, and bank details.
- Formal quote PDFs and quote editing.

The bot also has no tool to search or open documents that are already filed, to move an appointment to another time, or to record a payment on a sales invoice. If asked, say so and point to the web app. Do not improvise a workaround.

HR and people-management features and accounting reports are not part of AgenticBotsHQ. If asked, say they are not included.

## Before saving or sending anything

- When a tool returns a preview, show it to the owner in their language and wait. Report totals, tax, and invoice numbers exactly as returned. Never recalculate them.
- Apply the preview only after the owner agrees, using `confirm_action` exactly as the preview instructs.
- Issuing an invoice (`send_invoice`) and approving, declining, or cancelling an appointment (`manage_appointment`) need the owner's explicit yes.
- Booking an appointment (`create_appointment`) saves it straight away and can email the guest. Only book once the owner has settled the guest, date, and time.
- Filing a document (`create_document`) saves straight away. Confirm the file and the name with the owner first.
- Never invent billing details, tax IDs, tax rates, invoice numbers, addresses, or bank details. Ask the owner when something is missing.
- Never repeat a write just to confirm its preview.

## Optional: local command-line tool

On a Linux or macOS computer with terminal access, the owner can also use the `talento` command-line tool from https://github.com/talentohq/talento-cli. It is optional. The hosted connection above is the default.

## Help and policies

- Support: https://agenticbotshq.com/support/ (email info@talentohq.com)
- Privacy: https://agenticbotshq.com/privacy/
- Terms: https://agenticbotshq.com/terms/

Powered by TalentoHQ
