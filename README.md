# QuartermasterBot

**QuartermasterBot** is a production-ready Discord logistics and requisition management system built for Star Citizen organizations. It enables structured supply requests, inventory tracking, operational reporting, and leadership-level intelligence awareness.

---

# 🚀 Core Capabilities

## 📦 Inventory Management

* Centralized catalog-backed inventory
* Item donations and stock adjustments
* aUEC donation tracking
* Inventory lookup and history tracking
* Low-stock threshold monitoring

## 📋 Requisition System

* Member-driven requisition creation
* Interactive panel-based workflow
* Claim / approve / reject / reopen / fulfill / close lifecycle
* Dual fulfillment system:

  * Org Inventory
  * Private Stock
* Requisition repost/restore recovery system

## 📊 Reporting & Intelligence

Structured operational reporting with leadership-level insights:

### Trends

* Top Incoming
* Top Outgoing
* Net Movement

### Supply Gaps

* Threshold Breaches
* Zero-Stock Monitored Items
* Demand > Stock

### Requisition Aging

* 0–24h
* 1–3d
* 3–7d
* 7d+

### Monitored Items

* Threshold
* Current Stock
* Delta
* Status indicators

### Operational Digest

* Automated or manual summaries
* Supply pressure
* Aging backlog
* Movement trends
* Intelligence overlap detection

---

# 🧠 Intelligence Layer

QuartermasterBot goes beyond simple inventory tracking by surfacing:

* Overlapping risk signals
* Demand vs supply pressure
* Aging requisition bottlenecks
* Trend-based depletion risks

This enables leadership to make fast, informed logistics decisions.

---

# 👥 Roles & Permissions

| Role                | Responsibility                                             |
| ------------------- | ---------------------------------------------------------- |
| **BWC Member**      | Create requisitions, donate items/aUEC, view inventory     |
| **Fleet Logistics** | Manage inventory, fulfill requisitions, review reports     |
| **Quartermaster**   | Approval authority, threshold control, reporting oversight |
| **Bot Admin**       | System configuration and maintenance                       |

---

# 📡 Required Channels

Minimum setup:

* **Logistics Channel** — requisition panels and workflows
* **Audit / Reporting Channel** — logs, alerts, reports, digests

---

# ⚙️ Command Reference

All commands use the `/qm_` prefix. The command '/qm_help' will show you what commands are available to your role.

## Member Commands

* `/qm_req_create` — Create a requisition
* `/qm_inventory` — View inventory
* `/qm_donate_item` — Donate items
* `/qm_donate_auec` — Donate aUEC

## Logistics Commands

* `/qm_inventory_adjust` — Adjust inventory
* `/qm_item_history` — View item history
* `/qm_trends` — View inventory trends
* `/qm_supply_gaps` — View shortages
* `/qm_requisition_aging` — View aging requisitions
* `/qm_monitored_items` — View monitored stock
* `/qm_digest_now` — Trigger digest

## Leadership Commands

* `/qm_threshold_set` — Set low-stock threshold
* `/qm_threshold_clear` — Clear threshold
* `/qm_digest_now` — Trigger digest
* `/qm_trends` — Leadership trend view
* `/qm_supply_gaps` — Leadership shortage view
* `/qm_requisition_aging` — Leadership backlog view
* `/qm_monitored_items` — Leadership monitoring view

---

# 🔘 Requisition Panel Actions

* Claim
* Approve
* Reject
* Reopen
* Fulfill
* Close

These actions are role-gated and state-aware.

---

# 🧩 Workflow Overview

1. Member creates requisition
2. Panel is posted to logistics channel
3. Members or logistics may claim
4. Leadership approves or rejects
5. Requisition may be reopened if rejected
6. Fulfillment occurs (Org or Private)
7. Requisition is closed

---

# 🛡️ Design Principles

* Slash-command-first UX (`/qm_` grouping)
* Structured, readable embeds
* Strong audit visibility
* Safe state transitions
* Operationally meaningful reporting
* Intelligence-aware outputs

---

# ✅ Current Status (Post Phase 6C)

* Reporting system complete
* Digest system operational
* Intelligence overlays implemented
* Requisition workflow stable
* Embed system hardened and cleaned

---

# 🧪 Admin Verification Checklist

Before production rollout:

* Commands synced and visible
* Role IDs configured correctly
* Channel IDs configured correctly
* Requisition panels post correctly
* Audit logs appear correctly
* Digest posts correctly
* Threshold alerts behave as expected
* Reports return paginated embeds
* Button permissions enforced properly

---

# 🔧 Phase 7 (Current Focus)

Phase 7 is the **audit, polish, and hardening phase**.

Focus areas:

* Audit integrity
* Error handling and UX clarity
* Edge-case stability
* Permission enforcement
* Performance safety
* Documentation completeness

---

# 📌 Future Enhancements

* Advanced analytics dashboards
* Expanded export functionality
* Enhanced catalog management
* Leaderboards (donors / fulfillers)
* Improved alert tuning
* Advanced requisition filtering/search

---

# 🏁 Summary

QuartermasterBot has evolved into a full logistics intelligence platform, providing:

* Structured inventory control
* Reliable requisition workflows
* Leadership-grade reporting
* Automated operational awareness

It is designed to support real organizational logistics operations at scale.
