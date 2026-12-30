# Checksums

SHA-256 checksums for release assets. Verify your download before mounting or burning it — see
the "Verifying Your Download" section in [README.md](README.md) for how.

## Release ISOs

| Release | File | SHA-256 |
|---|---|---|
| V1.1.1 (latest) | `NT4.V1.1.1.iso` | `58d5ae5f510f736e9066a31b2235aca14cfcdb8d3f3b4902b1deb0187e92d79d` |

> Checksums for releases prior to V1.1.1 (V1.1.0, V1.0.0) have not been backfilled yet. If you need
> one, open an issue and it can be computed from the archived release asset.

## In-repo Files

| File | SHA-256 |
|---|---|
| `Drivers/NT4 Drivers V1.0.0.iso` | `9fd9f64cffbe9e4aac1fbfe1ac548d3a4b325a2736def070094dbdb53fb118d3` |

## Maintainer note

After publishing a new release, compute its hash and add a row above:

```bash
sha256sum NT4.<version>.iso
```
