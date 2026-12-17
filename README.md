# www.timeperative.com

The website of TIMEperative, the time tracker for Windows and Android. It
replaces www.timely.you. The site answers on
www.timeperative.com; timeperative.com redirects there.

- **Pages:** Home (with News and releases), Download, Resources (with
  Features and Converters), Support; Privacy policy and Imprint in the footer. English at
  `/`, German at `/de/`, French at `/fr/`, Spanish at `/es/`.
- **Hosting:** Cloudflare Workers static assets, with a small Worker in front:
  the redirect to www, the download links, the macOS and iOS waitlist and the
  requests for a converter for SAP. Cloudflare recommends Workers over Pages for new sites
  (developers.cloudflare.com/workers/best-practices/workers-best-practices/,
  read 2026-10-18).
- **News:** written in Notion (TIMEperative > TIMEperative.com website >
  TIMEperative website content), built into the site when Status is Publish.
- **Design:** acustique, the TIMEperative brand (`CLAUDE.md`).

## How it fits together

| Path | What it is |
|---|---|
| `src/pages/en/**`, `src/pages/de/**` | The pages, one HTML file each, opening with a comment that holds the meta title, the meta description and the menu entry |
| `src/layout.html`, `src/i18n/*.json` | Header, footer and the strings around the pages |
| `src/static/` | Copied as is: stylesheets, the tokens from acustique, the fonts, the mark |
| `src/site.json` | Languages, menu, the release stores, the Worker routes, the support address |
| `src/worker.js` | timeperative.com to www; `/download/windows` and `/download/android`: a redirect to the newest installer the stores' update manifests name; `/waitlist`, `/sync-access` and `/converter-request`: a lead in the CRM |
| `data/`, `scripts/email-domains.mjs` | The email domain registry, which tells a work address from a public mailbox for `/converter-request`; you maintain `data/email-domains-overrides.json` and `data/email-domains-exclusions.json` ([data/README.md](data/README.md)) |
| `scripts/build.mjs` | Builds `dist/` and checks every page (one h1, headings in order, meta lengths, alt text, internal links) |
| `scripts/notion-news.mjs` | News and release articles from Notion into `content/news/notion/` |
| `.github/workflows/site.yml` | Build on every push; deploy from `main`, every three hours and on demand |
| `.github/workflows/email-domains.yml` | Refreshes the email domain registry every day and proposes the change as a pull request |

The download links never need a new build: the Worker reads `latest.json`
and `latest-android.json` from each store in `src/site.json` and sends the
visitor to the newest installer. The stores are TIMEperative/timeperative
(from 1 November 2026) and Acunomic/timeperative (today); whichever has the
newer release wins, so the move needs no change here. After the move, set
`releasePage` in `src/site.json` to the new store's release page.

## Run it on your PC (PowerShell)

Needs Node.js 22 or later.

```powershell
git clone https://github.com/TIMEperative/timeperative-website.git
Set-Location timeperative-website
npm ci
npm test
npm run build
npx wrangler dev        # then open http://localhost:8787
```

`npm run build -- --offline` builds without reading the stores. To pull the
news from Notion as well:

```powershell
$env:NOTION_TOKEN_SECRET = "<the connection's token>"
npm run news
npm run build
Remove-Item Env:NOTION_TOKEN_SECRET
```

## Deploy

Cloudflare Workers Builds deploys the production branch (`main`) on every
push: Cloudflare dashboard, Workers & Pages, timeperative-website, Settings,
Build. `npm ci` builds the site through the `prepare` script, so the default
deploy command `npx wrangler deploy` finds `dist/` whatever the build command
is. Its build variables (Settings, Builds, Variables and secrets) reach the
build only, never the running Worker: `NOTION_TOKEN_SECRET` (secret), the
token of the Notion connection "timeperative-website", includes the news;
`NOTION_TOKEN_KEY` (variable) is that connection's client ID, for reference.
The Odoo values below are runtime secrets and do not belong there.

News set to Publish in Notion needs a new build. The workflow `Site` rebuilds
and deploys every three hours and on demand once the repository has the
secrets `CLOUDFLARE_API_TOKEN` (template "Edit Cloudflare Workers"),
`CLOUDFLARE_ACCOUNT_ID` (the youserpath account, `5779eaed5862a07691b53c2e1bf453da`,
since 16 December 2026) and `NOTION_TOKEN_SECRET` (`NOTION_TOKEN`, the older
name, is used while the new one is missing).

To deploy by hand:

```powershell
npx wrangler login
npm run deploy
```

## The macOS and iOS waitlist and the TIMEperative.sync request

The macOS and iOS buttons open a waitlist form, and `/download/sync/` holds
the request for TIMEperative.sync (name, email, organisation; optionally the
Cloud Hub address, a GitHub user name and a message). For each, the Worker creates a lead in
the TIMEperative CRM through the JSON-2 API (`POST /json/2/crm.lead/create`).
It needs three secrets on the Worker; without them the form says it did not
work and asks people to write to support.

1. In the CRM, create a user for the website (an internal user with the
   Sales rights to create leads, nothing else), and an API key for it:
   its preferences, Account Security, New API Key.
2. Set the secrets (PowerShell, in this folder):

```powershell
npx wrangler secret put ODOO_URL       # https://erp.timeperative.com (without /odoo: the Worker adds /json/2/...)
npx wrangler secret put ODOO_DB        # timeperative
npx wrangler secret put ODOO_API_KEY   # the key from step 1
```

Optional: `ODOO_TEAM_ID` (sales team), `ODOO_COMPANY_ID`, `ODOO_TAG_IDS`
(comma-separated tag ids). The same can be set in the dashboard: Workers &
Pages, timeperative-website, Settings, Variables and Secrets (type Secret).

## Writing a news article

1. In Notion, add a row to TIMEperative website content: Kind News (or
   Release), Title and Title DE, Subtitle and Subtitle DE, Slug (English,
   lowercase, hyphenated), Published.
2. Write the article in English, then a heading 1 "Deutsch", then the
   German. French and Spanish pages show the English text. Use heading 2 and 3 inside; every image needs a caption, which
   becomes its alt text.
3. Set Status to Publish. The next build, at most three hours later, puts it
   on the site; run the workflow by hand for it to appear at once. Set
   Status to Withdrawn to take it down again.

A row that breaks a rule (meta title over 60 characters, meta description
over 155, a long dash, the sharp s in German, a name COPY-016 keeps off the site) is left out, and the workflow
log names it and the rule.

## Before a change is done

```powershell
npm test
npm run build
node ..\acustique\checks\run.mjs --root .
```
