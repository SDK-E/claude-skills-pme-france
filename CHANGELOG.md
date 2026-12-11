# Changelog

All notable changes to this project are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- `PRIVACY.md` for the plugin and its skills, linking both MCP servers' policies.
- Plugin directory fields in `plugin.json`: `displayName`, `documentationUrl`, `supportUrl` and `privacyPolicyUrl`.

## [0.2.0] - 2026-12-11

### Added

- `mentions-facture-devis`: checks or drafts invoices, quotes and B2B terms of sale against French mandatory mentions, payment terms and late-payment rules.
- `facturation-electronique`: readiness diagnosis and dated action plan for the French e-invoicing and e-reporting mandate, with the 2026 penalties.
- `registre-rgpd`: GDPR Article 30 record entries, one per purpose, following the CNIL model.
- `transparence-ia`: EU AI Act Article 50 obligations and ready-to-use disclosure texts.
- Each of these skills opens every answer with a "practical guidance, not legal advice" notice and the date its sources were checked, and links every figure and deadline to its official source.

### Changed

- README: privacy section linking both MCP servers' policies.

## [0.1.0] - 2026-12-11

### Added

- `verifier-entreprise`: a sourced fact sheet on a French company from Sirene, RNE and BODACC (status, directors, insolvency proceedings, accounts filed).
- `veille-marches-publics`: open public tenders from the BOAMP with a go / no-go grid, plus awarded contracts and median prices from the DECP.
- Claude Code plugin marketplace (`sdk-pme-france`); the plugin also adds both public MCP servers (France companies, French public tenders), and one `.zip` per skill in each GitHub release, for upload in Claude.

[Unreleased]: https://github.com/SDK-E/claude-skills-pme-france/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/SDK-E/claude-skills-pme-france/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/SDK-E/claude-skills-pme-france/releases/tag/v0.1.0
