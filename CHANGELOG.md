# Changelog

## [0.4.4](https://github.com/metaneutrons/meldung/compare/v0.4.3...v0.4.4) (2026-12-17)

### Bug Fixes

- **deps:** bump framer-motion from 14.14.0 to 15.0.2 ([#94](https://github.com/metaneutrons/meldung/issues/94)) ([19c567d](https://github.com/metaneutrons/meldung/commit/19c567d5fdf7b36dd2aae838c087b4e6f924236f))
- **deps:** bump googleapis/release-please-action from 5.0.0 to 5.0.2 in the github-actions-minor-patch group ([#92](https://github.com/metaneutrons/meldung/issues/92)) ([128bfc7](https://github.com/metaneutrons/meldung/commit/128bfc746d9e088d6effda4fd8cb3db4fd75fc46))
- **deps:** bump library/node from `f3690d9` to `115c028` ([#95](https://github.com/metaneutrons/meldung/issues/95)) ([1c77983](https://github.com/metaneutrons/meldung/commit/1c77983199e294b8ecb8af83aa33e94dcfa739b7))
- **deps:** bump the npm-minor-patch group across 1 directory with 10 updates ([#99](https://github.com/metaneutrons/meldung/issues/99)) ([ba78146](https://github.com/metaneutrons/meldung/commit/ba78146b4e11b5dc15fa22b22df09fa88981aaa8))
- **deps:** bump vite from 8.3.5 to 8.4.4 ([#96](https://github.com/metaneutrons/meldung/issues/96)) ([dba596c](https://github.com/metaneutrons/meldung/commit/dba596c55d8e5f8471acbed13605803258cd2ede))
- **deps:** override semver to patched releases for GHSA-rfgr-cjwv-66j6 ([#98](https://github.com/metaneutrons/meldung/issues/98)) ([edd67ad](https://github.com/metaneutrons/meldung/commit/edd67ad429b36681d9d6ddd46c70bc9ec36a8aa1))

## [0.4.3](https://github.com/metaneutrons/meldung/compare/v0.4.2...v0.4.3) (2026-12-09)

### Bug Fixes

- **deps:** bump cross-spawn from 7.0.6 to 7.1.2 ([#91](https://github.com/metaneutrons/meldung/issues/91)) ([b5473c3](https://github.com/metaneutrons/meldung/commit/b5473c30e760189b6b14b33bd3aebed0d9b04e08))
- **deps:** bump library/node from `01d566e` to `873f586` ([#87](https://github.com/metaneutrons/meldung/issues/87)) ([8525aab](https://github.com/metaneutrons/meldung/commit/8525aab5db53ce891e3f516b92e0048ffafe239b))
- **deps:** bump library/node from `873f586` to `f3690d9` ([#90](https://github.com/metaneutrons/meldung/issues/90)) ([648119d](https://github.com/metaneutrons/meldung/commit/648119de281e517fcb5142a40f183ca9abfd26fd))
- **deps:** bump the github-actions-minor-patch group across 1 directory with 3 updates ([#88](https://github.com/metaneutrons/meldung/issues/88)) ([e8c237c](https://github.com/metaneutrons/meldung/commit/e8c237c31abbc6550cfc7e495c149977d0040ad0))
- **deps:** bump the npm-minor-patch group with 10 updates ([#85](https://github.com/metaneutrons/meldung/issues/85)) ([916f597](https://github.com/metaneutrons/meldung/commit/916f597c0b40c1274441355ddcc2579d001bff7a))

## [0.4.2](https://github.com/metaneutrons/meldung/compare/v0.4.1...v0.4.2) (2026-11-25)

### Bug Fixes

- **deps:** update Postgres.js to 4.1.1 ([#77](https://github.com/metaneutrons/meldung/issues/77)) ([fb56351](https://github.com/metaneutrons/meldung/commit/fb56351b6a425dc480fcd9fa5bd5964c99bab9dd))

## [0.4.1](https://github.com/metaneutrons/meldung/compare/v0.4.0...v0.4.1) (2026-10-24)

### Bug Fixes

- **deps:** update nodemailer to 10.2.1 for three address parser advisories ([#61](https://github.com/metaneutrons/meldung/issues/61)) ([cb118e0](https://github.com/metaneutrons/meldung/commit/cb118e04afb30fca7cabb837c478852eb9a0973b))
- **docker:** pull the base image from mirror.gcr.io ([#64](https://github.com/metaneutrons/meldung/issues/64)) ([30a1f48](https://github.com/metaneutrons/meldung/commit/30a1f48f0c4f6cb9025d36055a337796c690119d))

## [0.4.0](https://github.com/metaneutrons/meldung/compare/v0.3.0...v0.4.0) (2026-10-09)

### ⚠ BREAKING CHANGES

- **triage:** the webhook and audit field estimatedRecords becomes affectedPersons
- **triage:** ticket and e-mail titles now start with the priority level
- **triage:** Znuny/OTOBO tickets take their priority from the level unless priority is set, before every ticket defaulted to 3 normal

### Features

- **summary:** make the emergency number tappable ([#55](https://github.com/metaneutrons/meldung/issues/55)) ([5a91601](https://github.com/metaneutrons/meldung/commit/5a916014157d981177855374823955a0f005b029))
- **triage:** sort reports by a preliminary priority for the team ([2f307f4](https://github.com/metaneutrons/meldung/commit/2f307f4759395b5a3b8fc760f06560d4b2877f31))
- **triage:** the webhook and audit field estimatedRecords becomes affectedPersons ([2f307f4](https://github.com/metaneutrons/meldung/commit/2f307f4759395b5a3b8fc760f06560d4b2877f31))
- **triage:** ticket and e-mail titles now start with the priority level ([2f307f4](https://github.com/metaneutrons/meldung/commit/2f307f4759395b5a3b8fc760f06560d4b2877f31))
- **triage:** Znuny/OTOBO tickets take their priority from the level unless priority is set, before every ticket defaulted to 3 normal ([2f307f4](https://github.com/metaneutrons/meldung/commit/2f307f4759395b5a3b8fc760f06560d4b2877f31))

### Bug Fixes

- **zammad:** keep Zammad's own auto reply from reaching the reporter ([#52](https://github.com/metaneutrons/meldung/issues/52)) ([346a8a7](https://github.com/metaneutrons/meldung/commit/346a8a7408d3a0ee35d47a9794e13e9264546151))

## [0.3.0](https://github.com/metaneutrons/meldung/compare/v0.2.2...v0.3.0) (2026-10-09)

### ⚠ BREAKING CHANGES

- **form:** webhook payloads and the audit trail no longer carry `functionalImpact`, `informationImpact` and `recoverability`. They carry `workImpact`, `affectedInformation` and `informationEffects`. `personalDataInvolved` stays.
- **config:** reject auth.provider saml, which silently ran OIDC; only OIDC is implemented
- **texts:** let a deployment override every text in every language; the bundled HsH welcome page and footer move to custom/content/

### Features

- **delivery:** quote the helpdesk ticket number; widen the reference number ([#44](https://github.com/metaneutrons/meldung/issues/44)) ([50afdf9](https://github.com/metaneutrons/meldung/commit/50afdf9179adb8403e087512b61142c05798f3b9))
- **email:** send the confirmation to the reporter in the language of the report ([b4154ec](https://github.com/metaneutrons/meldung/commit/b4154ecef1f80c41b54092193bcd8e24145433e2))
- **form:** ask what information is affected and what happened to it ([#43](https://github.com/metaneutrons/meldung/issues/43)) ([b052474](https://github.com/metaneutrons/meldung/commit/b0524740b4223d139328b6caf82677f1fd20f143))
- **texts:** let a deployment override every text in every language; the bundled HsH welcome page and footer move to custom/content/ ([1394c8d](https://github.com/metaneutrons/meldung/commit/1394c8d7dbeb9cd2ec4be783f2502302025432be))

### Bug Fixes

- **config:** reject auth.provider saml, which silently ran OIDC; only OIDC is implemented ([1394c8d](https://github.com/metaneutrons/meldung/commit/1394c8d7dbeb9cd2ec4be783f2502302025432be))
- **deps:** close the open security advisories in next and nodemailer ([#36](https://github.com/metaneutrons/meldung/issues/36)) ([af8471c](https://github.com/metaneutrons/meldung/commit/af8471cb4f1275fc6f1dd2f68fbeb66b23501106))
- **header:** pick the language from a list of native names ([#45](https://github.com/metaneutrons/meldung/issues/45)) ([a6c348b](https://github.com/metaneutrons/meldung/commit/a6c348bd7968b75919d023c2baa22e0132c939b4))
- **pdf:** embed Noto Sans so Cyrillic and Turkish reports are readable ([#46](https://github.com/metaneutrons/meldung/issues/46)) ([3c161f1](https://github.com/metaneutrons/meldung/commit/3c161f15c406f418411e9f5c6f4c79dd100a7fd4))
- **zammad:** create unknown reporters as customers via guess: ([#34](https://github.com/metaneutrons/meldung/issues/34)) ([8e559a7](https://github.com/metaneutrons/meldung/commit/8e559a762e2b464002cf5d0f8a8e2431e3c7da53))

## [0.2.2](https://github.com/metaneutrons/meldung/compare/v0.2.1...v0.2.2) (2026-09-06)

### Bug Fixes

- **docker:** copy .npmrc into the builder stage ([#7](https://github.com/metaneutrons/meldung/issues/7)) ([102bbc9](https://github.com/metaneutrons/meldung/commit/102bbc9136039aa932ed03d77d0ce9b18644124f))

## [0.2.1](https://github.com/metaneutrons/meldung/compare/v0.2.0...v0.2.1) (2026-07-15)

### Bug Fixes

- **ci:** use GitHub App token for release-please PRs ([#3](https://github.com/metaneutrons/meldung/issues/3)) ([b6884c7](https://github.com/metaneutrons/meldung/commit/b6884c722f0d3d5e64b5177fe5b30e68808038c7))

## [0.2.0](https://github.com/metaneutrons/meldung/compare/v0.1.0...v0.2.0) (2026-07-15)

### Features

- **api:** harden incident submission with rate limiting and sanitized errors ([dedd7b6](https://github.com/metaneutrons/meldung/commit/dedd7b6ea07b775c4939c8c18e9ef1ed38c4ca42))
- **api:** submission, PDF download, and auth routes ([8de4d73](https://github.com/metaneutrons/meldung/commit/8de4d73c843ccb77291995564e17e96c649266a0))
- **branding:** optional logos (web/dark/pdf), config metadata and color validation ([55002fe](https://github.com/metaneutrons/meldung/commit/55002feb020191890555a1e07b9374d5a15e643c))
- configurable captcha difficulty and localized submit errors ([3e0b854](https://github.com/metaneutrons/meldung/commit/3e0b85495ed5df2459ed71a0bf4e6dc1fd250406))
- **config:** vercel-safe config loading via file tracing and env secrets ([cf4afb6](https://github.com/metaneutrons/meldung/commit/cf4afb6aeb32114688205d3f688201ab845575b2))
- **config:** Zod-validated YAML configuration system ([d811f0c](https://github.com/metaneutrons/meldung/commit/d811f0c1bdd00de6cbf0b02ccc94e54d7166a0fb))
- **delivery:** add OTRS/OTOBO, signed webhook, and Zammad channels ([4538f4c](https://github.com/metaneutrons/meldung/commit/4538f4cc69fd7737e74f4f1f13e1517afde7fc41))
- **delivery:** PDF generation + email + Znuny channels ([a2b39e5](https://github.com/metaneutrons/meldung/commit/a2b39e54ee8c62f86cf9b1598d984f03049b08c6))
- **form:** all wizard steps with WCAG AAA compliance ([fd0eef8](https://github.com/metaneutrons/meldung/commit/fd0eef89bdeb3e44a7618cd17c91ce4580020608))
- **form:** shared zod schema as client/server SSOT with length caps ([b41e4b4](https://github.com/metaneutrons/meldung/commit/b41e4b45cb737fb9f8b62f66dc9990ad86bd3471))
- **form:** split contact into separate email and phone fields ([d54d78b](https://github.com/metaneutrons/meldung/commit/d54d78ba70d55b85d05afbd095492f009e854a09))
- **i18n:** add Russian and Ukrainian locales ([#2](https://github.com/metaneutrons/meldung/issues/2)) ([e780e0c](https://github.com/metaneutrons/meldung/commit/e780e0c3dfddcc6e3668597ff3f27e4c0fc0610e))
- **i18n:** internationalization with 6 locales ([f165624](https://github.com/metaneutrons/meldung/commit/f165624ce053f189a37a2bf6f8eecc4d14b23647))
- **i18n:** locale-aware footer with translations ([bb061db](https://github.com/metaneutrons/meldung/commit/bb061db571c0c7d095f9c8f031ec6b3e4e520221))
- **i18n:** localize ENISA taxonomy and affected systems across 6 languages ([361bff9](https://github.com/metaneutrons/meldung/commit/361bff99c82d19005a943945ba4321f857ec014d))
- **persistence:** optional JSONL file-based audit trail ([7ecfea7](https://github.com/metaneutrons/meldung/commit/7ecfea7c846961d3ba550ec4a11188c3294d9104))
- **persistence:** optional serverless postgres audit-trail driver ([b42a879](https://github.com/metaneutrons/meldung/commit/b42a879a7390dba4ac1406d7d0768d10aeb1b602))
- **report:** unified localized report model for pdf, email and znuny ([7e23a79](https://github.com/metaneutrons/meldung/commit/7e23a7995708ebf608b2a4d624752f8829b99bfe))
- **store:** Zustand form state with localStorage persistence ([12e70b5](https://github.com/metaneutrons/meldung/commit/12e70b560069805502eb33855b9dcf9e186809b7))
- summary step links and a self-hosted GDPR-clean captcha ([0e75a8e](https://github.com/metaneutrons/meldung/commit/0e75a8ebb049c92cad1bd51c2b496a3c4b740fd3))
- **theme:** cookie-based SSR dark/light mode ([2959b2e](https://github.com/metaneutrons/meldung/commit/2959b2ede94257c6c1fcdbb5228c9decb0511503))
- **ui:** full-screen wizard with Framer Motion animations ([9b0328e](https://github.com/metaneutrons/meldung/commit/9b0328e45da2ee738b704c6a6ac66658da3bb2de))
- **ui:** semantic design tokens and reusable UI primitives ([95cad70](https://github.com/metaneutrons/meldung/commit/95cad7085d0c6ecc2443f56c0f184308547b8656))
- **ux:** draft banner as overlay with blur, full i18n ([a581502](https://github.com/metaneutrons/meldung/commit/a581502fe7193267dfa07f68a6df2f679e10a4df))
- **validation:** visual feedback on required fields ([0a9c45a](https://github.com/metaneutrons/meldung/commit/0a9c45afc6615e0cf6c3b26bd626c5e3d939ec46))

### Bug Fixes

- **build:** load commitlint config-conventional preset via .mjs ([ebf0aa2](https://github.com/metaneutrons/meldung/commit/ebf0aa20d7d8770cf6bbd83329368f3cb46ee3bb))
- **draft:** only offer to resume a draft that existed at page load ([4b60fec](https://github.com/metaneutrons/meldung/commit/4b60fec68adfcfac6c4d7d851b7b30ecf92dbfca))
- resolve all lint errors, strict pre-commit checks ([bfc2816](https://github.com/metaneutrons/meldung/commit/bfc281690819a59b934f3a8efb9da5e9d3e1a914))
