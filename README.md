# Nikesh Khatri

Software engineer in Kathmandu, Nepal. I build Django and React systems where "roughly right" is wrong: ledgers that have to balance, payroll that has to match tax law, and multi-tenant data that must never cross between customers.

**Open to remote backend and full-stack roles, and contract work.**

[nikeshkhatri.com.np](https://nikeshkhatri.com.np) · [LinkedIn](https://www.linkedin.com/in/nikesh-khatri-2b04582a9/) · [khatrinikace@gmail.com](mailto:khatrinikace@gmail.com)

| | |
| :--- | :--- |
| **Now** | Software Engineer at Goodwish Engineering, Lalitpur (since Aug 2024, contract since Jul 2026), plus two products of my own |
| **Strongest at** | Multi-tenant isolation, double-entry ledgers, payroll and tax rules, permission models |
| **Stack** | Python, Django, DRF, PostgreSQL, Celery, Redis · TypeScript, React, Next.js, NestJS · Docker, Caddy, GitHub Actions, Pytest, Playwright |
| **Education** | BSc CSIT, Prime College, Tribhuvan University (2020–2025) |

---

## Code you can read

### [Mero Pasal](https://github.com/nikace7/dokan) · [live](https://mero-pasal.online)
Multi-tenant SaaS for clothing shops in Nepal. Sole engineer, in production.
- Every shop is isolated by **PostgreSQL row-level security**: middleware sets the tenant per request, so a query that forgets its filter returns nothing instead of another shop's sales. Background jobs and support sessions cross tenants only through explicit, audited paths.
- Phone-first point of sale that tolerates outages, customer credit (*khata*) as a real ledger, an append-only stock ledger, VAT registers by the Nepali fiscal year, and a storefront per shop.
- 873 backend tests; CI enforces 80% coverage overall and **100% line and branch coverage** on pricing, sales, inventory writes and the calendar.
- Django, DRF, PostgreSQL, Celery, React, TypeScript, Docker, Caddy.

### [Lattice](https://github.com/nikace7/lattice) · [case study](https://nikeshkhatri.com.np/work/lattice)
Private document Q&A whose answers quote the exact passage they rely on.
- The server rejects any citation it did not retrieve and refuses an answer whose quote does not map back to the source file.
- Access is checked before pagination, so restricted documents never appear in a count or a search result.
- Runs fully local (E5 embeddings, a Qwen model through Ollama). 655 backend tests and an 80-case frozen retrieval evaluation that records its failures.
- Django, PostgreSQL with pgvector, Celery, React, TypeScript.

### [Svara](https://github.com/nikace7/svara) · [case study](https://nikeshkhatri.com.np/work/svara)
Bilingual (English and Nepali) voice assistants for visitor kiosks.
- Staff publish knowledge as an immutable release; a conversation searches only its pinned release, and the server checks every cited passage before any tool call runs.
- A kiosk's desired release is committed in the same transaction as the change that caused it, so no schedule change is lost. 409 automated tests plus a bilingual conversation evaluation.
- NestJS, Next.js, TypeScript, PostgreSQL, Redis.

### [Bayline](https://github.com/nikace7/bayline-parking) · [case study](https://nikeshkhatri.com.np/work/bayline)
Multi-tenant parking operations for car parks that take cash at the gate.
- Payment and exit are separate idempotent requests, so a retry after a dropped connection never charges twice. Receipt numbers are gapless because they are allocated inside the payment transaction.
- A PostgreSQL exclusion constraint stops two customers holding the same bay. Money is integer paisa throughout, with 610 backend tests.
- Django, DRF, PostgreSQL, React, TypeScript.

### [ParkBuddy](https://github.com/nikace7/parkbuddy)
Geospatial parking search and reservations with GeoDjango, PostGIS, Khalti payments and a PyTorch Nepali chatbot.

### [PCOS ultrasound classifier](https://github.com/nikace7/PCOS)
A TensorFlow/Keras CNN that screens pelvic ultrasound images.

---

## Private code

Most of these belong to clients or my employer, so the code stays private. Case studies are on [nikeshkhatri.com.np](https://nikeshkhatri.com.np).

- **Garment Manufacturing ERP** (my own, sole engineer). Built the full order-to-ledger chain and took it live in a factory in September 2026. Production data showed which modules were never used, so I removed about 32,000 lines and kept cutting, piece-rate pay, stock and deliveries posting to one double-entry ledger. Floor actions save offline and sync idempotently. 261 merged PRs.
- **[Scaelmedia Ops](https://nikeshkhatri.com.np/work/scaelmedia-ops)** (my own, sole engineer). Self-hosted cold outreach and client delivery for Scaelmedia, a Klaviyo retention agency, at $0 a month in software. Mail leaves only through Google Workspace and Microsoft 365 APIs over OAuth, behind a Cloudflare Tunnel, because a home IP sending on port 25 is blocklisted before the first email. No open or click tracking, and no links in the first email. Lead prep checks syntax and MX records without probing mail servers, keeps one contact per brand, and splits leads across 13 countries by track and time zone, tagging each with a compliance tier. A DNS audit grades SPF, DKIM, DMARC and the brand redirect, and the capacity planner refuses more than 25 sends per inbox a day. Docker Compose (Quickly, PostgreSQL, Ollama, cloudflared), Python.
- **Digital File Tracking System** (Goodwish). Replaced paper registries for a public enterprise: *Darta*, *Chalani* and *Tippani* workflows with strict departmental permissions and an audit trail.
- **Attendance & Payroll SaaS** (Goodwish). Multi-tenant attendance from ADMS terminals, payroll and Nepali tax rules.
- **SaaS Parking Platform** (Goodwish). Gate check-in and check-out, tariffs, Khalti payments and multi-tenant revenue reports.

---

## Notes

- [Tenant isolation with PostgreSQL RLS](https://nikeshkhatri.com.np/notes/tenant-isolation-postgres-rls): why ORM filters fail eventually, and how session variables and RLS policies make isolation the database's job.
- [A ledger-first ERP](https://nikeshkhatri.com.np/notes/ledger-first-erp): why accounting bolted onto invoices breaks under voids and credit notes, and how balanced journal entries make the trial balance the source of truth.
