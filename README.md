<p align="right"><a href="README.es.md">Español</a></p>

<div align="center">

# Linksgood

### Fast links, clean QR codes, optional accounts, and visible activity.

![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232a?style=for-the-badge&logo=react&logoColor=61dafb)
![Vite](https://img.shields.io/badge/Vite-646cff?style=for-the-badge&logo=vite&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-1f7a1f?style=for-the-badge&logo=nodedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-30557c?style=for-the-badge&logo=postgresql&logoColor=white)
![Anime.js](https://img.shields.io/badge/Anime.js-ea2b1f?style=for-the-badge&logo=javascript&logoColor=white)
![QR](https://img.shields.io/badge/QR_Codes-111827?style=for-the-badge&logo=qrcode&logoColor=white)

**Tags:** `link-shortener` · `qr-generator` · `typescript` · `react` · `postgresql` · `privacy-conscious` · `self-hosted`

</div>

---

## What It Is

Linksgood is a small, production-oriented link studio. It creates short links, readable long links, QR codes, and activity pages without forcing visitors through ads or an account wall.

The primary flow is intentionally low-friction:

1. Paste a destination URL.
2. Choose a short or long alias style.
3. Optionally customize alias, social title, description, and preview image.
4. Generate a clean link and QR code.
5. Review basic activity if you created the link with an owner key or while signed in.

Accounts are optional. A signed-in account adds history, session visibility, account-based QR downloads, and account-based activity access for links created while logged in.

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

## Product Principles

- **Fast first:** creating a link should feel instant.
- **No intrusive ads:** links redirect directly to the destination.
- **No hidden tracking page:** there is no intermediate browser fingerprinting screen before redirect.
- **Visible activity:** the creator can see server-side request activity for operational insight.
- **Optional identity:** login/register improves history and management, but does not block the core tool.
- **Secrets stay out of Git:** runtime secrets belong in environment files or a secret manager, never in this repository.

## Features

- Short links under `/s/<alias>`.
- Long, readable paths under `/go/<path>`.
- Custom aliases.
- QR SVG and PNG generation.
- Automatic preview metadata detection with anti-SSRF URL validation.
- Editable Open Graph style title, description, and image.
- Owner-key activity pages for newly generated links.
- Account history for signed-in users.
- Account-authenticated activity pages for older account links.
- Account session list and session revocation.
- Admin overview for links, visits, and users.
- Direct redirects for link and QR opens.
- Visit retention controlled by environment configuration.
- Responsive interface for phone, tablet, and desktop.
- Anime.js-enhanced load, hover, panel, and activity animations.

## Privacy Model

Linksgood records basic request metadata when a link or QR is opened. This is used for creator-visible activity, abuse diagnosis, and operational visibility.

Typical visit records may include:

- visited time,
- source (`link` or `qr`),
- public IP received by the proxy,
- user-agent,
- referrer,
- accepted language,
- minimal server/proxy delivery metadata.

It does **not** use a redirect interstitial to collect viewport, screen size, timezone, battery, sensors, or browser fingerprint data before sending the visitor to the destination.

## Tech Stack

| Layer | Stack |
| --- | --- |
| Frontend | React, TypeScript, Vite |
| Motion | Anime.js, Anime.js SplitText, CSS transitions |
| Icons | Lucide React |
| Backend | Node.js HTTP server, TypeScript |
| Database | PostgreSQL via `pg` |
| QR | `qrcode` |
| Build | Vite frontend build + TypeScript backend build |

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

Set the following variables in the process environment before starting Node.js. This checkout has no `.env.example` and `npm start` does not load an environment file on its own. Keep private values outside the repository.

Connection settings

| Variable | Purpose |
| --- | --- |
| `LINKS_PUBLIC_URL` | Base for generated links and QR codes. Defaults to loopback on the configured port. |
| `LINKS_DATABASE_URL` | PostgreSQL connection string. |
| `LINKS_APP_SECRET` | Random secret of at least 24 characters for sessions, owner keys and HMACs. |

Optional settings

| Variable | Default | Purpose |
| --- | ---: | --- |
| `LINKS_PORT` | `9827` | HTTP listen port. |
| `LINKS_SESSION_TTL_SECONDS` | `2592000` | Account session lifetime. |
| `LINKS_PASSWORD_ITERATIONS` | `210000` | PBKDF2 password hashing work factor. |
| `LINKS_RETENTION_DAYS` | `15` | Visit activity retention window. |

Do not commit real database URLs, secrets, tokens, cookies, or production environment files.

## Local Development

Use Node.js 22 or newer and a dedicated PostgreSQL database. The server applies `sql/schema.sql` during startup. Use an isolated environment with inbound access restricted. The process listens on `0.0.0.0` even when the generated URLs use loopback.

```bash
npm ci
npm run check
npm start
```

Open `http://127.0.0.1:9827/api/health` using the configured port. Look for `"ok":true`, then open `/` to create your first link.

Useful scripts:

```bash
npm run build          # Build backend and frontend
npm run typecheck      # Typecheck frontend and backend
npm run check          # JS syntax checks + typecheck + production build
npm start              # Run dist/server.js
```

## Deployment Notes

This project is designed for a plain systemd deployment behind a reverse proxy. The included deployment files are templates and should be adapted to the target host.

General runtime pattern:

1. Build the app.
2. Sync source, `public/`, `dist/`, `sql/`, and deploy templates to the server.
3. Provide the real environment through a protected environment file.
4. Restart the `links` service.
5. Verify `/api/health`.

## Security Notes

- Passwords are salted and hashed with PBKDF2.
- Session tokens are stored as HMAC hashes.
- Owner keys are stored as HMAC hashes.
- URL preview fetching rejects private, loopback, link-local, multicast, and unsafe hosts.
- HTTP responses for APIs use `cache-control: no-store`.
- Admin pages require an authenticated admin session.
- QR and redirect visits are recorded directly server-side.

## License

The code is available to read on GitHub. The repository does not include a license for the project. Use the code responsibly and only shorten links you are allowed to share.
