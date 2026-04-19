# verify-theaios

**Public · Apache 2.0.** The Cloudflare Worker that serves [`verify.theaios.xyz`](https://verify.theaios.xyz) — the public credential-verification register for theAIOS Certified marks.

Anyone can verify a theAIOS credential (practitioner, agent, or guardrail) by visiting `verify.theaios.xyz/{token}`. The page is signed, fast, public, offline-verifiable via [Rekor](https://rekor.sigstore.dev), and Open Badges 3.0 compliant.

This repo is public so anyone can audit the Worker's behaviour. Apache 2.0 so anyone can learn from it or fork it.

## What this serves

- `GET /` — landing page with token search
- `GET /{token}` — credential verification (HTML for browsers, Open Badges 3.0 JSON for machines, content-negotiated)
- `GET /register` — paginated public register of all active credentials
- `GET /register.json` — machine-readable register
- `GET /revocations.json` — machine-readable revocation list
- `GET /issuer` — Open Badges 3.0 Issuer Profile
- `GET /health` — status + deploy version

Behaviour per `/{token}`:

1. Read `credentials/{token}.json` from R2.
2. Check `revocations.json`; revoked → HTTP 410 + reason.
3. Verify embedded Sigstore signature (unverifiable → HTTP 500, never serve).
4. Content-negotiate HTML vs JSON.
5. Edge-cached 60 s (invalidated on revocation events).

## Relationship to other repos

| Repo | Visibility | Role |
|---|---|---|
| **`Cohorte-ai/verify-theaios`** | **Public (this repo)** | **The Worker. Reads from R2 to serve verifiable credentials.** |
| [`Cohorte-ai/theaios-credentials-admin`](https://github.com/Cohorte-ai/theaios-credentials-admin) | Private | Signing pipeline. Only this identity can write to R2. |
| [`Cohorte-ai/theaios-credentials-log`](https://github.com/Cohorte-ai/theaios-credentials-log) | Public | Git-mirrored audit log. Every issue and revoke committed as an append-only record. |

## Architecture

```
 Browser / machine
        │
        ▼
 verify.theaios.xyz (Cloudflare Worker, this repo)
        │
        ▼
 Cloudflare R2: theaios-credentials bucket
   credentials/{token}.json   — signed Open Badges 3.0 credential
   revocations.json           — append-only revocation list
   register.json              — denormalised index of active credentials
   issuer.json                — Open Badges 3.0 issuer profile
        ▲
        │ writes
 GitHub Actions (theaios-credentials-admin, private)
   — cosign keyless signing via OIDC
   — bound to repo:Cohorte-ai/theaios-credentials-admin:ref:refs/heads/main
```

## Stack

- **Runtime:** Cloudflare Workers (V8 isolate)
- **Language:** TypeScript, strict mode
- **Framework:** [Hono](https://hono.dev) — Workers-native
- **HTML:** Hono JSX
- **Signing verification:** Sigstore cosign (WASM in the Worker)
- **Testing:** Vitest (unit), Playwright (e2e), k6 (load)
- **Linting:** Biome
- **Design system:** [theAIOS brand tokens](https://github.com/Cohorte-ai/theaios-xyz) — Outfit + sage (#6D9B7B) on warm white (#FAFAF9)

## Local development

```bash
npm install
npm run dev              # wrangler dev
npm run test             # vitest
npm run test:e2e         # playwright against localhost
npm run deploy           # wrangler deploy (staging)
npm run deploy:prod      # wrangler deploy --env production
```

Create `.dev.vars` locally (git-ignored) with R2 credentials for local development against a staging bucket.

## Deployment

- **Production:** `verify.theaios.xyz` — deployed via GitHub Action on merge to `main`.
- **Staging:** `verify-staging.theaios.xyz` — deployed on every PR.
- **Load test:** `npm run load-test` hits the staging URL at 1 000 req/s for 60 s; CI gate.

## Security

- **Fail-closed.** If signature verification fails, the credential is not served.
- **Short cache TTL** (60 s at edge) so revocations propagate quickly.
- **Rekor public transparency log** — every credential independently verifiable via `rekor-cli`.
- **Git-mirrored audit log** — independent of our infra; any tampering is detectable.
- **No write credentials in the Worker.** Read-only access to R2.
- **CSP, HSTS, X-Content-Type-Options** on every response.

## How to verify a credential without trusting us

The register is designed for zero-trust verification. Given a token:

```bash
# 1. Fetch the credential
curl -H "Accept: application/json" https://verify.theaios.xyz/{token} > cred.json

# 2. Verify the Sigstore signature
cosign verify-blob \
  --bundle cred.bundle.json \
  --certificate-identity "https://github.com/Cohorte-ai/theaios-credentials-admin/.github/workflows/issue-credential.yml@refs/heads/main" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
  cred.json

# 3. Confirm presence in the Rekor transparency log
rekor-cli search --artifact cred.json

# 4. Cross-check against the git-mirrored audit log
git clone https://github.com/Cohorte-ai/theaios-credentials-log.git
grep -r "{token}" theaios-credentials-log/issued/
```

If all four checks pass, the credential is authentic.

## Contributing

This is a Worker repo — contributions in the form of issues, PRs, and security disclosures are welcome. Security-relevant issues should be reported privately to `security@theaios.xyz`.

## The build spec

The full technical spec lives in the cm-os monorepo:

```
12-bizplan/specs/theaios/spec-08-verify-theaios-xyz.md
```

Point Claude Code at that file and say *"Build everything specified in §5.1, §7, §8, §9, §14 for this repo."* Everything needed is inside — data schemas, route behaviour, HTML templates, tests, CI/CD.

## License

Apache 2.0. See [`LICENSE`](./LICENSE).
