# Releasing

> **This repository is archived.** Releases are now made from
> [prebid/prebid-mobile-flutter](https://github.com/prebid/prebid-mobile-flutter). Before the first release there,
> point each package's pub.dev automated publishing at that repository (step 2
> under **One-time setup**).

Each package is versioned and published on its own. Publishing runs in
GitHub Actions ([`release.yml`](.github/workflows/release.yml)) through
[pub.dev automated publishing](https://dart.dev/tools/pub/automated-publishing),
so nobody needs a pub.dev token on their machine.

| Package | Tag |
|---|---|
| `prebid_mobile_sdk` | `prebid_mobile_sdk-v<version>` |
| `prebid_mobile_sdk_gam` | `prebid_mobile_sdk_gam-v<version>` |
| `prebid_mobile_sdk_admob` | `prebid_mobile_sdk_admob-v<version>` |
| `prebid_mobile_sdk_max` | `prebid_mobile_sdk_max-v<version>` |

## One-time setup

pub.dev can only enable automated publishing for a package that already
exists, so the **first version of each package is published by hand**:

```bash
cd packages/prebid_mobile_sdk && flutter pub publish        # core first
cd ../prebid_mobile_sdk_gam && flutter pub publish
cd ../prebid_mobile_sdk_admob && flutter pub publish
cd ../prebid_mobile_sdk_max && flutter pub publish
```

Then tag each published version and push the tags. The Release workflow sees
the version is already on pub.dev, skips publishing, creates the GitHub
release and refreshes the docs with the release dates:

```bash
git tag prebid_mobile_sdk-v1.0.0 && git push origin prebid_mobile_sdk-v1.0.0
# same for prebid_mobile_sdk_gam, prebid_mobile_sdk_admob, prebid_mobile_sdk_max
```

For each package on pub.dev, open **Admin → Automated publishing**:

1. Enable **Publishing from GitHub Actions**.
2. Repository: `prebid/prebid-mobile-flutter`.
3. Tag pattern: the package's tag with `{{version}}` in place of the
   version, typed in full (`<package>` is not a placeholder pub.dev knows):
   `prebid_mobile_sdk-v{{version}}`, `prebid_mobile_sdk_gam-v{{version}}`,
   `prebid_mobile_sdk_admob-v{{version}}` or `prebid_mobile_sdk_max-v{{version}}`.
4. Optional but recommended: require the GitHub environment `pub.dev`, and in
   the GitHub repo settings add protection rules to that environment
   (required reviewers, tags only).

## Releasing a version

1. Bump `version:` in the package's `pubspec.yaml` and rename the
   `## [Unreleased]` section of its `CHANGELOG.md` to `## [<version>] - <date>`
   (contributors add their entries under `[Unreleased]`). If a companion needs a new core API, bump
   its `prebid_mobile_sdk: ^x.y.z` constraint too. For the core, also bump
   `pluginVersion` in `lib/src/internal/ortb.dart`, the version every bid
   request names (a test fails until it matches the pubspec). Bump the
   `version` in `android/build.gradle.kts` and `s.version` in the podspec to
   the same version (step 2's check fails until they match).
2. Add an entry for the new version at the top of the package's `releases`
   in [`website/src/data/compatibility.json`](website/src/data/compatibility.json)
   (native Prebid and ad SDK versions, minimum OS versions), then run
   `dart run melos run compatibility` to regenerate the README tables. CI
   fails while the newest entry disagrees with the package's
   `pubspec.yaml`, `build.gradle.kts`, podspec or `Package.swift`.
3. Open a PR; CI runs `pub publish --dry-run` for every package and scores
   them with [pana](https://pub.dev/packages/pana), the tool behind the pub.dev
   score (`dart run melos run score`, about 5 minutes). Every package must get
   160/160. Companions are scored against the core in the checkout through a
   local pub server, so their score is known before the core is published.
4. After merging, tag the commit on `main` and push the tag:

   ```bash
   git tag prebid_mobile_sdk-v1.0.1
   git push origin prebid_mobile_sdk-v1.0.1
   ```

5. The Release workflow checks that the tag matches `pubspec.yaml` and the
   CHANGELOG, analyzes and tests the package, publishes it, waits until
   pub.dev serves the new version and creates a GitHub release from the
   CHANGELOG section. When it succeeds, the docs are redeployed with the new
   release date.

**Order:** release `prebid_mobile_sdk` before any companion that depends on
its new version. A companion is checked against the oldest core it accepts,
the lower bound of its `prebid_mobile_sdk: ^x.y.z` constraint, not the core
in the checkout (`tool/check_released_core.sh`, also run by CI): its run
waits up to 10 minutes for that version to be on pub.dev, so the core and
companion tags can be pushed together, then analyzes and tests the companion
against the core's release tag. A companion that uses a core API added
since then fails until its constraint is raised to the core version that
adds it.

To check a package without publishing, run the Release workflow manually
(**Actions → Release → Run workflow**) and pick the package. That run only
does the dry run.

## Native SDK updates

- **Dependabot** opens one PR for the `org.prebid:*` Android artifacts of all
  packages, and one for a new major of the Swift packages.
- **[Native SDK check](.github/workflows/native-sdk-check.yml)** runs every
  Monday: it compares the newest Prebid releases (Maven Central, CocoaPods
  trunk) with `website/src/data/compatibility.json` and opens or updates an
  issue labeled `native-sdk-update` with a checklist. It covers what
  Dependabot can't: CocoaPods and minor iOS releases. Run it locally with
  `.github/scripts/native-sdk-check.sh --dry-run`.

A Prebid update touches Android and iOS together: bump the Gradle artifacts,
the podspec and `Package.swift` minimums, and `compatibility.json` in one PR,
then release as above. CI's compatibility check fails until they agree.

## Documentation

The site in [`website/`](website) deploys to GitHub Pages on every push to
`main` that touches it, a CHANGELOG or a native dependency, and after each
successful Release run.

### Release dates

Release dates come from pub.dev, not from the CHANGELOG headings or the tags:
each build reads every package's published versions from the pub.dev API
(`npm run releases`, which writes the untracked `src/data/releases.json`). A
version shows on the changelog page and the compatibility tables as
**Release pending** / **unreleased** until pub.dev serves it, then with its
publish date and the **latest** badge. Offline, the build falls back to the
tag dates. After publishing by hand, run the Release workflow by pushing the
tag (see above) or run **Actions → Deploy docs** to refresh the dates.

### Docs versions

`website/docs/` always describes the newest core release (the first
`prebid_mobile_sdk` entry in `compatibility.json`). Earlier core releases are
snapshotted automatically at build time (`npm run versions`): every
`prebid_mobile_sdk` version that is on pub.dev and has a
`prebid_mobile_sdk-v<version>` tag gets the docs and sidebar from that tag,
served at `/docs/<version>/` with an "unmaintained" banner and listed in the
navbar's version dropdown. Nothing is committed: `versions.json`,
`versioned_docs/` and `versioned_sidebars/` are generated and ignored.

So update `website/docs/` in the release PR, before tagging: the tag freezes
those pages as that version's docs once the next core version ships.
Companion releases don't get their own docs version. 

One-time setup: in the repo settings, **Pages → Source: GitHub Actions**.
