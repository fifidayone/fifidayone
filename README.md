# Nantipat Klabklai (`@fifidayone`)

Full-Stack & Systems Engineer in Bangkok (UTC+7). B.Sc. Computer Science, KMITL.

I build web applications, fix and harden codebases generated with AI tools, and set up low-cost cloud infrastructure on Cloudflare and AWS.

[nantipat.com](https://nantipat.com) · [ภาษาไทย](https://nantipat.com/th) · [contact@nantipat.com](mailto:contact@nantipat.com) · [LinkedIn](https://www.linkedin.com/in/nantipat) · [Fastwork TH](https://fastwork.co/user/nantipatdev)

## Open Source

| Repository | Stars | Notes |
| :--- | :---: | :--- |
| [`aileron-protocol`](https://github.com/fifidayone/aileron-protocol) | 41 | Ruleset and execution harness for AI coding agents |
| [`pi-clinepass`](https://github.com/fifidayone/pi-clinepass) | 5 | TypeScript npm package for live usage and cap telemetry |
| [`svelte-edge`](https://github.com/fifidayone/svelte-edge) | 3 | Maintained Svelte 5 and SvelteKit 3 reference guide |

## Production Work

### [Sapwongnoi24 (Retail & Wholesale E-Commerce)](https://nantipat.com/work/sapwongnoi24)
- Isolated monorepo: Medusa v2.22.7 (`workerMode: shared`, Node 24.22.3) and custom standalone Next.js 16.4.6 / React 19.3 storefront.
- Data layer: AWS RDS PostgreSQL 18 (`db.t4g.micro`, 20 GB gp3, `UTF8/C.UTF-8`, `pg_trgm`) and native Redis 8 (192mb, AOF across 4 Medusa modules).
- Edge and deployment: EC2 `t3.small`, CloudFront, Nginx 1.28.3 (fail-closed `X-Origin-Verify`, bcrypt `auth_basic`), Zero-SSH via AWS SSM, and GitHub Actions releasing SHA-256 verified tarballs to S3 with atomic rollback.
- Business logic: 1,500-SKU UTF-8 BOM CSV importer with formula-injection guards, 3-tier wholesale pricing, Phone + Redis Lua OTP auth, 3-zone 77-province Thai shipping, idempotent QR payment webhooks (`processPaymentWorkflow`), and NBTC-compliant order SMS.
- Estimated AWS cost: ~$33.62/mo (~฿1,126/mo on 1-yr SP/RI in `ap-southeast-7`).

### Serverless Edge Web POS
- Rebuilt an unstable AI-generated POS prototype on Cloudflare Workers and D1 SQLite.
- Barcode and wholesale pricing, real-time stock deduction, cash/PromptPay QR checkout, and 80mm receipt printing.
- Runs directly on the shop owner's Cloudflare account with minimal hosting overhead.

## Stack

TypeScript, Next.js, React, Svelte 5 / SvelteKit, Node.js, Medusa v2, PostgreSQL 18, Redis 8, Cloudflare Workers / D1, AWS (EC2, RDS, S3, CloudFront, SSM), Nginx, Docker, GitHub Actions, Playwright.

## Contact

Available for contract engineering, codebase debugging, web applications, and cloud setup.

- Website: [nantipat.com](https://nantipat.com) ([TH](https://nantipat.com/th))
- Email: `contact@nantipat.com`
- Fastwork Thailand (Escrow): [fastwork.co/user/nantipatdev](https://fastwork.co/user/nantipatdev)
- Fastwork Global: [fastwork.com/user/nantipat](https://fastwork.com/user/nantipat)
