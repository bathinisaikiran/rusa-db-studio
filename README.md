# Rusa DB Studio

A fast, friendly desktop database client for **MySQL / MariaDB, PostgreSQL and SQLite** (SQL Server in beta), built to make everyday data work safer and quicker: browse, query, clean, compare, export.

> Private beta. The source is closed; this page shows what it does. Interested in trying it or talking about the project? Contact: **bathinisaikiran1@gmail.com**

![Table grid](screenshots/03-table-grid.png)

## Highlights

- **SQL editor** with autocomplete, multiple result sets, script runs, history and snippets
- **Query builder**: pick tables, columns and filters, get the SQL (joins follow foreign keys)
- **Visual schema designer**: draw tables, drag columns to link them, review the SQL, then apply
- **Data cleaner**: 30+ cleaners with a preview and the exact SQL before anything changes, one transaction, optional backup
  - messy **timestamps in text** to one clean format, with time-zone handling
  - **phone numbers from mixed countries**, validated per number, also on very large tables
- **Data-loss protection**: typed-name confirmation on production for bulk and destructive changes, undo, safe transactions
- **Large tables**: streaming CSV / JSON / Excel / SQL export (5M rows in about 11 s in my benchmark), paged browsing
- **ER diagrams**, schema compare, data diff, dump / restore, pivot tables
- **Friendly connection errors**: a step-by-step check (SSH tunnel, server, SSL, login, database) that says which step failed
- Passwords encrypted with the OS keychain (Windows DPAPI via Electron safeStorage)
- Light and dark themes, command palette (Ctrl+K), built-in Help

## Screenshots

| | |
|---|---|


https://github.com/user-attachments/assets/7d9a6c37-0d4f-480d-af1b-7bb827ad65bd



| **Home**<br>![Home](screenshots/01-home.png) | **SQL editor**<br>![SQL editor](screenshots/02-sql-editor.png) |
| **Query builder**<br>![Query builder](screenshots/04-query-builder.png) | **Schema designer**<br>![Schema designer](screenshots/08-schema-designer.png) |
| **Timestamp cleaner**<br>![Timestamp cleaner](screenshots/05-clean-timestamps.png) | **Phone cleaner**<br>![Phone cleaner](screenshots/06-clean-phones.png) |
| **Replace using a list**<br>![Replace using a list](screenshots/07-replace-list.png) | **ER diagram**<br>![ER diagram](screenshots/09-er-diagram.png) |
| **Connection check**<br>![Connection check](screenshots/10-connection-check.png) | **Production guard**<br>![Production guard](screenshots/11-production-guard.png) |
| **Dark theme**<br>![Dark theme](screenshots/12-dark-theme.png) |  |

## Tech stack

Electron shell, local Node.js server (127.0.0.1 with a per-launch token), vanilla JavaScript UI bundled with esbuild, strict CSP (no eval), drivers for MySQL/MariaDB, PostgreSQL and SQLite. Dozens of automated test scripts (unit tests, real-database tests against MariaDB and PostgreSQL, and Playwright end-to-end tests) run before releases.

## Status

Windows beta; macOS planned. The installer is unsigned during beta.

## Licence

All rights reserved. See [LICENSE.txt](LICENSE.txt).
