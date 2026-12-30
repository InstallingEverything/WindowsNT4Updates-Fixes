# Checksums

SHA-256 checksums for release assets. Verify your download before mounting or burning it — see
the "Verifying Your Download" section in [README.md](README.md) for how.

## Release ISOs

| Release | File | SHA-256 |
|---|---|---|
| V1.1.1 (latest) | `NT4.V1.1.1.iso` | `58d5ae5f510f736e9066a31b2235aca14cfcdb8d3f3b4902b1deb0187e92d79d` |
| V1.1.0 | `NT4.Update.V1.1.0.iso` | `a878c3f85f089638cda408ea622d7cbd14fdae4cb2563c0c7295cea7d9a2140c` |
| V1.0.0 | `NT4.Update.V1.0.iso` | `1f68653778916c66d05b333d563e0da982f489f388e03a08cadfdacb9bbd24d6` |

## In-repo Files

| File | SHA-256 |
|---|---|
| `Drivers/NT4 Drivers V1.0.0.iso` | `9fd9f64cffbe9e4aac1fbfe1ac548d3a4b325a2736def070094dbdb53fb118d3` |

## Maintainer note

After publishing a new release, compute its hash and add a row above:

```bash
sha256sum NT4.<version>.iso
```
