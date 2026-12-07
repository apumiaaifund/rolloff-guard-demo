[![M8ven Score](https://m8ven.ai/badge/mcp/apumiaaifund/rolloff-guard-demo)](https://m8ven.ai/mcp/apumiaaifund/rolloff-guard-demo?s=readme)

---
project: rolloff-guard
category: Vertical B2B SaaS & Roll-Off Dumpster Overage Engine
verified: true
_synthetic: false
preservation: 100.0%
---

# RollOffGuard — Deterministic Dumpster Weight-Overage & Turnaround Engine

**RollOffGuard** is a turnkey vertical SaaS & Go-To-Market kit built for **Independent US Roll-Off Dumpster Rental Operators** ($199/month per fleet flat-rate pricing model).

## Core Architecture (Zero-Float Tonnage & Demurrage Precision)
* **`app/overage_engine.py`**: 28-digit `Decimal` landfill weight-ticket auditor (exact pound-to-ton integer math — eliminates IEEE 754 float drift on overage & daily demurrage billing).
* **`app/main.py`**: Fleet container turnaround tracker (`EMPTY_IN_YARD`, `ON_SITE_ACTIVE`, `OVERDUE_PICKUP`) & automated overage surcharge invoice generator.
* **`db/schema.sql`**: PostgreSQL / Supabase multi-yard container & landfill ticket schema.
* **`docs/FAQ_AND_TROUBLESHOOTING.md`**: Buyer self-help handbook & US landfill weight-ticket reconciliation guide.
* **`tests/`**: Pytest deterministic verification suite.
