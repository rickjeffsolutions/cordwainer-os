# CordwainerOS
> Finally, bespoke shoe orders don't have to live in a Google Sheet with 47 columns and one guy's vacation highlighted in yellow

CordwainerOS manages the full lifecycle of custom footwear commissions — from initial measurement capture to final fitting sign-off — with leather inventory tracking at the hide lot and tannage level. It generates honest, data-driven lead-time estimates so artisan cobblers can stop telling customers "six to eight weeks" and meaning "I have no idea." The customer-facing order portal ships standard, because anyone spending $900 on a pair of boots has earned the right to a status page.

## Features
- Full commission lifecycle tracking from last measurement to final fitting, with per-order audit history
- Leather inventory management across 14 distinct tannage classifications with lot-level traceability
- Realistic lead-time estimation engine that accounts for queue depth, material availability, and craftsperson workload
- Customer-facing order portal with live status updates and milestone notifications — no more fielding the same email three times
- Hide lot sourcing records tied directly to finished orders for provenance and warranty purposes

## Supported Integrations
Stripe, QuickBooks Online, ShipStation, Stocky, HideTrack Pro, TanneryLink API, Google Workspace, Mailgun, Zapier, LeatherOps, Square, TannerBase

## Architecture
CordwainerOS is built on a Node.js microservices core with each domain — orders, inventory, customers, scheduling — running as an independently deployable service behind an internal API gateway. Inventory state is persisted in MongoDB because the document model maps cleanly onto hide lot metadata and I'm not apologizing for it. The lead-time estimation engine runs as a separate worker process, pulling job queue snapshots from Redis where all historical commission data lives long-term. Services communicate over a lightweight internal event bus; the whole thing runs on a single well-specced VPS and has never needed anything more.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.