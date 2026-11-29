<p align="center">
  <a href="https://exploitclock.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/exploitclock-logo-dark.png">
      <img src=".github/assets/exploitclock-logo.png" alt="ExploitClock" width="320">
    </picture>
  </a>
</p>

# ExploitClock SBOM upload

Send your software bill of materials (SBOM) to [ExploitClock](https://exploitclock.com) on every release,
so a newly exploited vulnerability in anything you ship opens a case and starts the EU Cyber Resilience Act
Article 14 clocks (24-hour early warning, 72-hour notification, final report).

No SBOM yet? Leave out `sbom_path` and the action generates a CycloneDX SBOM with
[Syft](https://github.com/anchore/syft) from your checkout, an unpacked firmware root filesystem, or a
container image.

## Usage

1. In ExploitClock, open **Settings → API keys** and create a key. Add it to your repository as the secret
   `EXPLOITCLOCK_API_KEY` (**Settings → Secrets and variables → Actions**).
2. Note the product's numeric id from its page in ExploitClock (`/app/products/<id>`).
3. Add a workflow:

```yaml
name: SBOM to ExploitClock
on:
  release:
    types: [published]
  workflow_dispatch:
jobs:
  sbom:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: exploitclock/upload-sbom-action@v1.0.0
        with:
          api_key: ${{ secrets.EXPLOITCLOCK_API_KEY }}
          product_id: "12"                      # from the product page URL
          version: ${{ github.ref_name }}       # created in ExploitClock if missing
          # sbom_path: build/bom.cdx.json       # upload an SBOM your build already makes
          # scan_path: rootfs/                  # or scan an unpacked firmware root filesystem
          # image: registry.example.com/gateway:${{ github.ref_name }}   # or a container image
```

## Inputs

| Input | Required | Default | Meaning |
|---|---|---|---|
| `api_key` | yes | | ExploitClock API key. Always pass it from a secret. |
| `product_id` | yes | | Numeric product id. |
| `version` | one of the two | | Version name; created if it does not exist. |
| `version_id` | one of the two | | Numeric id of an existing version. |
| `sbom_path` | no | generate | Path to an existing CycloneDX or SPDX JSON file. |
| `scan_path` | no | `.` | Directory to scan when generating. |
| `image` | no | | Container image to scan instead of a directory. |
| `scan` | no | `true` | Start a scan against the exploited-vulnerability feeds immediately. |
| `base_url` | no | `https://exploitclock.com` | ExploitClock instance. |

Outputs: `sbom_path` (the file that was uploaded) and `sbom_sha256` (its hash as recorded in ExploitClock's
evidence trail).

## What leaves your runner

Only the SBOM, sent over HTTPS to ExploitClock with your API key, into your own account. The action does not
upload the SBOM as a workflow artifact or release asset, and the job log shows only the component count and
format, never component names or vulnerability matches, so it is safe in public repositories too.

Syft is pinned to an exact commit. Pin this action to a release tag (`@v1.0.0`) or, for the strictest supply-chain
policy, to a full commit SHA.

## Support

Questions: support@exploitclock.com. Security issues: see [SECURITY.md](SECURITY.md).
