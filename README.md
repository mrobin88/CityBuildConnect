# Build Connect

A two-sided hiring platform for the construction trades, built because the existing options are either a general job board that ignores union locals, apprentice years, and certification expiry, or an enterprise construction suite priced for general contractors with a safety department.

**The problem:** a worker with a valid OSHA 30, an expired scaffold card, and four years of documented job sites has no portable way to show that to an employer. An employer hiring apprentices has no way to verify any of it before a start date.

**What it does:** worker profiles carry certifications with expiry and document uploads, job-site history, and a work portfolio. Employers post jobs and move applicants through a real pipeline. Messaging stays locked until both sides opt in, so neither party gets cold-pitched.

**Built by [Matthew Robin](https://github.com/mrobin88)** — Next.js 14, TypeScript, Prisma, PostgreSQL, Azure.

---

## Scope

| Area | What it covers |
| --- | --- |
| Worker profiles | Trade, apprentice year, union local, total hours, availability, public/private visibility |
| Certifications | Name, issuing body, issue and expiry dates, document upload, verification flag |
| Work history | Job sites with company, role, dates, and notes in resume form |
| Portfolio | Photos and descriptions of completed work, linked to a job site |
| Employer profiles | Company name, license number, project types, logo |
| Job postings | Trade, location, hours per week, start date, open slots, draft/open/closed status |
| Applications | Pending, interested, interview, offer, hired, declined, withdrawn |
| Messaging | Threaded conversations, unlocked only when both parties are engaged |
| Accounts | Email verification, password reset, NextAuth with Prisma adapter |

---

## Architecture

```
src/app/            Next.js 14 App Router
  (app)/            Authenticated shell: worker, employer, admin, profiles
  api/              26 route handlers
  login, signup,    Auth flows with email verification and reset
  verify-email,
  forgot-password
src/components/     Worker, employer, message, and layout components
src/lib/            Auth, storage, mail, validation
prisma/             13 models, seed script, migrations
```

**Stack** — Next.js 14 (App Router), React 18, TypeScript, Prisma 5, PostgreSQL, NextAuth, Azure Blob Storage, Nodemailer.

**Hosting** — Azure App Service on Linux with Next.js standalone output, Azure Database for PostgreSQL Flexible Server, and a GitHub Actions pipeline that runs migrations before deploy. The full deployment decision record is in [`docs/azure-deployment-writeup.md`](docs/azure-deployment-writeup.md).

---

## Engineering notes

**Role separation is enforced at the route layer.** Worker, employer, and admin surfaces are separate route groups with middleware checks, not one dashboard with hidden buttons. A worker cannot reach employer endpoints by guessing a URL.

**Messaging requires mutual engagement.** The conversation route checks that both the worker and the employer have an active relationship before returning a thread, and the UI greys out the compose control when the condition is not met. This was deliberate: unsolicited employer outreach to workers is the failure mode that kills trust in hiring platforms.

**Uploads are separated by owner and type.** Profile photos, certification documents, and portfolio images each have their own route and storage path, so a signed URL for one class of file cannot be used to fetch another.

**Account security is complete, not stubbed.** Email verification, password reset, and resend-verification flows all run through branded transactional email with expiring tokens.

---

## Local setup

Requires Node 20+ and Docker for the local database.

```bash
npm install
cp .env.example .env      # set DATABASE_URL and mail credentials
npm run db:init           # start Postgres, push schema, seed
npm run dev
```

App runs at `http://localhost:3000`.

### Scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Development server |
| `npm run build` | Production build |
| `npm run lint` | ESLint |
| `npm run db:up` / `db:down` | Start or stop the local Postgres container |
| `npm run db:init` | Start database, push schema, seed |
| `npm run db:migrate` | Create and apply a migration |
| `npm run db:deploy` | Apply existing migrations (used in CI) |
| `npm run email:test` | Send a test transactional email |
