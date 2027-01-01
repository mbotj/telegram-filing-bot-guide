# Telegram Filing bot · User guide · Order Tracking Bot

[简体中文](../README.md) · **English** · [العربية](ar.md) · [Español](es.md) · [Français](fr.md) · [हिन्दी](hi.md) · [Bahasa Indonesia](id.md) · [日本語](ja.md) · [한국어](ko.md) · [Português](pt.md) · [Русский](ru.md) · [ไทย](th.md) · [Türkçe](tr.md) · [Tiếng Việt](vi.md) · [繁體中文（香港）](zh-HK.md) · [繁體中文（台灣）](zh-TW.md)

Manage reporting limits, staff and orders by group. Preview and publish reports, obtain customer confirmation and track completion or cancellation by both parties. Limits are accounting records only. No funds are held or transferred.

[Product page](https://krgbot.com/intl/en/bots/filing?utm_source=github&utm_medium=referral&utm_campaign=krg_handbooks&utm_content=filing_en) · [@KRGBOT](https://t.me/KRGBOT?start=ref_github) · [All bots](https://github.com/mbotj/krgbot-telegram-bot-guides/blob/main/README.en.md)

## Features

- Set group number, currency, settlement method, limit and activation status. Check used and available amounts.
- Manage group members, Telegram administrators and reporting permissions by group.
- Enter customer UID, amount, expiry, group representative, project and additional rules. Preview before publishing.
- Track customer confirmation, completion or cancellation by both parties, refusal to cancel and mutual reviews according to order status.
- View details, filter by status, review statistics and export records. Archiving preserves history. Check the preview before deleting.
- Never lower the limit below the amount in use. Check open reports and reconcile usage before resetting.

## User guide

### 1. Daily operations

Create a filing instance through the mother bot and sign in with that instance’s key. Manage operation, Token and keys in the mother bot personal center; its login is separate. Add your bot as a group administrator, send “公群报备”, then select the group, check permissions and save. Enter the group ID if undiscovered. Check group number, currency, settlement, enabled state and capacity. Authorize staff and Telegram administrators per group. Read-only accounts cannot publish or configure; everyone stays within their authorized scope.

### 2. Messages and settings

Customer UID is required; username is optional. Enter amount, expiry or duration, group party, project and extra rules, such as delivery and acceptance conditions for design work. Preview group, customer, currency, amount and term before publishing. Publication is not customer confirmation. Follow customer confirmation and both parties’ completion or cancellation in the details. Completion, cancellation, refusal and mutual reviews depend on status and identity; one party’s action is not final.

### 3. Review and permissions

Capacity records usage, without custody, guarantees or transfers. It cannot fall below usage; order and operation history remain. Filter by group and status, inspect details and statistics, and export. Archiving retains orders and amount statistics. Safe reset first lists unfinished reports: resolve each, then recheck zero usage and consistent calculations before preview and confirmation. It never bulk-cancels or clears in-flight usage. Deletion removes reports from ordinary queries, statistics and exports; unfinished reports are cancelled and release usage. Audit and backups remain; old message actions expire. Check the preview; deleting empty group configuration differs from archiving orders.

## FAQ

### Can I sign in with the key for the all-in-one bot?

Use the reporting bot’s own management key on the dedicated reporting login page.

### How do I connect a group?

Add this bot as a group administrator and open public group reporting in the group. Choose the group in settings, check permissions and save. Enter the group ID if the group is missing.

### Can a customer username replace the UID?

No. The customer UID is required and the username is optional. Check identity, amount, currency and expiry before publishing.

### How do I complete or cancel a report?

Request completion or cancellation in the order details. Check confirmations from both parties according to order status and permissions. Starting the process does not confirm agreement.
