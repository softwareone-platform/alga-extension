---
name: configure-extension
description: Configure the installed SoftwareOne extension in Alga PSA (algapsa.com) with the SoftwareOne API endpoint and token so it becomes Active. The extension cannot be used until this is done. Use when asked to configure, set up, activate, or run the extension in Alga.
---

# Configure the SoftwareOne extension so it can run

A freshly installed extension is **Unconfigured** and shows only its Settings tab. It needs a SoftwareOne API endpoint and token before anything else works.

This does not build or install; use `install-extension` for that.

## 1. Get the values

Run `printenv SWO_API_URL SWO_API_TOKEN` in Bash. The two lines of output are the API endpoint and the API token, in that order. They come from the `env` block of the gitignored `.claude/settings.local.json`. If they are not set, ask the user for them instead of searching the repo.

## 2. Open the extension page

Follow the `open-extension` skill. Everything below happens inside the **Extension App** iframe.

The page header shows the title **SoftwareOne**, a status badge (**Unconfigured**, **Disabled**, **Active**, or **Error**), and an **Edit** button.

## 3. Enter the endpoint and token

1. Click **Edit**. A drawer titled **SoftwareOne Settings** opens.
2. Fill **API Endpoint** with the value of `SWO_API_URL`.
3. Fill **API Token** with the value of `SWO_API_TOKEN`. When a token is already saved the field holds a placeholder, not the real token, so always fill it again.
4. Leave **Note** as it is and click **Save**.

## 4. Check the result

Take a fresh snapshot. The extension is configured when the badge reads **Active** and the tabs **Agreements**, **Subscriptions**, **Orders**, and **Statements** appear next to **Settings**.

If the badge reads **Error**, a card under the header shows the message; report it to the user as is. If the badge reads **Disabled**, the values are saved but the extension was turned off: the menu next to **Edit** has **Enable**, which asks for a note.
