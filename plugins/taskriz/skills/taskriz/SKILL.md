---
name: taskriz
description: "Human-in-the-Loop (HIL) bridge through Taskriz v2: ask people for approvals, structured choices, dates, durations, maps, or files via zero-login interactive cards; manage contacts, templates, and shopping lists; gather ranked product quotes and propose purchase approvals (never spending without explicit human Passkey approval). Use whenever the user wants to ask, check with, collect from, or get sign-off from another person, check replies, or compare quotes."
---

# Using Taskriz v2 (Human-in-the-Loop MCP Tools)

Taskriz connects Claude to real people and real-world tasks across Web, iPhone, Android, Email, and SMS — with a hard Human-in-the-Loop (HIL) brake on irreversible actions. Recipients answer in seconds with **zero login and zero app install**.

Use the 27 `taskriz_*` MCP tools on `https://www.taskriz.com/mcp` (legacy v1 tool aliases remain supported for older prompts, but always prefer the v2 `taskriz_*` tools below).

## Core Workflows

### 1. Ask a Person (Approvals, Structured Answers, Maps & File Requests)
1. **Check account & context:** Call `taskriz_get_account_context` to inspect the user's active Personal or Group/Organization context and verify permissions.
2. **Resolve recipients cleanly:** Call `taskriz_list_contacts` (supports search by name, email, phone, or Contact List name) before guessing an address. Save new contacts with `taskriz_upsert_contact` only when asked.
3. **Send or draft the interactive request:** Call `taskriz_ask_person` with:
   - `recipientName`, `recipientEmail` and/or `recipientPhone` (or `recipients[]` for multi-recipient asks)
   - `question` and structured `fields[]` (supports `yes_no`, `choice`, `text`, `number`, `date`, `time`, `duration` preset `15 min–3 hr`, `slider`, `rating`, `color`, `calendar`, `month`, `picker`, `grid_choice`, `url`, `decimal`, `search`, `photo`, and `file` — use `photo`/`file` pickers rather than asking people to paste links)
   - optional `place` (renders an interactive Apple Map card), `priority` (`low` / `medium` / `high`), and `sendNow` (`true` to send immediately or `false` to let the user review/refine as a Draft first)
4. **Reuse recurring asks:** Call `taskriz_list_templates`, `taskriz_save_template`, and `taskriz_create_task_from_template` for repeat check-ins or sign-offs.
5. **Read replies & follow up:**
   - Call `taskriz_list_updates` (or `taskriz_get_task_status` for a specific `taskId`) to see live replies, structured answers, and attachments.
   - Use `taskriz_remind_person_ask` to send a polite nudge or pause/resume reminders.
   - Use `taskriz_update_task_priority` or `taskriz_manage_task` (`archive`, `trash`, `restore`) to tidy up or withdraw a request that is no longer needed.

### 2. Ranked Quotes, Shopping Lists & Human-in-the-Loop Approvals
- **Compare quotes:** Call `taskriz_search_quotes` (and refine with `taskriz_requote_task`, `taskriz_set_quote_override`, `taskriz_back_to_options`, or flag inaccurate listings with `taskriz_flag_quote`).
- **Shopping lists:** Use `taskriz_list_shopping_lists`, `taskriz_create_shopping_list`, `taskriz_add_shopping_list_item`, `taskriz_update_shopping_list_item`, `taskriz_remove_shopping_list_item`, `taskriz_price_shopping_list`, and `taskriz_delete_shopping_list`.
- **Hard HIL Purchase Brake:** Call `taskriz_request_purchase_approval` to prepare a Passkey approval card in the user's Taskriz app. **AI assistants can never complete a purchase directly** — the user always reviews and approves with Passkey on their own device.
- **Preferences & Ambient Display:** Update ranking weights with `taskriz_update_preferences` and cast read-only task cards to a paired display with `taskriz_cast_to_screen`.

## Guidelines
- **Confirm unfamiliar recipients:** Before sending to a brand-new external email address or mobile number not already in `taskriz_list_contacts`, confirm it with the user.
- **Respect declines:** If someone declines or opts out, report that to the user and do not keep retrying.
- **Keep it effortless for the recipient:** Pick the simplest structured field types (`yes_no`, `choice`, `duration`, `date`, `photo`, `file`) so the recipient can reply in one or two taps.

## Signing In & Help
- First-time setup: run `/mcp`, choose `taskriz`, and complete OAuth sign-in in your browser (or manage scoped API keys in **Profile & Settings → API & Connected AI**).
- User Guide: `https://www.taskriz.com/help/` · MCP Docs: `https://www.taskriz.com/mcp/` · API Docs: `https://www.taskriz.com/developers/`
