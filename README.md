# Universal AI Bridge — updates

Public distribution metadata for the Universal AI Bridge Firefox extension.

## Update manifest

Firefox reads the update manifest from:

`https://raw.githubusercontent.com/RobercikAndTheQuintessence/universal-ai-bridge-updates/main/updates.json`

The add-on ID is `universal-ai-bridge@quintessence.local`.

## Release files

Signed XPI packages will be stored in this repository under `releases/` and referenced by HTTPS URLs in `updates.json`.

Only public, Mozilla-signed extension packages and update metadata belong here. Never commit bridge tokens, local configuration, Kurczak/Kubełek data, or unsigned development secrets.

## Publishing a new version

1. Build the extension and submit the XPI to AMO as unlisted for signing.
2. Obtain the signed XPI.
3. Add the signed package under `releases/`.
4. Update `updates.json` with the new version and the exact HTTPS download URL.
5. Verify the raw update manifest and signed XPI URLs before announcing the release.


## Firefox data collection declaration

The extension reads visible page content and the current page URL from supported AI chat tabs, then forwards the requested diagnostic snapshot to a loopback service on the same Android device (`127.0.0.1`). The staging build does not send snapshots to a remote server.

The Firefox manifest declares these required data categories because they are part of the bridge's functionality:

- `browsingActivity` — the current supported page URL.
- `personalCommunications` — chat messages visible in the conversation.
- `websiteContent` — visible text and page content used by the snapshot.

The extension's Android minimum Firefox version is 142, where Firefox's built-in data consent UI is supported. Desktop Gecko minimum is 140.

## Automated unlisted releases

The repository includes a GitHub Actions workflow at .github/workflows/release.yml.
Once the clean extension source is committed under extension/, a maintainer can run it from Actions → Sign and publish Firefox update → Run workflow.

One-time repository setup:
- Create AMO API credentials at https://addons.mozilla.org/developers/addon/api/key/.
- In this repository open Settings → Secrets and variables → Actions → New repository secret.
- Add AMO_JWT_ISSUER (the AMO JWT issuer/API key) and AMO_JWT_SECRET (the AMO JWT secret).
- Never put either value in source files, commits, issues, or chat messages.

The workflow validates the extension, signs it through Mozilla as unlisted using web-ext, stores the signed XPI under releases/, updates updates.json, verifies the package, and commits the release. It does not publish the add-on publicly on AMO.

Do not run the workflow until the extension source has been moved into this repository and its local bridge authentication no longer embeds a private token in the downloadable XPI.
