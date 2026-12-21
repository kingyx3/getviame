# GetViaMe

Singapore-first traveller-powered shopping marketplace. Specification-first; the current app is a replaceable Node HTTP scaffold, not a working marketplace.

## Start here

- [AGENTS.md](AGENTS.md): working contract and approvals.
- [Product brief](docs/product/brief.md): scope and non-goals.
- [Roadmap](docs/product/roadmap.md): next eligible increment, dependencies and gates.
- [Verification](docs/engineering/verification.md): evidence and remaining blockers.

## Development

Use Node.js 22.20+ (current Node 22 patch recommended; `nvm install 22`) and npm. No installed runtime dependencies or cloud credentials are needed for the scaffold.

```sh
npm run verify  # runtime tests + pinned strict OpenSpec validation; same as CI
npm start       # http://localhost:3000 (placeholder, GET /health)
```

`npm run check` runs the fast runtime check; `npm run spec:check` validates only the specification artifacts. Both are required before acceptance. Structural validation is not feature verification.

The repository includes the official project-scoped Codex and Claude Code **core** skills generated with OpenSpec 2.2.0. Refresh only when necessary with `npm run spec:init`, then review generated diffs and run verification. No global installation, interactive profile setup or hand-maintained copy is required. For agents without these integrations, follow AGENTS.md and use the same pinned CLI. See the [official v2.2.0 release](https://github.com/Fission-AI/OpenSpec/releases/tag/v2.2.0).

No live funds, cloud spending or production deployment are authorised by setup or specification approval.
