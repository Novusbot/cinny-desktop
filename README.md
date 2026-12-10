# Cinny desktop (Telegram Edition fork)

Cinny is a matrix client focusing primarily on simple, elegant and secure interface. The desktop app is made with Tauri.

This repository is a fork of [cinnyapp/cinny-desktop](https://github.com/cinnyapp/cinny-desktop) with the
Cinny Telegram Edition modifications. The web frontend is **not** a symlink here — it is a git submodule
pointing at [Novusbot/cinny](https://github.com/Novusbot/cinny), pinned to an exact commit recorded in this
repository — either the current `dev` commit (monthly cycle) or a fork tag `vX.Y.Z-tg.N` (releases).
That is what lets CI check out the repository and build it.

## Getting a build

One button. Nothing builds on its own — you ask for an installer when you want one:

* Open the **Actions** tab of this repository.
* Click **Windows build** in the list on the left.
* Click the green **Run workflow** button.
* Wait ~11 minutes.
* Open the run that started, scroll to **Artifacts**, download `cinny-windows`.
* Unzip it — inside are `Cinny_desktop-x86_64.msi` and `Cinny_<version>_x64-setup.exe`. Send either one
  to your colleagues.

Pushing to `dev` does **not** trigger a build, so you can commit as often as you like.

Artifacts are kept for 30 days. After that, run the workflow again to build a fresh one.

Installers are **not code-signed**, so Windows SmartScreen will warn on first run. Choose
*More info* → *Run anyway*.

There is no auto-updater in the fork: `tauri-plugin-updater` and its release signing keys were removed.
To give colleagues a new version, run the workflow again and send them the new installer.

## Local development

Firstly, to setup Rust, NodeJS and build tools follow [Tauri documentation](https://v2.tauri.app/start/prerequisites/).

Now, to setup development locally run the following commands:
* `git clone --recursive https://github.com/Novusbot/cinny-desktop.git`
* `cd cinny-desktop/cinny`
* `npm ci`
* `cd ..`
* `npm ci`

If you already cloned without `--recursive`, run `git submodule update --init --recursive`.

To build the app locally, run:
* `npm run tauri build`

To start local dev server, run:
* `npm run tauri dev`

### If DMG bundling fails

`bundle_dmg.sh` may fail after `CinnyT.app` was already built. The `.app` is usable as-is; only
the installer was not produced. The usual cause is a temporary disk image left mounted by an
earlier attempt:

```bash
hdiutil info | grep -Ei 'Cinny|dmg\.'
diskutil eject /Volumes/dmg.XXXXXX
rm -f src-tauri/target/release/bundle/macos/rw.*.dmg
npm run tauri build
```

To build only the `.app` (no DMG) for a quick check:

```bash
npm run tauri build -- --bundles app
```

The `STATIC_VCRUNTIME is deprecated` warning is Windows-only and does not affect the macOS build.

## Monthly cycle: shipping a Windows build to colleagues

You code and push as often as you like. Once a month, when you want to hand colleagues a fresh build:

1. Merge and push your web changes to `dev` in [Novusbot/cinny](https://github.com/Novusbot/cinny).
2. Pin the submodule to that new commit:
   ```bash
   cd cinny && git fetch origin && git checkout origin/dev && cd ..
   git add cinny && git commit -m "chore: pin cinny submodule to current dev"
   ```
3. Push the desktop repo: `git push origin dev`. If you touched `.github/workflows/*`, also
   `git push origin dev:main` — `main` is the default branch, and GitHub only offers **Run workflow**
   for workflows that exist there.
4. Click **Run workflow** on the **Windows build** page (see *Getting a build* above), wait ~11 minutes,
   download the `cinny-windows` artifact from the **Actions** tab.
5. Send the installer to your colleagues.

> **Step 2 is not optional.** The desktop app is built from exactly the submodule commit recorded in this
> repository — not from the latest `dev` of the web repo. If you push web changes and forget to pin them,
> colleagues get a Windows build with the old frontend and no error anywhere.

## Bumping a release

A release adds a version number and a tag on top of the monthly cycle above.

The web frontend version defines the release version. Keep it in sync in four places:
`cinny/package.json`, `package.json` (and `package-lock.json`), `src-tauri/Cargo.toml`
(plus `Cargo.lock`) and `src-tauri/tauri.conf.json`.

The canonical way to bump everything at once:
```bash
npm run bump 5.0.2
```
It updates the npm version, `Cargo.toml`, `Cargo.lock`, `tauri.conf.json` and switches the
`cinny` submodule to the latest tag.

Then tag the web repo and pin the submodule to it, otherwise CI builds an arbitrary revision:
```bash
cd cinny && git tag -a v4.12.8-tg.1 -m "..." && git push origin v4.12.8-tg.1
cd .. && git -C cinny fetch --tags && git -C cinny checkout v4.12.8-tg.1
git add cinny && git commit -m "chore: pin cinny submodule to v4.12.8-tg.1"
```
Push the desktop repo (`git push origin dev`), then run the **Windows build** workflow as described in
*Getting a build*.

Installers stay **not code-signed**, and there is **no auto-updater** in the fork: to give colleagues a new
version, run the workflow again and send them the new installer.

> `npm run tauri` copies this repository's `config.json` into `cinny/` before building. If you edit
> `config.json` here, the submodule working tree becomes dirty — that is expected, do not commit it into `cinny/`.
