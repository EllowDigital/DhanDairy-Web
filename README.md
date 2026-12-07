<div align="center">

# DhanDiary Web

**The official web companion to DhanDiary.**

Product information, downloads, support and documentation for the offline-first personal finance app.

[![Website](https://img.shields.io/badge/Website-DhanDiary-2563EB?style=for-the-badge)](https://dhandiary.netlify.app/)
[![Mobile app](https://img.shields.io/badge/Mobile%20app-GitHub-24292f?style=for-the-badge)](https://github.com/EllowDigital/DhanDiary)

![MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)
![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square)
![Netlify](https://img.shields.io/badge/Netlify-00AD9F?style=flat-square)

[Overview](#overview) · [Development](#development) · [Security](#security) · [Contributing](#contributing)

</div>

## Overview

- Product pages, Android downloads, release information and support resources.
- Responsive React UI, search metadata and configured analytics.
- Netlify Functions for statistics; privileged statistics are unavailable until secure authorization is implemented.

The repository name is `DhanDairy-Web`; the product name is **DhanDiary**. The mobile application is maintained separately in [DhanDiary](https://github.com/EllowDigital/DhanDiary).

## Development

Use Node.js 22 and npm. Start with the public website only; no production services are necessary.

```bash
git clone https://github.com/EllowDigital/DhanDairy-Web.git
cd DhanDairy-Web
git switch dev
npm ci
npm run dev
```

- `npm run check`: formatting, lint and TypeScript.
- `npm run build`: production build.
- `npm run preview`: preview the compiled frontend.

The frontend is in `src/`, static assets in `public/`, and server functions in `netlify/functions/`. Use the sample environment templates for local configuration and synthetic data.

## Security

Treat browser code and all `VITE_*` variables as public. Never put database credentials or admin secrets in frontend configuration. The legacy browser-key statistics flow is disabled pending authenticated, authorized backend access. See [issue #1](https://github.com/EllowDigital/DhanDairy-Web/issues/1), [security policy](SECURITY.md) and [release checklist](docs/RELEASE.md).

Review historical credentials and rotate exposed keys through the service provider. Public source does not grant access to production systems or personal financial records.

## Contributing

Use `dev` for development and `main` for reviewed releases. Read [CONTRIBUTING.md](CONTRIBUTING.md), [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) and [ROADMAP.md](ROADMAP.md).

## License

EllowDigital-owned project code is released under the [MIT License](LICENSE). Third-party assets and dependencies retain their applicable licenses. Official trademarks, branding and hosted services are not granted by the source code license. See [NOTICE.md](NOTICE.md).

<div align="center">
<sub>Maintained by <a href="https://github.com/EllowDigital">EllowDigital</a></sub>
</div>
