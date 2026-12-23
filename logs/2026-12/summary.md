# December 2026 — Workstreams Summary

## Account Statements, Reports & ACL (Dec 1–2)
- Built the **Account Statements** view (consolidating reservations, orders, Debit Notes, and Credit Notes) with month/year picker, cash-in/cash-out chart, and UTF-8 BOM `CSV / XLS / XLSX` exports.
- Built the **Sales Document Reports** hub with toggleable charts, read-only detail modals, and 9 granular report-level ACL permissions enforced in controllers.

## LINE Messaging Alerts (Dec 1, 9)
- Implemented a scheduled daily `08:00` (`Asia/Bangkok`) LINE summary alert for pending inter-branch warehouse transfers and dispatches.
- Added configurable two-group LINE notifications for Product Exchanges (pending approval vs. accounting/finance approvals and payments).

## Product Repair Module (Dec 8–10)
- Built the end-to-end **Product Repair** workflow (`Pending → Repairing → Completed → Paid`) enforcing 1 ticket per machine unit, serial-number lookup, warranty status, TinyMCE media notes, pre-order/reservation intake guards, and post-payment edit locks.
- Linked repair tickets to inter-branch **Stock Transfers**, added A4 & 80mm thermal repair receipt PDF templates, and synced paid repair receipts into Account Statements and Sales Reports.

## QA, Operations & Stock Audit (Dec 3–4, 11, 16–18)
- Conducted routine system health checks, multi-branch equipment dispatches, and scheduled physical stock counting.
- Evaluated workflow bottlenecks for a proposed barcode/serial-number scanning reconciliation tool to reduce manual counting friction and improve dispatch accuracy.
