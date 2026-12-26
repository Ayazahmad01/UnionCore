<div align="center">
  <img src="docs/project-cover.svg" alt="UnionCore project cover" width="100%">
</div>

# UnionCore

**Accounting and client management workspace | Next.js · React · Supabase**

UnionCore brings client records, invoices, recorded payments, reports and tax-filing records into a single authenticated web interface.

![UnionCore project logo](public/logo.png)

## Workspace modules

| Module | Implementation |
| :--- | :--- |
| Dashboard | Reads client, invoice and payment records to display summary information. |
| Clients | Create and update client records and statuses. |
| Invoices | Create invoices, update statuses and produce PDF output with jsPDF. |
| Payments | Record payments against invoices and update invoice status. |
| Reports | Collect summary data and export spreadsheets with XLSX. |
| Tax | Store tax-filing records; not an automated legal/tax compliance guarantee. |

## Architecture

```mermaid
flowchart LR
  A[Next.js pages and React components] --> B[Supabase JS client]
  B --> C[Supabase Auth]
  B --> D[(Supabase database)]
  A --> E[PDF and spreadsheet export]
```

See `app/` for pages, `components/` for layout/navigation and `lib/supabaseClient.js` for the service client.

## Local development

```bash
git clone https://github.com/Ayazahmad01/UnionCore.git
cd UnionCore
npm ci
```

Configure a disposable Supabase project in a local, untracked `.env.local`:

```dotenv
NEXT_PUBLIC_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=YOUR_ANON_KEY
```

Use the browser/public anon key, not a service-role key. The code references `clients`, `invoices`, `payments`, `reports` and `tax_filings` tables. Database migrations or a schema export are not present in this checkout, so a complete clean database setup cannot be recreated from this repository alone.

```bash
npm run dev
# Open http://localhost:3000
```

`npm run build` is the available production-build script; `npm start` starts a previously built app.

## Verification and limitations

The package scripts and modules above were inspected; local build, database schema, access controls and runtime behavior were not independently tested. No automated test script is defined. Use test records only and configure Row Level Security and role/ownership protections before entering real client or accounting information. This is an application prototype, not accounting or tax advice. No production deployment was performed during this review.
