---
name: open-extension
description: Open the already-installed SoftwareOne extension page in Alga PSA (algapsa.com) in the browser, without building or installing anything. Use when asked to open, view, check, or look at the extension in Alga.
---

# Open the installed extension in Alga PSA

This only opens the extension that is already installed. It does not build, bump the version, or install; use the `install-extension` skill for that.

Drive the browser with the `chrome-devtools` MCP tools. Take a fresh snapshot before each click; uids change between snapshots.

## 1. Open the Extensions page

Navigate to `https://algapsa.com/msp/extensions`.

If a login form appears, run `printenv ALGA_EMAIL ALGA_PASSWORD` in Bash to get the email and password (the two lines of output, in that order), sign in with those values, press **Sign in**, then navigate to the URL again. The variables come from the `env` block of the gitignored `.claude/settings.local.json`. If they are not set, ask the user for the credentials instead of searching the repo for them. The browser usually keeps its session, so the form often does not appear.

The page is ready when the heading **Extension Management** and the tabs **Manage** / **Install** are shown.

## 2. Open the extension page

1. In the left sidebar, under **EXTENSIONS**, click **SoftwareOne**. If it was installed moments ago and is missing, reload the page first.
2. The URL becomes `https://algapsa.com/msp/extensions/<extension-id>/`. The extension UI renders inside an iframe named **Extension App**, served from `*.apps.algapsa.com`; its content appears nested under that iframe in `take_snapshot`.

If **SoftwareOne** is not in the sidebar even after a reload, the extension is not installed. Say so instead of installing it, unless installing was asked for.

The **Manage** tab on the Extensions page also lists `com.swo.extension` with its status (`Enabled` / `Ready`) and a **Debug** link to the extension's log console.
