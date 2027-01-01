<p align="right"><a href="README.es.md">Español</a></p>

# Linksgood

Linksgood shortens a URL, generates a QR code and tells you how each visit started. I tried both routes, then tried to reuse the same alias for another destination. In a separate test I restarted the database and checked which link was still there.

## Product Principles

- **Fast first:** creating a link should feel instant.
- **No intrusive ads:** links redirect directly to the destination.
- **No hidden tracking page:** there is no intermediate browser fingerprinting screen before redirect.
- **Visible activity:** the creator can see server-side request activity for operational insight.
- **Optional identity:** login/register improves history and management, but does not block the core tool.

## Create a link and check its destination

### 1. Choose a short alias

Select **Corto**, paste a public URL you control into **Link de destino**, then select **Preview**. Expand **Personalizar alias, título e imagen** and enter `prueba-local` under **Alias opcional**. I used `https://example.invalid/demo` with simulated DNS and preview HTML. That address is a test fixture. Use your own reachable page for a live preview.

![Short link form with the sample alias, detected title and preview text](docs/alias.png)

### 2. Check both ways to open the link

Select **Generar link**. The creation request returned 201. In a 390 px viewport the result wrapped onto two lines. **Copiar** gives you the short link. **Ver QR** displays the code and **PNG** saves it. The port in this capture belonged to a temporary test server.

![Mobile result showing the complete local link and the copy, activity, QR and PNG actions](docs/mobile-link.png)

The 1024 × 1024 download decoded to `/q/s/prueba-local` on the local server. The copied link used `/s/prueba-local`. A HEAD request checked the destination without recording a visit. A GET on each route returned 302 with the same `Location`. The activity log distinguished one `link` visit and one `qr` visit. The test client did not follow either redirect.

### 3. Handle an alias conflict

Creating another link with that alias and a different destination returned 409 and displayed `Ese alias ya está en uso.` A new HEAD request confirmed that the first destination was intact. Choose a different alias to keep both links. A request for an alias that had never been created returned 404.

![The second destination and the alias already in use message next to the submit button](docs/alias-conflict.png)

The screenshots come from a guest session using the application server and an in-memory SQLite adapter for storage. The preview was simulated. Accounts and administration were outside this walkthrough.

### 4. Verify persistence with PostgreSQL

A separate API test started with an empty PostgreSQL 17.12 database. The original schema created six tables. After creating the link, the test stopped both processes and restarted the database. A fresh connection found the same row before the application started again. A duplicate alias triggered PostgreSQL `23505` and the API returned 409. A subsequent lookup still returned the original destination. This run also used simulated DNS and preview HTML for the test address.

To rule out a result held in the application’s memory, I queried the row through a new connection before starting the application again.

| Stage | API response | PostgreSQL readback |
| --- | --- | --- |
| Create `prueba-local` | 201 | One active row with the original destination. |
| Restart the database | Application still stopped | The same row with the same identifier and creation time. |
| Try to reassign the alias | 409 | One row. The `UNIQUE (alias_path)` constraint rejected the change. |

## Features

- Short links under `/s/<alias>`.
- Long, readable paths under `/go/<path>`.
- Custom aliases.
- QR SVG and PNG generation.
- Automatic preview metadata detection with anti-SSRF URL validation.
- Editable Open Graph style title, description, and image.

- As a guest, keep the owner key private. It gives you access to the activity for the link.

- Account history for signed-in users.
- Account-authenticated activity pages for older account links.
- Account session list and session revocation.
- Admin overview for links, visits, and users.
- Direct redirects for link and QR opens.
- Visit retention controlled by environment configuration.
- Responsive interface for phone, tablet, and desktop.
- Anime.js-enhanced load, hover, panel, and activity animations.

## Privacy

The server records visit activity. Redirection skips any intermediate screen that would query the visitor’s screen dimensions, time zone or sensors.

### Fields a visit can contain

- Visited time.
- Source (`link` or `qr`).
- Public IP received by the proxy.
- User-agent.
- Referrer.
- Accepted language.
- Minimal server/proxy delivery metadata.

## Technology and files

| Component | Where to look |
| --- | --- |
| Responsive interface with React, TypeScript, Vite, Lucide React and Anime.js | [Application](frontend/main.tsx) and [styles](frontend/styles.css) |
| Built assets and account, administration and activity panels | [Public directory](public/) |
| Node.js HTTP server and QR generation with `qrcode` | [Source](server.ts) and local build output `dist/server.js` |
| PostgreSQL via `pg` | [Database schema](sql/schema.sql) |
| Service and reverse proxy | [systemd template](deploy/links.service) and [proxy configuration](deploy/007-links.conf) |

## Project Structure

```text
linksgood/
├── frontend/
│   ├── main.tsx       # React app
│   └── styles.css     # Source styles
├── public/
│   ├── app.js         # Built frontend bundle
│   ├── styles.css     # Built CSS
│   ├── account.js     # Account dashboard behavior
│   ├── admin.js       # Admin dashboard behavior
│   ├── stats.js       # Activity dashboard behavior
│   └── anime.esm.min.js
├── sql/
│   └── schema.sql
├── deploy/
│   ├── links.service
│   └── 007-links.conf
├── server.ts          # Backend source
├── dist/server.js     # Compiled backend
└── README.md
```

## Environment

Set the variables in the process environment before starting Node.js. This checkout has no `.env.example` file. `npm start` does not load an environment file on its own. Keep private URLs, secrets, cookies and tokens out of Git.

| Variable | Purpose | Default |
| --- | --- | --- |
| `LINKS_DATABASE_URL` | PostgreSQL connection string | Required |
| `LINKS_APP_SECRET` | Random secret of at least 24 characters for sessions, owner keys and HMACs | Required |
| `LINKS_PUBLIC_URL` | Base URL for generated links and QR codes | Loopback on the configured port |
| `LINKS_PORT` | HTTP port | `9827` |
| `LINKS_SESSION_TTL_SECONDS` | Session lifetime | `2592000` |
| `LINKS_PASSWORD_ITERATIONS` | PBKDF2 iterations | `210000` |
| `LINKS_RETENTION_DAYS` | Days to retain visit records | `15` |

## Local development

Use Node.js 22 or newer and a dedicated PostgreSQL database. The server applies `sql/schema.sql` during startup. Use an isolated environment with inbound access restricted. The process listens on `0.0.0.0` even when the generated URLs use loopback.

```bash
npm ci
npm run check
npm start
```

Open `http://127.0.0.1:9827/api/health` using the configured port. Look for `"ok":true`, then open `/` to create your first link. `npm run check` checks syntax, runs `npm run typecheck` and calls `npm run build` to compile the server and interface.

### Project commands

```bash
npm run build          # Build backend and frontend
npm run typecheck      # Typecheck frontend and backend
npm run check          # JS syntax checks + typecheck + production build
npm start              # Run dist/server.js
```

## Deployment and controls

This project is designed for a plain systemd deployment behind a reverse proxy. The included deployment files are templates and should be adapted to the target host.

1. Build the app.
2. Sync source, `public/`, `dist/`, `sql/`, and deploy templates to the server.
3. Provide the real environment through a protected environment file.
4. Restart the `links` service.
5. Verify `/api/health`.

## Security Notes

The code uses salted PBKDF2 for passwords and HMAC for owner keys and sessions. It validates preview destinations, restricts the admin dashboard and sends `Cache-Control: no-store` on API responses. The link test used a local environment and sample data. Accounts and external deployment were outside the test.

## License

The code is available to read on GitHub. The repository does not include a license for the project. Use the code responsibly and only shorten links you are allowed to share.
