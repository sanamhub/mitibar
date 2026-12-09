# Runbook: release MitiBar

Owner: maintainer. Approver: a second maintainer. Decided in ADR-0003 and ADR-0010. The tag is
`vX.Y.Z`; the display name is MitiBar and every identifier is `mitibar` (ADR-0006). The workflow
creates a **draft**; a second maintainer installs the assets and publishes it.

## Before tagging

1. CI green on all 3 OSes. `docs/runbooks/widget-manual-test.md` completed on Windows, macOS and
   Linux for this version (attach the ticked copy to the release PR).
2. `Cargo.toml` and `Packager.toml` have the new `version`; the changelog has a
   `## [X.Y.Z] - YYYY-MM-DD` section; `cargo xtask release-check X.Y.Z` passes.
3. The `nepdate` and `nepdate-patro` dependencies are exact published versions and `Cargo.toml`
   has no `[patch.crates-io]` section. **A patch is a release blocker:** remove it, wait for the
   SDK release, or publish the SDK change first. A release never ships a git dependency.
4. `docs/benchmarks-widget.md` has current numbers from a quiet machine (ADR-0001 §C), and no
   row is LOADED. Idle memory is judged on private bytes (ADR-0007). The 1.0.0 build shipped
   without a quiet five-minute row; take one for the next release. A pre-release
   (`X.Y.Z-beta.N`) may go out without the quiet rows, as long as its changelog section says the
   performance targets are not yet confirmed.
5. `cargo xtask ci` passes locally.
6. The README, `docs/benchmarks-widget.md`, the manual test runbook and the MitiBar pages on
   the NepDate site describe the new behaviour and do not call the build a preview or name the
   previous beta. Leave the old versions in `CHANGELOG.md`, the ADRs and the dated benchmark
   rows. `MITIBAR_VERSION` in `nepdate/site/src/data/ports.ts` still names the published release
   until the tag exists; it moves in [After releasing](#after-releasing).

## Build the packages locally (optional)

Windows and Linux build their own host package; macOS builds both arches and joins them:

```bash
cargo xtask package                  # Windows: NSIS + portable zip, Linux: AppImage + deb
# macOS:
rustup target add aarch64-apple-darwin x86_64-apple-darwin
cargo build --profile release-widget --target aarch64-apple-darwin
cargo build --profile release-widget --target x86_64-apple-darwin
mkdir -p target/universal/release-widget
lipo -create -output target/universal/release-widget/mitibar \
  target/aarch64-apple-darwin/release-widget/mitibar \
  target/x86_64-apple-darwin/release-widget/mitibar
MITIBAR_BINARIES_DIR=target/universal/release-widget cargo xtask package
```

Outputs are in `dist/` (override with `CARGO_TARGET_DIR` for the build cache, not for `dist/`).
`cargo xtask package` needs `cargo-packager` 0.11.8; the release workflow installs it with
`cargo install cargo-packager --version 0.11.8 --locked`.

| OS | Formats |
|---|---|
| Windows x86_64 | NSIS `.exe` installer (per-user, no admin) and a portable `.zip` |
| macOS universal | `.dmg` containing `MitiBar.app`; `LSUIElement` is set, so no Dock icon |
| Linux x86_64 | `.AppImage` and `.deb` |

## Check the downloads

`SHA256SUMS` uses one line per asset: `<sha256>  <filename>`. The SBOM is
`MitiBar-<version>.cdx.json` (CycloneDX 1.5, JSON).

```bash
sha256sum -c SHA256SUMS
gh attestation verify mitibar_<version>_x64-setup.exe --repo sanamhub/mitibar
```

On Windows without `sha256sum`:

```powershell
Get-Content SHA256SUMS | ForEach-Object {
  $hash, $name = $_ -split '\s+', 2
  $actual = (Get-FileHash -Algorithm SHA256 $name).Hash.ToLower()
  if ($actual -ne $hash) { throw "$name: checksum mismatch" }
  "$name ok"
}
```

## Install and uninstall

### Windows

1. Run `mitibar_<version>_x64-setup.exe` (cargo-packager names the installer after the binary
   and version). It installs for the current user without administrator rights. The portable
   alternative is `MitiBar-<version>-windows-x64-portable.zip`; unpack it anywhere and run
   `MitiBar.exe`.
2. The installer adds Start Menu and uninstall entries. It does not create a login item; that
   happens only when the app starts with the default `launch_at_login = true` (or the setting is
   turned on).
3. Uninstall from Settings > Apps > MitiBar, or run the uninstaller in the install folder. The
   per-user install folder is `%LOCALAPPDATA%\Programs\MitiBar` (not
   `%LOCALAPPDATA%\MitiBar`, which is the log folder on case-insensitive Windows).
4. Check the app left no login item:
   `reg query HKCU\Software\Microsoft\Windows\CurrentVersion\Run /v mitibar` must report that
   the value does not exist, and `%LOCALAPPDATA%\Programs\MitiBar` must be gone.
   Settings live in `%APPDATA%\mitibar` and logs in `%LOCALAPPDATA%\mitibar`; the uninstaller
   keeps both on purpose. Remove those folders by hand if the test needs a clean profile.

### macOS

1. Open the `.dmg`, drag `MitiBar.app` to `/Applications`, eject the disk image. Unsigned
   builds show the Gatekeeper warning: Control-click the app, choose Open, then confirm.
2. Quit from the menu-bar icon. Uninstall: drag `MitiBar.app` from `/Applications` to the Trash.
3. Remove the per-user state if needed: `~/Library/Application Support/mitibar` (settings and
   log). If "Launch at login" was on, also remove MitiBar from System Settings > General >
   Login Items.
4. A signed and notarized 1.0 build must open without the Gatekeeper bypass.

### Linux

1. AppImage: `chmod +x MitiBar-<version>-linux-x86_64.AppImage` and run it. It needs a desktop
   session with a tray (StatusNotifier/AppIndicator), fontconfig, xkbcommon and D-Bus. The
   renderer is software, so no OpenGL or GBM is needed. MitiBar uses no GTK or WebKit. The
   AppImage and `.deb` names below are the expected cargo-packager names; confirm them against
   the first workflow run.
2. Debian/Ubuntu: `sudo apt install ./MitiBar-<version>-linux-amd64.deb` (or `dpkg -i` followed
   by `apt-get -f install`). Uninstall with `sudo apt remove mitibar`.
3. Settings and log live in `~/.config/mitibar` and `~/.local/share/mitibar`. Remove those
   folders for a clean-profile test. A login item is
   `~/.config/autostart/mitibar.desktop`; remove it if it was enabled.

## Smoke test after installing

Do this on each OS on a clean user account, with the network disconnected or a firewall log open:

1. The tray/menu bar shows today's BS day. Compare the date with
   the wall clock and an independent Nepali calendar and with the wall clock.
2. Open the popup: the header shows the BS long date, weekday, AD date in the language's digits,
   and the clock. The month grid shows today, the AD day, the tithi and the next-holiday line.
3. Click today's cell: the detail card shows the tithi, holiday and events. Copy BS and AD, then
   paste into a text editor and check the exact strings.
4. Open Convert from the header and convert `2081/01/01` both ways; open the Days tab and check a
   one-month span. Open Settings from the tray: switch to Nepali, back to English, change the
   theme, close and reopen the popup. The app must still be responsive.
5. Quit from the tray. Launch again: one tray icon, not two, and the second launch opens the
   first instance's popup. On Windows, confirm no second process remains.
6. One-click update from the installed previous build. Install the previous published build,
   press Check for updates, then Download and install, and confirm the app checks the minisign
   signature and replaces the running copy with this build. Start from 1.1.0 or later: 1.0.0
   has no one-click update, and 1.1.0 is the first build that can install one.
7. No network while automatic checks are off and Settings is closed: on Windows, Resource Monitor
   or `Get-NetTCPConnection -OwningProcess <pid>` shows no connections; on macOS/Linux,
   `lsof -i -p <pid>` is empty. The app has no telemetry. The only connections are Check for
   updates when that button is pressed, and, with the automatic switch on, one when Settings opens,
   at most once a day; both go to GitHub only (ADR-0011, ADR-0013). With the switch on and the
   network disconnected, opening Settings shows no error and the next open after the network is
   back still checks.
8. Uninstall and repeat the cleanup check in the OS section above.

## Known gaps after 1.0.0

These remain open after 1.0.0 and are the first work for a patch or 1.1.

| Gap | Today | Needed next |
|---|---|---|
| Signing credentials | The Windows and macOS signing steps exist and are gated on `WINDOWS_SIGNING_ENABLED` / `MACOS_SIGNING_ENABLED`, but no certificate, Developer ID or notarization secrets are configured here. Until then releases ship unsigned and say so. | Apply to SignPath Foundation for the free Windows certificate, and provision an Apple Developer ID plus notarization secrets, then verify a signed asset. SignPath Foundation is the planned provider, not Azure Artifact Signing. ADR-0003 stays as written; a new ADR records the provider once SignPath approves. |
| Signing not exercised | The release workflow runs the signing steps only when the repository variable is true, but no workflow run has exercised the tools. | A `workflow_dispatch` dry run with both variables on, on all 3 OSes. |
| Windows ARM64 package | The 1.0.0 release built the arm64 installer and portable zip; neither has been installed on ARM64 hardware. | Install the 1.0.0 arm64 package on a real ARM64 machine. |
| Quiet performance | The 1.1.0 five-minute row is 32.34 MB private, 63.40 MB working set and 0.123 % of one core, but LOADED (22.5 % before, 27.8 % during). The last quiet software row was 34.68 MB and 0.335 %. | A quiet 5-minute row that passes private bytes and CPU on the shipped build, and quiet cold starts. |
| Text quality at 100 % and 200 % | Windows x64 was checked with 55 software/femtovg sheets: every conjunct, reph and matra is the same, none is wrong. macOS and Linux were not checked. | Check text quality on macOS and Linux and tick the checklist line. |
| Keyboard and focus rings | Interaction tests and eight focus snapshots cover Windows x64. The settings zone rows stay pointer-only, and macOS and Linux were not run. | Tick the keyboard line on all 3 OSes and decide whether the zone list needs keyboard navigation. |
| macOS and Linux packages | Built in the 1.0.0 release; not installed locally on this Windows machine. | Install both on a clean VM and complete the 3-OS manual checklist. |

## Releasing

```bash
git tag vX.Y.Z
git push origin vX.Y.Z
```

`release-mitibar.yml` runs `preflight`, builds and packages on the 3 OSes (signing only where
`WINDOWS_SIGNING_ENABLED` or `MACOS_SIGNING_ENABLED` is `true`), computes `SHA256SUMS`, creates
the CycloneDX SBOM, attests the artifacts, and waits for the `production` approval. It then
creates a **draft** GitHub Release with the changelog section and every asset; it never
publishes.

A second maintainer downloads each artifact, checks it against `SHA256SUMS` and the
attestation, runs the ticked manual test and the smoke test above on a clean VM or user account,
then publishes the draft. The release notes name any unsigned build warnings.

## After releasing

- [ ] Read the release page: notes match the changelog, the draft is now published, and the assets
      include the installers, `SHA256SUMS` and the SBOM.
- [ ] Check the release notes call the build unsigned, not a preview. If they do not, edit the
      published release and fix `.github/workflows/release-mitibar.yml` before the next tag.
- [ ] Check `gh attestation verify` on one asset from a different machine.
- [ ] Date the released section and add a new empty `## [Unreleased]` to `CHANGELOG.md`.
- [ ] Record the release in the maintainer notes.
- [ ] In `nepdate`, set `MITIBAR_VERSION` in `site/src/data/ports.ts` to the released version. Do
      this only after the GitHub release is published, so every download link resolves.
- [ ] Run `bun install --frozen-lockfile`, `bun run check` and `bun run build` in `site/`. The
      site uses bun and has no `package-lock.json`, so `npm ci` fails.
- [ ] Open the site pull request. Check its Cloudflare preview at `/mitibar/` and
      `/docs/apps/mitibar/`, then merge it.
- [ ] Confirm the production deployment. If Workers Builds did not run for the merge, run
      `npx wrangler deploy` from `site/`. Then check:
  - [ ] `/mitibar/` shows `Version X.Y.Z`.
  - [ ] `/docs/apps/mitibar/` shows `MitiBar X.Y.Z`.
  - [ ] Every download link points at `releases/download/vX.Y.Z/`, including the SBOM and
        `SHA256SUMS`.
  - [ ] `/llms-full.txt` and `/llms-small.txt` name `MitiBar X.Y.Z`, and no current page names
        the previous version.
- [ ] Check that the MitiBar README badge resolves to the new version, not a pre-release.
- [ ] Search both repositories for the previous version with `git grep -n <previous version>`.
      Fix current pages. Leave `CHANGELOG.md`, the ADRs and dated benchmark rows as history.

## Rolling back

A desktop release is rolled back by hiding it, not deleting it:

1. Edit the GitHub Release, tick **Set as a pre-release**, and save. It leaves "latest".
2. Edit the previous good release and mark it **latest**.
3. Add a note to the broken release: what fails, the workaround, and the fixed version.
4. Fix forward with a patch version (`X.Y.Z+1`). Never reuse a tag or replace an asset in place:
   people may already have the old bytes.
5. If the failure is a bad login item or installer, the runbook owner removes it from the
   affected OS as described above. The app has no auto-update, so users keep the version they
   installed until they download the fixed one.


