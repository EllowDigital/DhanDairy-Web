<div align="center">

# DhanDiary Web

**The web companion to DhanDiary.**

Product information, download links and configured web services for the DhanDiary personal-finance app.

![React](https://img.shields.io/badge/React-2563EB?style=flat-square)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square)
![Vite](https://img.shields.io/badge/Vite-475569?style=flat-square)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-0D9488?style=flat-square)
![Netlify Functions](https://img.shields.io/badge/Netlify%20Functions-64748B?style=flat-square)

[Overview](#overview) · [Quick start](#quick-start) · [Configuration](#configuration) · [Deployment](#deployment)

</div>

---

## Overview

- Product and download pages with platform availability settings
- Responsive UI, social/search metadata and configured analytics
- Server-side API endpoints, including statistics

The repository is named `DhanDairy-Web`; the product brand is **DhanDiary**.

## Quick start

**Requirements:** Node.js 18.18+ · npm 9+.

```bash
git clone https://github.com/EllowDigital/DhanDairy-Web.git
cd DhanDairy-Web
git switch dev
npm ci
npm run dev
```

Open the local development URL printed in the terminal.

## Developer commands

| Command | Purpose |
| :--- | :--- |
| `npm run check` | Run configured project checks |
| `npm run build` | Build for production |
| `npm run preview` | Preview build |

See [package.json](package.json) for all scripts and dependencies. Work on `dev` and open a pull request into `main`.

## Configuration

Use `.env.example` and `.env.local.template` as configuration references. Keep private credentials server-side and authorize privileged requests on the server.

> **Security blocker:** the legacy statistics client reads `VITE_ADMIN_API_KEY`, which is exposed in the browser bundle. Do not use a frontend admin key for authorization. See [security issue #1](https://github.com/EllowDigital/DhanDairy-Web/issues/1); use server-validated user/session authentication before enabling privileged statistics. Do not use real financial data for testing.

## Deployment

Verify Netlify build and function deployment, canonical domain, download links, configured tags, consent and privacy disclosures. Do not publish user data or credentials.

## Contributing & license

Keep changes focused and include validation results. Follow [Contributing](CONTRIBUTING.md) and [Security](SECURITY.md); report vulnerabilities privately rather than exposing credentials or personal data.

See [LICENSE](LICENSE). Product branding, assets and project-specific code are not granted for open-source reuse unless expressly authorized; third-party dependencies retain their own licenses.

---

<div align="center">
<sub>Developed by <a href="https://github.com/EllowDigital">EllowDigital</a> · <a href="https://github.com/EllowDigital/DhanDairy-Web/issues">Project issues</a></sub>
</div>
