# Changelog

All notable changes to the `TheClairvoyantBeing` profile repository are documented here.

## [1.0.0] - 2026-12-22
### Added
- Automated Markdown structure and policy check step in `.github/workflows/links.yml` verifying all 6 featured public repos are linked and zero plaintext emails or vetoed/excluded repos appear.
- Version column and updated capability highlights in `README.md` aligned with `DocuMind v0.2.0`, `ecommerce-return-policy-agent v0.2.0`, `noteweave v1.0.0`, `whiteout-encyclopedia v1.1.0`, `sentimentscope-sentiment-analysis v0.2.0`, and `helix-os v0.2.0`.
- `CHANGELOG.md` documenting profile releases.

### Changed
- Scoped HTTP `403`/`999` bot-block override in `.github/workflows/links.yml` strictly to `linkedin.com` hosts (`netloc == "linkedin.com" or netloc.endswith(".linkedin.com")`).
- SHA-pinned `actions/checkout` (`v4.4.0`) and `actions/setup-python` (`v5.6.0`) in `.github/workflows/links.yml`.

### Security
- Kept `permissions: contents: read` on the link-check workflow and zero plaintext personal email addresses in `README.md`.
