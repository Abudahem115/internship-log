# November 2026 — Workstreams Summary

## Real-Time Polling & Voting Module (Nov 3–4)
- Designed the MySQL schema (normalized tables for polls, questions, answer options, rounds, and votes), admin dashboard (single/multiple choice, timer controls, QR sharing, admin-only charts), and voter UI with a 1-vote-per-device constraint.

## PCB Job Management Portal (Nov 4–6, 9, 12)
- Implemented automatic production quantity calculation (`A * (B1 * B2) = C`) and PDF font adjustments.
- Built the `Hold / Run / Express / Cancel` status workflow with modal audit metadata, role-based access, global status filtering, and a File Specification **Pipeline** timeline tab.

## E-Commerce, Accounting & Order Exchange (Nov 10–23, 26–27, 30)
- Extended the A4 billing invoice renderer (`mPDF`) with automatic multi-page pagination, Sarabun font setup, and unified two-way synced template settings with live preview.
- Built the full **Order Exchange**, **Credit Note**, and **Debit Note** modules with unified document numbering, approval-gated inventory adjustments, defect-warehouse return routing, duplicate-order guards, POS 80mm thermal receipt deltas, and Draw.io workflow diagrams.
- Migrated local Docker development from Windows to Ubuntu (WSL2) with MySQL backup/restore and `OPcache` tuning.
- Built the centralized **Sales Documents Dashboard** with 6 KPI cards, quick-action shortcuts, filterable pending approval queues, and recent activity logs.

## Server Ops & Automated Backups (Nov 25–26)
- Deployed daily encrypted MySQL backups on Linux using `systemd` timer + `docker exec` + `mysqldump` + **Restic** (scheduled daily runs, multiple application databases, deduplicated encrypted snapshots) and verified full restore recovery.
