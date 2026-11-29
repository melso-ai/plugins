---
name: melso
description: "Connect Melso or work with the user's Melso company: expenses, income, contacts, tax returns and Gestiones, and invoices where the connection lists them. Use for Melso fiscal records and professional cases, not general tax advice unrelated to Melso."
---

# Work with Melso

Melso is a tax service for autónomos and empresas in Spain. This plugin uses
the remote fiscal MCP at `https://mcp.melso.ai/mcp` and the person's existing
Melso account. Follow the user's requested work and use only the tools and
actions that this connection lists.

## Connect and confirm the company

If the fiscal tools are missing or authentication fails, use the host's native
connection or reconnect flow for this plugin. The person signs in with Melso
OAuth and chooses one company; another company needs another connection.
Never request or display access tokens, passwords or certificate secrets.

Read `company` before working with records and confirm the selected company
with the user. Its kind is `freelancer` (an autónomo) or `company` (an
empresa). A gestoría connects to the same server and selects its firm: it has
no `company` tool, and its first call is `clients_read` `list` (see "A
gestoría's connection" below). If it is the wrong company, reconnect and
select the intended one.
`company` also lists the tickets the person filed from this company
(`tickets`), open or closed in the last 30 days, ten at most, each with its
`status` and, once the team closes it with an answer, its `resolution_note`
(empty until then): read it again to see whether the team answered.
If the host still shows an old tool catalog, refresh the connection and start
a new conversation. Configuration alone is not a successful connection.

For a person without a Melso account, continue through signup from the OAuth
sign-in page. Preserve its return URL through signup and first-company setup
so they return to consent and then this client. Do not restart an unrelated
signup flow or invent a company ID.

When the request is only to install, connect or verify the plugin, report the
company and any remaining setup step, then stop. Use read-only calls for
connection checks; never create records, upload files or send messages as a
test.

If `company` reports `onboarding`, an autónomo's setup is pending: use the
authenticated setup link provided by Melso or guide the owner to the web app's
setup for that company. While setup is pending, only `company`,
`fiscal_profile_read`, `fiscal_profile`, `connect_app` and
`support_tickets_create` are listed; only the owner completes the setup.

An empresa that already exists can sign itself up on Melso's web app and pay
its plan there, with nobody from the Melso team in between; companies the team
creates start without that step. While a self-signed-up company's plan is
unpaid, `company` reports `plan_required` with its `step` (`identify`,
`plan` or `unpaid`) and the `payment_url` of its setup page. Only reads of
its records and its fiscal profile are listed, and any other action answers
`plan_required`: share `payment_url` with the owner, who pays in the web app.
The payment starts Melso's tax service; no tool pays the plan. Its Gestiones
wait for the plan too, except incorporating a new S.L. (`gestiones` `create`
with kind `constitucion_sl`), which opens that S.L. as a company of its own,
paid separately. For any other company without a plan that includes the tools,
record reads can remain available and a Gestión draft can still be saved.
Use the advertised action enums to determine what is available.


## A gestoría's connection

A gestoría's staff connect the firm, not a client. The firm's tools are
`clients_read` (`list`, with `search` and `next_cursor`, and `get`, with the
client's fiscal profile and what is missing), `clients` (create, update,
invite the owner, archive and unarchive) and `obligations`. Every other tool
works in one client and takes `client`, the id `clients_read` `list` gives.
A member of the firm sees only the clients assigned to them. The firm works
as its staff do in Melso's console: it never issues a client's invoices nor
approves, files or pays a client's returns; those stay the client's. A
client's agent switched off stops Melso's chat for that client, not this
connection. When the firm's plan is unpaid, only reads are available. The
firm's server introduces itself as `melso-gestoria` («Melso para
gestorías»), so a client connected to both tells it from the company's
`melso`.

A connection granted only `mcp:read` lists and runs read tools only; a change
answers `read_only_connection`.

## Confirmations, chat and large files

Some changes run only once the person confirms them: the first call answers
`confirmation_required` with what it will do and a `confirmation_token`. Tell
the person exactly that, and only after they say yes repeat the same call,
with the same arguments, adding `confirmation_token`. A token lasts five
minutes and serves that one call; changed arguments need a new one. Never
confirm on the person's behalf. Issuing and voiding an invoice stay with the
company's owner, and a member does not post, close or reopen the books, remit
or cancel SEPA payments or delete records.

`chat` writes in the person's own chat with Melso, as their AI's message, and
waits for the agent's answer; when it takes longer, `chat_read` reads it with
the id it gave. Use it for what the person would ask Melso's agent, not for a
Gestión to Melso's team.

A file above 256 KB comes as `download_url`, a link that works for five
minutes for this connection only, instead of `content_base64`: fetch it at
once.

The Renta answers `tax_service_required` with `payment_url` when the person
has no plan with Melso's tax service: share the link. With Nóminas switched
off in the company's modules, payroll answers `payroll_module_off`; the
company's gestor keeps it.

## Fiscal tool contracts and queries

When the person asks to merge duplicates, read both contacts and use
`contacts` `merge` with the duplicate's `source_id` and the chosen canonical
`target_id`. The target's name and populated fields win; missing data and both
roles are combined. Earlier identities remain aliases, so historical invoices,
income, expenses and new document intake still find the contact. The invoice's
legal contents and approved version stay unchanged. Retry with the same pair;
different nonempty fiscal identities must be corrected before merging.
`contacts` `delete` removes an unused contact; an invoice-linked contact must
be kept or merged. These operations are available tools: do not open a support
ticket or send the person to manual cleanup when they are listed.

Read actions of mixed families use the listed `*_read` tool: `contacts_read`,
`invoices_read`, `expenses_read`, `income_read`, `accounting_read`, `bank_read`,
`bank_statements_read`, `book_imports_read`, `payroll_read`, `gestiones_read`,
`documents_read`, `fiscal_profile_read` and `mcp_servers_read`. The base name lists change
actions. Read-only families such as `taxes` keep their names. Use only the action enums
advertised to this connection; the server applies the same company, role and
plan gates to every call. Reading a version never authorizes changing it.

`mcp_servers` and `connect_app` add connections to Melso itself, which Melso's
own agent uses in its chat, not this client. `mcp_servers` adds a remote MCP
server by its https URL, Holded by its name, read only, so Melso's agent
brings the company's contacts, invoices and expenses from Holded, or Qonto by
its name, read only, so Melso's agent reads the company's bank: accounts,
movements, statements, receipts and invoices (`mcp_servers_read` lists the
servers). Before Qonto's first sign-in an owner or an admin of the company's
Qonto adds Melso's address in Qonto once: the answer gives the step in
`before_sign_in` and the address in `redirect_url`. `connect_app` asks the
person to connect an app such as their Gmail. The person signs in on Melso's
web app with the returned `url`; never ask them for an API key, token or
client secret. Only the company's owner or an admin adds or signs in, and
`mcp_servers` is not listed while setup is pending, and neither tool while a
company's plan is unpaid.

`invoices_read` and `expenses_read` `list` accept `q`, `document_number`,
`contact_id`, inclusive issue-date bounds `start_date`/`end_date`, due-date
bounds `due_date_start`/`due_date_end`, payment `status`, `sort`, `limit`
(1–200, default 50) and `cursor`. Sort by `date`, `due_date` or `total`, with
`-` for descending. `outstanding` means a positive recorded balance;
`overdue` also requires a due date before today in Europe/Madrid. `pending`,
`partial` and `completed` distinguish recorded settlements. Drafts, void
invoices and proformas are not outstanding debts. Expense due dates are the
saved maturities. Balances include reconciliations and confirmed invoice
payments; they do not prove a bank transfer.

Lists return summaries under `invoices` or `expenses`, `has_more` and
`next_cursor`. Follow every page needed to answer, retaining the same filters;
never call a partial page a complete total. Use `get` for full fiscal evidence
and the invoice version needed for issuance. Each tool's description lists its
actions' fields (`*` required); structured results advertise their available
output contracts. A structured error provides `code`, `message`, optional `field`,
`retryable` and `next_action`. On version conflict, read again and obtain fresh
authorization. On an uncertain provider response, check the existing operation;
never create a replacement invoice or blindly retry a mutation. `invoices`
`void` cancels an issued invoice that should never have existed (issued twice,
a test, an operation that never happened) only when the owner asks, with the
version from `get` and the owner's reason; a wrong amount, a paid invoice or
one in an approved or filed quarter needs `correct` instead.

## Records and documents

- `contacts`, `expenses` and `income` work on this
  company's records, and `invoices` and `payments` when this connection lists
  them. Follow each action's schema; amounts are EUR decimal
  strings. Read an existing record before updating it and pass its saved
  `version` as `expected_version` where required.
- `contacts` keeps the company's customers and suppliers with their tax ID,
  address, email, phone and a supplier's IBAN. Look a counterparty up with
  `list` before asking for its details, and save what the person tells you
  with `upsert`: with `id` only the fields given change; without it, a contact
  with the same tax ID is completed instead of duplicated. Reading a document
  with `from_document` saves its supplier or customer too.
- To record a supplier invoice or receipt, use `expenses` `upload`, PUT the
  requested file to the returned `upload_url` if this host can do so, then use
  `from_document`. Check `document_status` if processing is still pending.
  If the host cannot transfer the file, share the returned `web_upload_url`
  for the person to upload it in Melso. Do not claim a document was recorded
  until the tool confirms the resulting record.
- `invoices` and `payments` are listed on a plan with invoicing, with or
  without VERI*FACTU, as on the company's invoices page. Without VERI*FACTU an
  issued invoice gets its number and PDF, `verifactu_status` is `none` and no
  record reaches the AEAT. When `prepare` or `issue` answers
  `invoicing_not_ready`, its message says why. When it names fiscal profile
  fields (`fiscal_profile_read` `get` lists them in `invoice_missing`, for the
  owner or an admin), complete them with `fiscal_profile` `update` and try
  again; otherwise (a certificate the owner authorizes again on the invoices
  page, a territory Melso does not issue in, VERI*FACTU out of reach) tell
  the person what it says and do not retry. Melso's team never issues for the
  company: do not file a ticket for an invoice.
- Create and save invoices with `invoices` `prepare`, for a customer from
  `contacts` (`upsert` a new one first), with the `issue_date`, `lines` (each
  with its `vat_rate`) and, for an autónomo's professional activity,
  `irpf_rate`. `from_invoice_id` repeats an earlier invoice: its customer,
  lines, IRPF and notes, each replaced by a field given. The series is the
  fiscal profile's `invoice_series`. Ask only for missing customer, line-item
  or fiscal information and show the saved draft's totals.
  When the owner asks to issue that invoice and `issue` is listed, use its
  `id` and exact saved `version` as `expected_version`; no web visit is needed.
  Issuance uses Melso's configured service and may deliver the invoice through
  configured email. Do not issue or send when the request is only for a draft.
  Preserve the same invoice ID on retries; a changed version needs fresh
  authorization. Report registration, PDF and delivery from the returned
  states, not from a reserved invoice number. If `issue` is unavailable,
  `request_approval` returns the authenticated review page; say that this
  connection still requires web approval. Preparing a draft does not issue it.
  `payments` `mark_paid` records that an issued invoice was paid; it does not
  collect money or transfer funds.
- An expense or income covered by a return Melso approved or filed cannot be
  deleted; one recorded as filed outside Melso does not stop it. Do not work
  around that restriction.
- For company bookkeeping, use `accounting` `automate` after importing or
  changing sources, or to bring the books up to date. It maps eligible EUR
  banks, reconciles exact unambiguous matches, posts validated source entries
  and appends dated corrections in open periods. Omit year (or use 0) for all
  history; repeat only while `has_more` is true. Report actual saved counts and
  resolve the returned `blocked` evidence with available tools. Automation
  needs accounting access; source edits keep their own plan requirements.
- Read `accounting_read` `proposals` for a year and follow every `next_cursor`
  before calling an asiento missing. Compare source IDs with the posted
  journal and original records, including drafts and imported coverage. Never
  duplicate an existing source with a manual entry. Saved manual drafts are
  excluded from bulk automation: finish a deliberately prepared adjustment
  with `accounting` `post`, `source_type` `manual`, its exact id/fingerprint and a stable
  `operation_key`. No raw lines or other source types are accepted; those use `automate` with its readiness checks. Journal reads never post;
  year-end close/reopen and period locks remain separate reviewed operations.
- Research remaining bank matches from original evidence and authorized
  connected apps; use each document's fresh fingerprint in
  `documents[].expected_fingerprint`. Never invent an exchange rate, bank
  ownership or missing business fact, and never replace a foreign invoice's
  original amount with its bank payment. Ask only for facts still missing.

## Taxes and Gestiones

- Use `taxes` `calendar`, `list` and `get` for the available returns and
  deadlines. Describe the connected company's actual draft and state. An
  `is_preview` result is an estimate, not an approvable return. An `aeat_file`
  is an import file for preparation, not proof of filing.
- `taxes` `request_approval` returns the authenticated web review link. The
  customer authorizes the exact version in Melso; Melso's professionals then
  review and file an included return under the required authority. A changed
  version needs new approval. Filing is complete only with the external
  reference and receipt. No MCP tool approves, files or pays a tax return.
- `gestiones` `get` reads a case's conversation, versions, open information
  request and documents. Save a draft or submit it according to the user's
  request; `submit` sends work to the professional team and requires tax
  service coverage. Do not infer permission to submit from a request to draft.
- Use `message` with its idempotency key; `answer` must answer every item in
  the open request. For a version awaiting approval, use `message` with
  `changes: true` to request changes, or `request_approval` to share the
  authenticated review link. Neither action approves the version.
- For case attachments, use `upload`, PUT the file, then `upload_complete`;
  use its attachment ID in `create`, `message` or `answer`. Share the returned
  `web_upload_url` when the host cannot upload. `document_get` returns a case
  document as `content_base64`; only claim delivery if the host actually
  produces a usable file for the person.
- Cancel an unfiled case only after the person confirms; its history remains.
  Use `support_tickets_create` for a requested Melso support question or work
  that no listed tool covers, with `type: service_request` for service work.
  The team's answer arrives in `company` `tickets` (`resolution_note`).

Report what the tools confirmed, the resulting record or case and any review
link or missing information. Keep preparation, customer approval,
professional filing and receipt delivery as separate states.
