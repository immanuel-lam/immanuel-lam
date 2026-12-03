# immanuel lam

i’m a cybersecurity student at uts who can’t stop building. currently building [platform](https://platformtransit.com), a sydney transit app, and exploring where ai and security collide. outside uni, i run a homelab, teach myself offensive security, and make things with esp32s. when the laptop closes, i’m out with a camera.

[portfolio](https://immanuellam.dev) · [linkedin](https://www.linkedin.com/in/addimmanuellam)

### security research

- **[CVE-2026-137431](https://www.cve.org/CVERecord?id=CVE-2026-137431)** · keycloak · a `?`-prefixed `redirect_uri` parameter bypasses the forbidden oidc parameter check, enabling login csrf / account confusion (moderate)
- **[GHSA-9m5m-cr24-m367](https://github.com/lxc/incus/security/advisories/GHSA-9m5m-cr24-m367)** · incus · restricted tls certificates keep access to renamed or deleted projects, part of a critical certificate trust advisory (co-credited finder)
- **[GHSA-4j59-4pqh-f3qm](https://github.com/lxc/incus/security/advisories/GHSA-4j59-4pqh-f3qm)** · incus · a restricted project can plant image content that other projects run (high, co-credited finder)
- **[ntfy v2.38.2](https://github.com/binwiederhier/ntfy/releases/tag/v2.38.2)** · ntfy · per-ip rate limit and login limit bypass through `X-Forwarded-For` (credited in release notes)
