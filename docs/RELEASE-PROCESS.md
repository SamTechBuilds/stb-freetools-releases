# Release process

One app at a time. Nothing is published until every check below passes.

## Naming

| Item | Format | Example |
|---|---|---|
| Git tag | `<slug>-v<major>.<minor>.<patch>` | `unitwise-v1.0.0` |
| Release title | `<App name> <version>` | `UnitWise 1.0.0` |
| APK asset | `<slug>-<version>.apk` | `unitwise-1.0.0.apk` |
| Checksum asset | `<slug>-<version>.apk.sha256` | `unitwise-1.0.0.apk.sha256` |

Slugs: `unitwise`, `billbuddy`, `paperlens`, `stashmap`. `versionName` in the APK must equal the tag version;
`versionCode` must be higher than every earlier release of that app.

## 1. Build a signed release APK (in the app's private source project)

Build a **release** variant signed with the app family's permanent key (see
[SIGNING.md](https://github.com/SamTechBuilds/stb-apps/blob/main/docs/android/SIGNING.md)). Never a debug build,
never a new key for an update.

## 2. Verify the file

With Android build-tools (or an equivalent APK parser):

```
apksigner verify --verbose --print-certs app-release.apk   # must pass; note the certificate SHA-256
aapt2 dump badging app-release.apk                           # package name, versionCode, versionName, minSdkVersion, targetSdkVersion
sha256sum app-release.apk                                     # or: Get-FileHash app-release.apk -Algorithm SHA256
```

Check: signed with release key (not debug) · package ID `com.samtechbuilds.<slug>` matches the catalogue ·
version matches the tag · certificate digest is the same as earlier releases of the app.

## 3. Publish on GitHub

1. *Releases → Draft a new release*, create the tag (e.g. `unitwise-v1.0.0`) on `main`.
2. Title `UnitWise 1.0.0`; notes from `templates/release-notes.en.md` + `templates/release-notes.ta.md`.
3. Attach `unitwise-1.0.0.apk` and `unitwise-1.0.0.apk.sha256`.
4. Save as **draft**, re-check the SHA-256 GitHub shows for the asset, then **Publish release**.

## 4. Record it

- Add a row to [RELEASES.md](../RELEASES.md) and to `apps/<slug>.md`; update the table in [README.md](../README.md).
- In the STB Apps website repository (`SamTechBuilds/stb-apps`), run `npm run release:add` with the same APK
  (it recomputes SHA-256/size and refuses unsigned files), set the app's status to `Available`
  (or `Update Available`), build, commit.
- After the website deploys, run `npm run release:sync -- <slug>` there to confirm the published file matches.
- Announce on Telegram with a link to the app page (not a direct file link).

## Updating an app

Same steps with a higher version and versionCode, signed with the **same** key. Users install the new APK over
the old one; their data is kept. On STB Apps the status becomes `Update Available`.

## Withdrawing a release

Mark the GitHub release as a pre-release or delete its asset, set the app to `Temporarily Unavailable` on STB
Apps, and note the reason in RELEASES.md. Never replace an asset with a different file under the same version.

## Optional backup

Upload the **same** APK to Google Drive (*Anyone with the link → Viewer*) and add its link as `mirrorUrl` in the
STB Apps release entry. GitHub Releases remains the primary download.
