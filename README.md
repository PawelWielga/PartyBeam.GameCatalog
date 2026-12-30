# PartyBeam.GameCatalog

New game packages use `.pbg` (PartyBeam Game). Legacy `.partybeam` packages use the same v1 container and remain supported. Keep published filenames, URLs and hashes unchanged.

Public, GitHub-only catalog and distribution boundary for official PartyBeam games.

This repository contains machine-readable catalog metadata and public compiled PartyBeam game release assets. Game source code remains in per-game repositories and does not need to be public.

For the exact remaining work and execution order needed for the PartyBeam ecosystem First MVP, see [docs/first-mvp-roadmap.md](docs/first-mvp-roadmap.md). The original unsigned-official profile and initial Grimcellar publication are complete. Remaining publication work includes the GameSdk-produced Grimcellar preview.2 with game-owned cover (#25) and Reflex end-to-end evidence (#7). The architecture sequence proceeds to Platform/SDK convergence (GameSdk G09). Mandatory retained-key signing (#11) is Post-MVP.


## PartyBeam.GameSdk contract source

`PartyBeam.GameCatalog` owns publication/distribution policy, but it does **not** own the PartyBeam game package contract.

Validation consumes `@partybeam/game-sdk` `0.1.0-alpha.7`, packed from immutable source commit `54ec7269c34c177da24c334f4097dd501527d78b`. The exact npm artifact is committed in `vendor/`, installed through a local file dependency and integrity-pinned by the lockfile. There is no separately maintained Platform schema snapshot.

Steady-state ownership:

- `PartyBeam.GameSdk`: package manifest/signature schemas, deterministic package contract and producer/conformance tooling;
- `PartyBeam.GameCatalog`: catalog/channel/provenance/trust schemas, immutable release metadata and publication policy;
- `PartyBeam.Platform`: runtime execution/security policy and installed package consumption.

See [GameSdk migration](docs/game-sdk-migration.md).

## Ownership boundary

This repository owns:

- official catalog metadata;
- exact release/distribution metadata;
- stable vs test/prerelease classification and deterministic channel indexes;
- public package asset locations;
- transport integrity metadata for downloadable `.pbg` assets;
- manifest/package hash and integrity-envelope projection, plus optional publisher-signature metadata;
- the public publisher signing-key trust store used by publication validation;
- publication and delisting state.

This repository does **not** own:

- PartyBeam shell/session/runtime code;
- game source code or gameplay logic;
- arbitrary community feeds or sideloading;
- accounts, entitlements, purchases or DRM;
- signing private keys;
- the authoritative package-internal manifest contract.

The package manifest remains authoritative for package-internal declarations. Catalog compatibility fields are a discovery/filtering projection and publication validation must reject disagreement with the verified manifest.

## Public contract layout

```text
catalog/
  v1/
    catalog.json
    channels.json
    channels/
      stable.json
      test.json
schemas/
  v1/
    catalog.schema.json
    channel-index.schema.json
    channels.schema.json
    publication-provenance.schema.json
    publisher-trust-store.schema.json
vendor/
  gamesdk-source.json
  partybeam-game-sdk-0.1.0-alpha.7.tgz
trust/
  v1/
    publisher-keys.json
fixtures/
  v1/
    assets/
    channels/
    integrity/
    package-contract/
    valid/
    invalid/
docs/
  catalog-contract-v1.md
  channel-indexes.md
  package-contract-alignment.md
  publisher-trust-store.md
  publication-workflow.md
  ci-policy.md
tools/
  generate-channel-indexes.mjs
  prepare-publication.mjs
  validate-catalog.mjs
  validate-catalog-semantics.mjs
  validate-channel-indexes.mjs
  validate-fixtures.mjs
  validate-package-projection.mjs
  validate-package-signature.mjs
  validate-publication-preparation.mjs
  verify-package-integrity.mjs
  verify-package-signature.mjs
```

`catalog/v1/catalog.json` is the canonical v1 release document. Channel files are deterministic discovery projections and must never become a second source of package/integrity truth.

## Public URL conventions

PartyBeam clients may read the current v1 catalog directly from GitHub:

```text
https://raw.githubusercontent.com/PawelWielga/PartyBeam.GameCatalog/main/catalog/v1/catalog.json
```

Channel discovery is available at:

```text
https://raw.githubusercontent.com/PawelWielga/PartyBeam.GameCatalog/main/catalog/v1/channels.json
```

Published package URLs use public GitHub Release assets in this repository. The naming convention is:

```text
release tag: game-<gameId>-v<semver>
asset name:  <gameId>-<semver>.pbg
```

The catalog stores the exact resolved asset URL and transport SHA-256. URL naming is not a substitute for integrity verification.

## Package integrity and optional authenticity model

PartyBeam package v1 always uses an integrity envelope (`signature.json`) containing:

- exact `manifestSha256`;
- deterministic logical `packageSha256`.

The envelope may additionally carry `ecdsa-p256-sha256-p1363` publisher-signature metadata and a trusted `keyId`. Signed packages remain fully supported and are cryptographically verified.

For **First MVP**, publisher signing is optional for official first-party releases. Unsigned packages are accepted only through the normal PartyBeam.GameCatalog + immutable GitHub Release path and must still pass exact outer asset SHA-256, manifest hash, component hashes, logical package hash, exact-version, publisher identity and catalog-projection checks. This is not a sideload/community-package bypass.

Mandatory publisher signing and retained-key lifecycle are tracked in #11 for Post-MVP/Production Ready hardening.

## Validation

Install the pinned validation dependencies and run the full local suite:

```bash
npm install --ignore-scripts --no-audit --no-fund
npm test
```

Validate only the canonical live catalog:

```bash
npm run validate
```

Regenerate stable/test discovery projections from the canonical catalog:

```bash
npm run generate-channels
```

Check that committed channel projections are exact deterministic derivatives of the catalog:

```bash
npm run validate-channels
```

Validate a candidate against an older catalog to enforce immutable exact-release metadata:

```bash
npm run validate -- --baseline path/to/previous-catalog.json
```

Verify actual `.pbg` asset bytes against a catalog release:

```bash
npm run verify-package -- \
  --catalog path/to/catalog.json \
  --game partybeam.example \
  --version 1.2.3 \
  --package path/to/partybeam.example-1.2.3.pbg
```

Audit every canonical public Release asset through an anonymous download, including delisted historical releases:

```bash
npm run audit-public-assets

# or one exact release
npm run audit-public-assets -- --game-id partybeam.example --version 1.2.3
```

The audit fails if an asset is unavailable or its downloaded byte count/SHA-256 differs from the immutable catalog record.

Verify the detached ECDSA P-256 signature against an explicitly trusted publisher key:

```bash
npm run verify-package-signature -- \
  --signature path/to/signature.json \
  --publisher partybeam \
  --trust-store trust/v1/publisher-keys.json
```

Validate catalog metadata against a package manifest and integrity/signature envelope:

```bash
npm run validate-package-projection -- \
  --catalog path/to/catalog.json \
  --game partybeam.example \
  --version 1.2.3 \
  --manifest path/to/manifest.json \
  --signature path/to/signature.json
```

The validation layer covers:

- JSON Schema 2020-12 correctness;
- pinned PartyBeam manifest/signature-envelope schemas;
- unique game identities and exact release versions;
- stable/test SemVer consistency;
- deterministic channel indexes with stable as default and test as explicit opt-in;
- Game Contract range ordering and player-range correctness;
- English runtime/catalog fallback required by package manifest v1;
- required/optional capability consistency and derived Internet-access summary;
- official public `PartyBeam.GameCatalog` GitHub Release destinations;
- immutable package and compatibility metadata for an already known `(gameId, version)`;
- physical release-asset SHA-256 and size when package bytes are supplied;
- exact manifest SHA-256 and PartyBeam logical package SHA-256;
- mandatory manifest/component/logical-package integrity checks;
- when a signature is present, ECDSA P-256/P1363 verification and trusted `keyId` → `publisherId` binding;
- game/release/publisher identity agreement;
- Game Contract, player, controller, surface, locale, capability and standby/resume projection agreement;
- localized catalog metadata/support URL agreement with the manifest;
- first-party-only MVP publication policy while retaining schema support for future approved external publishers.

Publication-side signature verification uses `@noble/curves` P-256 with `prehash: false` because PartyBeam's .NET contract signs the already-computed `packageSha256` via `ECDsa.SignHash`. Full package verification still belongs to PartyBeam's canonical `GamePackageVerifier`, which additionally validates the actual component payload bytes.

## Stable and test channels

`catalog/v1/channels.json` explicitly declares `stable` as the default channel. Test is prerelease-only and requires opt-in.

`stable.json` and `test.json` carry only game/version identities and `latestVersion`. PartyBeam resolves an exact version back into `catalog.json` for full release metadata, which prevents channel files from contradicting hashes or compatibility information.

See `docs/channel-indexes.md`.

## Placeholder integration game

The stable catalog contains `partybeam.placeholder` `0.1.0`, a deliberately small first-party package used to exercise normal PartyBeam discovery and package loading before a production game is ready. The public Release asset contains TV, Android-controller and browser-controller web components and reports `runtime.ready` through the standard sandbox bridge.

The package is signed and was fully verified with PartyBeam's canonical `PartyBeam.PackageVerifier`. It is integration content, not a replacement for the real Reflex end-to-end publication evidence described in `docs/reflex-end-to-end-smoke.md`.

## Publication preparation

Issue #4 has a deterministic local preparation path. It generates a reviewable catalog candidate, matching channel-index candidates and provenance record without mutating GitHub:

```bash
npm run prepare-publication -- \
  --catalog catalog/v1/catalog.json \
  --manifest /path/to/manifest.json \
  --signature /path/to/signature.json \
  --package /path/to/<gameId>-<version>.pbg \
  --trust-store trust/v1/publisher-keys.json \
  --published-at 2026-09-14T08:00:00Z \
  --output /tmp/catalog.candidate.json \
  --channels-output-dir /tmp/catalog-v1-candidate \
  --provenance /tmp/publication.provenance.json
```

Preparation derives the channel, Release tag/URL, asset hash/size, catalog metadata and compatibility projection from package inputs, validates all integrity-envelope hashes, and verifies a publisher signature against an active key when one is present. It then regenerates stable/test projections and runs all available consistency gates. Reusing an existing exact game/version is rejected.

The generated provenance records `cryptographicSignatureVerified: true` for signed packages and `false` for the explicit unsigned First MVP profile; it initially records `componentPayloadsVerified: false` and `fullPackageVerification: false`. It additionally binds SHA-256 hashes of the candidate catalog and all generated channel documents. Run `npm run verify-full-package` with a clean `PartyBeam.Platform` checkout to invoke the canonical .NET verifier and produce finalized provenance bound to the exact verifier commit and package bytes, plus the trusted key when the package is signed. `npm run publish-github-release` then performs a non-mutating authorization/collision preflight by default; explicit `--execute` creates the Release, uploads one non-replaceable asset and verifies its anonymous public bytes. A prepared candidate alone is still not authorization to create the public GitHub Release.

See `docs/publication-workflow.md`.

## CI policy

GitHub Actions are currently **disabled intentionally** until the planned self-hosted runner is configured. Validation logic stays in repository scripts so it can be run locally now and invoked unchanged by the future self-hosted workflow.

See `docs/ci-policy.md`.

## Trust model

PartyBeam MVP accepts only official first-party publications. The schema nevertheless carries explicit publisher identity so a future approved external publisher can be represented without redefining game or release identity.

A catalog entry is an official publication statement, not permission to run arbitrary native code. Package integrity/authenticity, runtime sandboxing, capability enforcement and Game Contract compatibility remain separate concerns.

## Version and identity rules

- `gameId` is stable across all releases of one game;
- `publisher.id` is explicit and stable;
- each `(gameId, version)` pair identifies one immutable package release;
- `version` is SemVer 2.0.0;
- stable releases cannot contain a SemVer prerelease suffix;
- test releases use SemVer prerelease versions;
- catalog delisting does not invalidate a previously downloaded verified compatible package;
- package bytes or logical package identity for an already published exact version must never be silently replaced.

See `docs/catalog-contract-v1.md` for the full catalog contract rationale.
