# Taskriz v2

**AI Does the Chasing. Your Thumb Owns the Brake.**

With Taskriz v2, Claude can ask people for approvals, structured answers, dates, durations, maps, photos, or files — delivered as a clean Apple HIG interactive card they answer in seconds in their browser, email, SMS, or the Taskriz iPhone/Android app (**zero login and zero app install required**). Claude also gains access to your contacts, contact lists, reusable templates, shopping lists, and ranked quotes — while every irreversible purchase stays locked behind your own Passkey approval.

## What It Adds

- **The Taskriz v2 MCP Server** (`https://www.taskriz.com/mcp`, 27 structured tools + full v1 backward-compatible aliases):
  - **Ask a Person:** `taskriz_ask_person`, `taskriz_list_updates`, `taskriz_get_task_status`, `taskriz_remind_person_ask`, `taskriz_update_task_priority`, `taskriz_manage_task`
  - **Contacts & Templates:** `taskriz_get_account_context`, `taskriz_list_contacts`, `taskriz_upsert_contact`, `taskriz_list_templates`, `taskriz_save_template`, `taskriz_create_task_from_template`
  - **Quotes, Shopping Lists & HIL Proposals:** `taskriz_search_quotes`, `taskriz_requote_task`, `taskriz_set_quote_override`, `taskriz_back_to_options`, `taskriz_flag_quote`, `taskriz_request_purchase_approval`, `taskriz_update_preferences`, `taskriz_cast_to_screen`, and 7 `taskriz_*_shopping_list*` tools
- **A v2 Skill (`SKILL.md`)** guiding Claude through clean recipient resolution, structured morph pickers, template reuse, and strict Human-in-the-Loop (HIL) safety.

## Before You Start

You need a free [Taskriz](https://www.taskriz.com) account. The people you ask never pay and never need to sign up or install an app. The first time Claude uses Taskriz, run `/mcp`, choose `taskriz`, and complete OAuth sign-in in your browser.

## What It Sends, and Where

The plugin runs no code on your machine. Everything goes to Taskriz over HTTPS (`https://www.taskriz.com/mcp`, signed in with OAuth 2.1 + PKCE S256):

- Requests, structured fields, and recipients you ask Claude to send;
- Files attached to requests or replies (stored privately in Taskriz's encrypted Amazon S3 media bucket);
- Replies and status updates Claude reads back.

How Taskriz handles data is documented in the [Privacy Policy](https://www.taskriz.com/privacy/), [Security Architecture](https://www.taskriz.com/security/), and [Terms of Service](https://www.taskriz.com/terms/).

## Help & Documentation

- [User Guide (Web, iPhone & Android)](https://www.taskriz.com/help/)
- [MCP Setup Guide](https://www.taskriz.com/mcp/)
- [REST API v1 Developers](https://www.taskriz.com/developers/)
- [Support](https://www.taskriz.com/support/) or email `support@taskriz.com`

## Licence

MIT. See [LICENSE](LICENSE).
