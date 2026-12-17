---
name: install-extension
description: Build this extension with a new version and install the bundle into Alga PSA (algapsa.com) through the browser. Use when asked to install, deploy, or publish the built extension to Alga. To only open or view the already-installed extension, use open-extension instead.
---

# Build the extension and install it into Alga PSA

Drive the browser with the `chrome-devtools` MCP tools. Take a fresh snapshot before each click; uids change between snapshots.

## 1. Build a bundle with a new version

Alga needs a different version on every install, and the build does **not** bump it.

1. Increase the patch number of `"version"` in the root `manifest.json` (e.g. `0.0.170` → `0.0.171`).
2. Run `npm run build:alga`.

This produces `dist/bundle.tar.zst` and `dist/manifest.json` (a copy of the root manifest). Check that `dist/manifest.json` carries the new version.

## 2. Open the Extensions page

Navigate to `https://algapsa.com/msp/extensions`.

If a login form appears, run `printenv ALGA_EMAIL ALGA_PASSWORD` in Bash to get the email and password (the two lines of output, in that order), sign in with those values, press **Sign in**, then navigate to the URL again. The variables come from the `env` block of the gitignored `.claude/settings.local.json`. If they are not set, ask the user for the credentials instead of searching the repo for them. The browser usually keeps its session, so the form often does not appear.

The page is ready when the heading **Extension Management** and the tabs **Manage** / **Install** are shown.

## 3. Upload the bundle and manifest

1. Click the **Install** tab and wait for the text `Extension Bundle (.tar.zst)`.
2. Use `upload_file` on the **Extension Bundle (.tar.zst)** button with the absolute path of `dist/bundle.tar.zst`. Use `upload_file`, not drag and drop.
3. Click **▶ Advanced Options**, then use `upload_file` on the **Browse** button under **Custom Manifest (optional override)** with the absolute path of `dist/manifest.json`. The manifest text lands in the textarea; the snapshot does not show its value.
4. Click **Install**.
5. Wait (up to ~90 s) for the visible text `Extension installed`. Beneath it the page shows `com.swo.extension v<version>` — confirm it is the version you just built.

## 4. Open the extension page

Reload the page (the sidebar does not pick up the new install until a reload), then follow step 2 of the `open-extension` skill.
