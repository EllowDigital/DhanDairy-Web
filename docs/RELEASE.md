# Release checklist

The repositories are public, but security remediation is incomplete. Do not deploy privileged statistics before authorization is independently verified.

- Rotate the previously exposed admin key and remove it from Netlify build scopes.
- Review all branches, tags, issues, pull requests, release assets and prior deployed bundles for credentials; review service access logs.
- Implement server-verified administrator identity and authorization before re-enabling statistics.
- Test unauthenticated and non-admin access to every endpoint; prevent caching of sensitive responses.
- Verify third-party asset rights, privacy disclosures and deployment configuration.
- Run npm ci, npm run check and npm run build. Verify public pages and download links on a preview.
- Review security issue #1 before closing it.

See the separate mobile project's security issue #54 for app-side work.
