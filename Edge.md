# Edge Repository

The edge repository contains development packages built from the `version-2` branch. It follows the same conventions as the [Alpine official edge repository](https://wiki.alpinelinux.org/wiki/Releases#Edge): a rolling channel with the latest features before they are promoted to stable.

## Repository URL

```
https://alefbet.net/github/safecor/edge
```

## Usage

Add the following in `/etc/apk/repositories`:

```
https://alefbet.net/github/safecor/edge
```

The public key is the same as the stable repository: [safecor.rsa.pub](https://alefbet.net/github/safecor/safecor.rsa.pub) → `/etc/apk/keys`.

> **Warning**: Edge packages are not intended for production use. They may be unstable or contain breaking changes.

## Differences from stable

| Aspect | Stable (`main`) | Edge (`version-2`) |
|--------|-----------------|---------------------|
| Packages path | `https://alefbet.net/github/safecor/x86_64/` | `https://alefbet.net/github/safecor/edge/x86_64/` |
| ISO images path | `https://alefbet.net/github/safecor/iso/` | `https://alefbet.net/github/safecor/edge/iso/` |
| APKINDEX | `/x86_64/APKINDEX.tar.gz` | `/edge/x86_64/APKINDEX.tar.gz` |

## Package versioning

Edge packages use semantic versioning aligned with the `version-2` branch:

- Bug fixes: patch increment (e.g. `2.0.1` → `2.0.2`)
- New features: minor increment (e.g. `2.0.2` → `2.1.0`)
- Major changes: major increment (managed by the maintainer)

When a feature is validated and merged to `main`, the stable repository is updated with the corresponding version bump.

## Promotion to stable

1. Features are developed and tested on the edge repository.
2. Once validated, changes are merged to `main`.
3. The stable repository is rebuilt with the new version.
4. The changelog is updated.

See the [Changelog](Changelog) for the history of promoted features.

## Build pipeline

Edge packages are built automatically by the [GitHub Actions CI/CD pipeline](https://github.com/TristanIsrael/Safecor/actions/workflows/build-all.yml) on every push to the `version-2` branch. The build:

1. Detects which packages changed.
2. Builds the affected packages in an Alpine container.
3. Publishes them to the edge repository.
4. Rebuilds and signs the APK index.

Manually triggered builds are also possible via the workflow dispatch interface.
