# thevernonfam.com — Architecture & Hosting Audit

> **Status: audit BLOCKED / inconclusive.** As of 2026-05-30 there is effectively
> nothing to audit in this environment. This document records what was actually
> verified, what could **not** be determined, and what's needed to finish the audit.
> No infrastructure changes have been made.

## 1. Repository state

The Git repository is **completely empty**:

- No commits on any branch (the working branch `claude/thevernonfam-hosting-audit-KULWX`
  has no commits yet).
- No remote branches exist; the GitHub API reports `409 Git Repository is empty`.
- No source files of any kind: no HTML/CSS/JS, no static-site-generator config
  (no `_config.yml`, `config.toml`, `gatsby-config.js`, `next.config.js`, `astro.config.*`,
  `package.json`, `Gemfile`, etc.).
- No CI/CD: no `.github/workflows/`.
- No deploy scripts (`deploy.sh`, `Makefile`, etc.).
- No infrastructure-as-code (no Terraform, CloudFormation/SAM, Pulumi, CDK, `serverless.yml`).
- No committed AWS config: no bucket names, CloudFront distribution IDs, or ACM ARNs anywhere in the repo.

**Conclusion:** This repo does not currently build or deploy the site. Whatever is
serving `thevernonfam.com` today was set up **outside this repository** (e.g. manually
in the AWS console, or from a different repo/machine).

## 2. Live-site inspection — could not be performed

The site could not be probed from this environment because the sandbox's
**network egress policy blocks the domain**:

```
$ curl -I https://thevernonfam.com
HTTP/2 403
x-deny-reason: host_not_allowed
Host not in allowlist
```

The TLS certificate returned is **not the site's real cert** — it is the sandbox's
egress-inspection CA (`O = Anthropic, CN = sandbox-egress-production TLS Inspection CA`),
and the resolved IP (`52.5.35.10`) is the egress proxy, not the true origin. So **no
conclusions** can be drawn about the real DNS, TLS cert, or response headers from here.

To probe the live site, `thevernonfam.com` and `www.thevernonfam.com` must be added to
the environment's network allowlist (see
https://code.claude.com/docs/en/claude-code-on-the-web for how network policy is configured).

## 3. AWS inspection — could not be performed

No AWS tooling or credentials are available in this environment:

- `aws` CLI is **not installed** (nor `s3cmd`, `terraform`, `pulumi`, `sam`, etc.).
- No `~/.aws/` config or credentials directory.
- No `AWS_*` environment variables.

So the following **could not be determined** and remain open questions:

- Which **S3 bucket** serves the site, and its name.
- Whether it's **S3 static website hosting** (the `*.s3-website-<region>.amazonaws.com`
  endpoint) directly, or **CloudFront** in front of an S3 origin.
- Whether the CloudFront origin (if any) uses **OAC/OAI** (private bucket) or a public
  website endpoint.
- The **ACM certificate** — its ARN, region (CloudFront certs must be in `us-east-1`),
  domains/SANs, validation method, **status, and expiry**.
- Whether the **bucket is public or private** (bucket policy, Block Public Access settings).
- DNS provider and record types (Route 53 alias vs. external registrar CNAME/A).

## 4. Current architecture (best-effort, UNVERIFIED)

Based only on the fact that a static family site exists at an apex domain, a **typical**
setup would be one of:

```
(A) S3 static website hosting, direct:
    user -> DNS -> S3 website endpoint (HTTP only at the endpoint; bucket public)

(B) CloudFront in front of S3:
    user -> DNS (alias) -> CloudFront (ACM cert, HTTPS) -> S3 origin (private via OAC)
```

**This is a guess, not a finding.** Which one is in use must be confirmed with AWS access.

## 5. Decided goal & plan

**Goal (confirmed):** bring the existing live site's content into this repository and make
the repo the **source of truth**. Mode: **plan-only for now** — no changes yet. The domain
is to be **allowlisted** in the environment network policy (not yet active as of this writing —
live probing still returns `403 host_not_allowed`, so the allowlist likely takes effect only
after the environment is recreated).

### Prerequisites (blockers — none are satisfiable from inside this session today)

- **Authoritative capture requires AWS read access** (`aws s3 sync`/`s3api list-objects`).
  This is the only way to get the *original source files* exactly as deployed.
- **Domain allowlist** would only enable a *crawl* of rendered output — a lossy fallback,
  not a substitute for the bucket contents.

### Plan

**Phase 1 — Capture the content (pick the most authoritative available):**

- *Preferred — with AWS read creds:*
  `aws s3 sync s3://<bucket-name> ./` (or into `src/`). This yields the exact deployed
  files (HTML/CSS/JS/assets). Confirm the bucket name first via
  `aws s3 ls` / `aws cloudfront list-distributions` to find the real origin.
- *Fallback — only domain allowlisted, no AWS:*
  Mirror with `wget --mirror --convert-links --page-requisites https://thevernonfam.com`
  (or `httrack`). **Caveat:** captures *rendered output*, rewrites links, and may miss
  originals (e.g. pre-minified sources, unreferenced assets). Treat as last resort.

**Phase 2 — Identify the site type:**

- Inspect the captured files. If it's plain hand-written HTML, the "build" is **none** —
  document that. If markers of an SSG appear (`_config.yml`, `config.toml`, `package.json`
  with `gatsby`/`next`/`astro`, a `src/` + templates), capture the *source*, not just `public/`.

**Phase 3 — Structure & commit:**

- Lay out files at a sensible root, add `README.md`, `.gitignore`, and update this doc with
  the *verified* architecture (replacing Section 4's guess).
- **Scan for secrets** before committing (no API keys/credentials embedded in the captured content).
- Commit on `claude/thevernonfam-hosting-audit-KULWX`.

**Phase 4 — (Follow-up, not in current scope) make repo → live reproducible:**

- You only asked to *bring the site into the repo*, not to add CI/CD. But note: without a
  deploy path, the repo and the live S3 bucket will **drift** the next time someone edits in
  the console. A `.github/workflows/deploy.yml` doing `aws s3 sync` + CloudFront invalidation
  would close that gap. Flagged for a later decision.

## 6. Risks / flags

- **Source of truth is unknown.** If the live site was hand-built in the console, there is
  no IaC and no repeatable deploy — any future change risks drift or accidental breakage.
- **No backups in version control.** The site content itself is not in this repo; if the
  S3 bucket were lost there may be no recoverable copy.
- Until AWS access is available, **any migration plan is speculative** and should not be
  executed.
- **Crawl ≠ source.** Capturing via a live-site crawl (the domain-allowlist-only path) grabs
  *rendered output*, not original source files. If those crawled files are later committed and
  treated as the source of truth, a future deploy could **overwrite the real originals** in S3
  with lossy copies. Strongly prefer `aws s3 sync` from the bucket.
