---
marp: true
paginate: true
theme: default
---

# B4 · Executive Counterpart Negotiation Deck — Fotocopiadora SyP

> **Versión en español:** [../04-presentacion-contraparte.md](../04-presentacion-contraparte.md)  
> **Linked Proposal:** [`03-technical-proposal-v1.0.md`](03-technical-proposal-v1.0.md) · **Date:** `2026-11-30` · **Variant B** (`120` users, `30` concurrent, `2` Neiva branches).

---

## Slide 1 · Declared Negotiation Strategy (Interest-Based / Harvard Method)

- **Meeting Objective:** Validate scope, `ANS-01` (`99.5 %`), Year-1 budget (`$64,696,408 COP` VAT incl.), and `12.0`-week schedule with **Fotocopiadora SyP** before issuing `v1.1` (`B5`/`B7`).
- **Ideal Position:** Approve full `v1.0` scope (`30/30/25/15` milestones, `12`-week CPM, `12` months SLA support, `ANS-01 = 99.5 %`).
- **Minimum Acceptable Zone:** Adjust schedule up to `-1` week via prioritization or tweak quote validity/payment split without weakening security (`TLS 1.3`, `BCrypt`, isolated `[N5]`, S3 `[N6]`) or dropping below cost + technical reserve (`$46,211,720 COP`).
- **BATNA:** Phased Phase-1 MVP delivery (Catalog + Quoter only at `H1`–`H2`) keeping client spend within financial ceiling.

---

## Slide 2 · Business Problem Across Both Neiva Branches

- Scattered manual quotes via WhatsApp cause printer/toner compatibility errors and tax mistakes.
- Duplicate risk on monthly B/W & color machine counter readings (`reporte_contador`).
- Lack of immutable record retention (`Law 527/1999`) and zero automated off-site encrypted backups.

---

## Slide 3 · Concrete Business Benefits

- Enforced `compatibilidad_producto` M:N checks + server-side `subtotal + 19 % VAT` (`Law 1480/2011`).
- Unique `uk_rep_usuario_eq_mes` index guaranteeing one monthly counter report per machine.
- `100 %` client-owned software (`Law 23/1982` + DNDA), `0 %` copyleft, `$0` client PC replacement (`[N1]`/`[N2]` excluded).

---

## Slide 4 · 7-Node Solution & Verified Cloud Savings

- **DigitalOcean `[N4]`/`[N5]` + Backblaze B2 `[N6]` + Cloudflare `[N3]` + UptimeRobot `[N7]`** saves **`$410,240 COP` over 36 months** vs. AWS Lightsail + Cloudflare R2 (`B1`).

---

## Slide 5 · Investment Summary & Variant B Cap Compliance

- **Year 1 (`19 %` VAT incl.):** **`$64,696,408 COP`** (`$5,303,592 COP` below `$70M` ceiling).
- **Years 2 & 3 (`19 %` VAT incl.):** `$12,252,408 COP / yr` · **36-Month Client TCO:** **`$89,201,224 COP`**.

---

## Slide 6 · 12-Week Critical Path & Milestone Payments

- Critical Path: `T01 → T02 → T04 → T05 → T06 → T09 → T10 → T11 → T12` (`12.0` weeks).
- Milestones: `H1` (`30 %`), `H2` (`30 %`), `H3` (`25 %`), `H5` (`15 %`).

---

## Slide 7 · Risk Reserve (`$3,225,000 COP`) & SLAs

- `6` quantified risks (`SUM(P × I) = 7.50 %` of base subtotal) + `6`-month defect warranty + `ANS-01`–`ANS-04`.

---

## Slide 8 · Anticipated Client Objections & Responses (`4` Scenarios)

1. *"Merge DB and App into one cheaper server?"* — Exposes data tier and blocks independent restarts; separated architecture still stays `$5.30M` under the `$70M` cap.
2. *"30 % upfront feels high before seeing DB?"* — Counter-offer: `20 %` at signing + `10 %` upon Week-3 DB/prototype delivery (`B5` candidate).
3. *"Vendor lock-in if we change cloud or dev team?"* — Full source IP assignment, standard Docker + `PostgreSQL 16`, `0 %` copyleft, full SQL/CSV exit portability (`B6` #14).
4. *"Must we buy new branch computers?"* — No; `[N1]` and `[N2]` are explicitly excluded (`$0`).

---

## Slide 9 · Why This Technical Proposal Beats Unspecified Quotes

- Zero forced hardware brands (`A2`), explicit end-loaded `19 %` VAT (`A6`/`B2`), and cross-provider resilience (DigitalOcean + off-site Backblaze B2).

---

## Slide 10 · Next Steps Toward `v1.1` (Day 3)

1. Hold validation session (`B5`) documenting `>= 4` classified client suggestions (including `>= 1` technical rejection).
2. Propagate approved parameter changes into `B2`, `B6`, and final proposal `v1.1` (`B7`).
