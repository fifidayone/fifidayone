# Nantipat Klabklai (`@fifidayone`)

**Full-Stack & Systems Engineer** based in Bangkok, Thailand (`UTC+7`) · B.Sc. Computer Science, KMITL.

I build fast, maintainable production web systems, rescue fragile AI-generated prototypes into deployable software, and engineer lean cloud infrastructure that keeps monthly bills predictable.

[Website (EN)](https://nantipat.com) · [เว็บไซต์ (TH)](https://nantipat.com/th) · [AI-App Rescue](https://nantipat.com/rescue) · [Email](mailto:contact@nantipat.com) · [Fastwork TH (LIVE)](https://fastwork.co/user/nantipatdev) · [Fastwork Global (2027)](https://fastwork.com/user/nantipat)

---

## Open Source

| Repository | Stars | What it does |
| :--- | :---: | :--- |
| [`aileron-protocol`](https://github.com/fifidayone/aileron-protocol) | **41★** | Deterministic system harness and ruleset for keeping AI coding agents disciplined on real repositories |
| [`pi-clinepass`](https://github.com/fifidayone/pi-clinepass) | **5★** | Published TypeScript npm package for live dollar-based cost & cap telemetry |
| [`svelte-edge`](https://github.com/fifidayone/svelte-edge) | **3★** | Monthly-maintained Svelte 5 & SvelteKit 3 architectural guidance for engineers and AI coding agents |

---

## Selected Production Systems

### [Sapwongnoi24 — Retail & Wholesale E-Commerce](https://nantipat.com/work/sapwongnoi24)
- **Architecture:** Isolated monorepo running Medusa v2.22.7 (`workerMode: shared`, Node 24.22.3) + custom standalone Next.js 16.4.6 / React 19.3 storefront.
- **Data:** AWS RDS PostgreSQL 18 (`db.t4g.micro`, 20 GB gp3, UTF8/C.UTF-8, `pg_trgm`) + native Redis 8 (192mb, AOF persistence across 4 Medusa modules).
- **Edge & Ops:** EC2 `t3.small` + CloudFront + Nginx 1.28.3 (fail-closed `X-Origin-Verify` + bcrypt `auth_basic`), Zero-SSH AWS SSM, and GitHub Actions -> S3 tarball releases with SHA-256 verification and atomic rollback.
- **Core Workflows:** 1,500-SKU UTF-8 BOM CSV importer (formula-injection guard), 3-tier wholesale pricing, Phone + Redis Lua OTP auth, 3-zone 77-province Thai shipping, idempotent QR payment webhooks (`processPaymentWorkflow`), and NBTC-compliant order SMS.
- **Verified Cloud Cost:** `~$33.62/mo` (`~฿1,126/mo` on 1-yr SP/RI, AWS Bangkok `ap-southeast-7`).

### Serverless Edge Web POS
- Rescued an unstable AI-generated POS prototype and rebuilt it cleanly on **Cloudflare Workers + D1 SQLite**.
- Barcode & wholesale tiered pricing, real-time stock deduction, cash/PromptPay QR checkout, and 80mm thermal receipt printing.
- Runs on the business owner's Cloudflare account with near-zero monthly hosting cost.

---

## Core Stack

- **Web & App:** TypeScript, Next.js, React, Svelte 5 / SvelteKit, Node.js, Tailwind CSS, Medusa v2
- **Data:** PostgreSQL 18, Redis 8, Cloudflare D1 / SQLite
- **Edge & Ops:** Cloudflare Workers/Pages, AWS (EC2, RDS, S3, CloudFront, SSM), Nginx, GitHub Actions CI/CD

---

## Work With Me

Available for contract engineering, AI-built app rescue, custom back-office/POS web apps, and cost-controlled production deployments.

- **Direct Inquiry:** [nantipat.com](https://nantipat.com) ([ภาษาไทย](https://nantipat.com/th))
- **Email:** `contact@nantipat.com`
- **Fastwork Thailand (Escrow — LIVE):** [fastwork.co/user/nantipatdev](https://fastwork.co/user/nantipatdev)
- **Fastwork Global (Opening early 2027):** [fastwork.com/user/nantipat](https://fastwork.com/user/nantipat)
