# Contributing to Ontology Labs open source

Thanks for contributing! Our open-source repos share this shape.

## Mendix Runtime Crates — the easiest, highest-value contribution

Freshness is the value of the library, so **adding or verifying a Mendix version**
is the most useful thing you can do:

1. Add the version to the relevant crate's `versions.yaml`.
2. Build it and run the crate's `tests/smoke-test.sh` against a known-good MDA (expect HTTP 200).
3. Open a PR and paste the smoke result. The `no-mendix-binaries` check must pass.

No version handy but you need one? Open a **📦 Request a Mendix version** issue and
we'll add a verified row.

## Ground rules

- **Never commit a Mendix binary** (`*.tar.gz`, `*.mda`, `*.mpr`, `*.jar`, …). The
  runtime is pulled from the Mendix CDN at build time; CI enforces this.
- Keep recipes small, documented, and host-agnostic.
- Be respectful — see the Code of Conduct.

Questions? Open a Discussion or email **support@ontologylabs.ai**.
