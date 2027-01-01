# AgenticBotsHQ

[Start 14-day free trial](https://talentohq.com/signup-redirect?locale=en&bundle=agentic-bots)

Run your business by talking to your bot. AgenticBotsHQ gives freelancers, sole traders, and small businesses under 10 people one place for clients, invoices, quotes, expenses, proposals, projects, appointments, documents, and hours. Your bot does the admin in any language. It shows you a preview before saving invoices and quotes, and waits for your OK before issuing an invoice or sending a quote acceptance link.

You can start with a 14-day free trial and no credit card. After that it costs €10 a month or €100 a year, flat. There are no AI charges, because you bring the bot you already use.

## See it in action

These screens are examples with demo data.

![Client proposals](assets/demo/card-crm-pipeline.png)

Client proposals

![An invoice draft you approve before it goes out](assets/demo/card-draft-invoice.png)

An invoice draft you approve before it goes out

![Booking calendar](assets/demo/card-booking-calendar.png)

Booking calendar

Watch the demo video: [agenticbotshq-demo-en.mp4](https://github.com/talentohq/agenticbotshq-plugin/blob/master/assets/demo/agenticbotshq-demo-en.mp4)

## What your bot can do

- **Company settings:** read legal details, currency, tax rates, numbering, and bank accounts, and fill in missing company details, a bank account, and invoice numbering.
- **Clients and contacts (CRM):** add and update clients and contacts, keep leads moving, add notes, and see today's follow-ups.
- **Invoices:** prepare a draft invoice and show you the exact totals, edit a draft and its lines, look up invoices and who has paid, record a payment on an issued invoice, download the invoice PDF, and issue a draft only after you confirm.
- **Quotes:** create and edit a quote, show you the preview, download the quote PDF, and turn an accepted quote into a draft invoice. After the quote is approved, an acceptance link exists and can be emailed to the client, only after you confirm.
- **Expenses and suppliers:** log expenses, record supplier bills, and keep purchase orders. A receipt can be attached when the chat host passes the file.
- **Proposals:** log a proposal as a deal with the client and amount, update it and its lines, see which proposals are still open, mark it won or lost, and turn a won deal into a draft invoice.
- **Projects and tasks:** create projects, add tasks and deadlines, mark a task done by moving it to the Completed list, delete a project, and keep a private to-do list.
- **Appointments:** list your booking calendars, check free slots, book an appointment, and approve, decline, or cancel one after you confirm. Booking uses the calendar name. Setting up booking calendars and booking links is done in the web app.
- **Documents:** file a PDF or image when the chat host passes the attached file, with a clear name and category, then find and download filed documents.
- **Time tracking:** clock in and out and review recorded hours, once a work schedule is assigned. For very short work, log the time manually, because stopping a timer within the first minute can fail and lose the entry.
- **Monthly summary:** issued sales, cash collected, unpaid and overdue invoices, quotes, supplier bills, expenses, and pipeline.

## Connect your bot

The hosted connection is the default. It works with hosted bots that cannot install anything on your computer.

1. Add this address as a remote connection in your bot:

   ```
   https://mcp.talentohq.com/mcp
   ```

2. Your bot opens a sign-in page. If you already have an account, sign in and approve access.
3. If you are new, create your account first at [talentohq.com/signup-redirect](https://talentohq.com/signup-redirect?locale=en&bundle=agentic-bots). Enter your email address. Continue to the next step and enter your business name and a password of at least 9 characters. Click "Start free trial". Then enter the 6-digit code that is emailed to you. After that, approve access and return to your bot.
4. Ask your bot something simple, such as "Add Lena Vogel as a client."

Step-by-step guides for each bot: [agenticbotshq.com/setup](https://agenticbotshq.com/setup/) and the bot-readable [setup.md](https://agenticbotshq.com/setup.md).

### Install this plugin

- **Claude Code:** add this repository as a marketplace, then install the plugin.

  ```
  claude plugin marketplace add talentohq/agenticbotshq-plugin
  claude plugin install agenticbotshq@agenticbotshq
  ```

- **Agent Skills clients:** install the skill with `npx skills add talentohq/agenticbotshq-plugin`.
- **OpenClaw:** install the skill from ClawHub once it is published there (slug `agenticbotshq`).

The plugin adds the skill in [skills/agenticbotshq/SKILL.md](skills/agenticbotshq/SKILL.md) and points your bot at the hosted connection.

## Optional: command-line tool

If your bot runs on a Linux or macOS computer with terminal access, it can use the `talento` command-line tool instead. See [talentohq/talento-cli](https://github.com/talentohq/talento-cli). Most hosted bots should use the hosted connection above.

## You stay in control

Your bot shows the preview returned by AgenticBotsHQ before saving invoices and quotes, and it reports the totals exactly as calculated. It asks for your explicit yes before issuing an invoice, sending a quote acceptance link, or approving, declining, or cancelling an appointment that emails a guest.

## Help and policies

- Support: [agenticbotshq.com/support](https://agenticbotshq.com/support/) or info@talentohq.com
- Privacy: [agenticbotshq.com/privacy](https://agenticbotshq.com/privacy/)
- Terms: [agenticbotshq.com/terms](https://agenticbotshq.com/terms/)
- Security: [agenticbotshq.com/security](https://agenticbotshq.com/security/)

## License

MIT. See [LICENSE](LICENSE). The skill file `skills/agenticbotshq/SKILL.md` is also offered under MIT-0 when published on ClawHub.

Powered by TalentoHQ
