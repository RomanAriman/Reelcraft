# Reelcraft — Offline Edition

Reelcraft is a security-hardened, local-first animation and video rendering source edition.

## Packages

- [reelcraft-offline.zip](reelcraft-offline.zip) — assembled source with all 132 audited templates.
- [reelcraft-offline-build-kit.zip](reelcraft-offline-build-kit.zip) — reproducible build kit for the pinned upstream source.
- [SHA256SUMS](SHA256SUMS) — published archive digests.

Extract the assembled archive, read its README, and run:

```powershell
node offline.mjs verify
node offline.mjs list
node --test tests/security.test.mjs
```

Rendering requires independently reviewed local Chromium, FFmpeg and the pinned offline Playwright dependency. Before use, run the supplied real-browser smoke test in a network-disconnected VM. No automatic dependency installation, network access, telemetry, sponsored referrals, or external MCP integrations have been added.

## Validation and limitations

All 132 templates and 149 allowlisted resource hashes verified. Fourteen regression tests passed (seven JavaScript security tests and seven Python importer tests). The runtime rendering and actual browser isolation smoke test remain unverified in this environment; the OS refused a test junction creation. This is not a malware-free certification.

## Attribution

Derived from MIT-licensed [doorlessai/explainer-video](https://github.com/doorlessai/explainer-video) at commit `54a75ec737d3f184998b5efeff1e823d6253c048`. The original license, source identity and audited Git hashes remain intact for provenance. Product-facing branding was changed to Reelcraft; imported asset integrity manifests were regenerated.
