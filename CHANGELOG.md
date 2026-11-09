# Changelog

Release notes for VARYN pre-releases. Every release is an unsigned, experimental Windows x64 build.
Full notes and downloads live on [GitHub Releases](https://github.com/naraya07pedro-spec/VARYN/releases).
Older alphas (1 to 10) are described only on their release pages and in `docs/`.

## v0.1.0-alpha.12 (2026-11-06)

Five more owner-authorized, read-only API connectors in **Apps → More services**. Each one runs
Connect → provider token → API verification → Browse → Disconnect.

| App | What VARYN does |
| --- | --- |
| Slack | Verifies the workspace and lists up to 20 public channel names visible to the installed Slack app |
| Linear | Verifies the user and lists up to 20 issue identifiers and titles |
| HubSpot | Verifies read access to CRM contacts and lists up to 20 names |
| Dropbox | Verifies the account and lists up to 20 file/folder names |
| Discord Bot | Verifies a bot token and lists up to 20 servers; user tokens and self-bots are refused |

- Only hardcoded official provider endpoints are called. No writes, no message sending, no file-content
  download, and no automatic forwarding of private data to a model.
- Provider tokens can grant more access at the provider than VARYN uses. Scope them narrowly.
- Tests: `tests/test_more_api_alpha12.py` (mocked HTTP, no real accounts).
- Details: [docs/ALPHA12-FIVE-REAL-APP-CONNECTORS.md](docs/ALPHA12-FIVE-REAL-APP-CONNECTORS.md).
- Release asset: `VARYN-Windows-x64-v0.1.0-alpha.12-unsigned.zip`,
  SHA-256 `8e311f5636481c467e0700dc27a364ace8ade88299b265ad1e0949052ecf2268`
  (matches the digest GitHub reports for the asset).

## v0.1.0-alpha.11

Gmail, Google Calendar, Google Drive and Hostinger Email move from guide-only to real
Connect / Browse / Disconnect actions.

- **Google:** one Google OAuth Desktop login with read-only mailbox, calendar-list and Drive
  file-metadata scopes, granted on Google's own consent screen in the system browser. The owner must
  supply their own Google Cloud *Desktop OAuth client JSON* and enable the APIs. VARYN has no
  Google-verified public OAuth app, so restricted scopes may be blocked until test users or
  verification are configured.
- **Hostinger Email:** mailbox credentials checked over SSL IMAP (`imap.hostinger.com:993`), then
  read-only listing of inbox subjects and senders. Nothing is sent or marked read; credentials stay
  in process memory only.
- Tests: `tests/test_google_hostinger_alpha11.py` (mocked, no real accounts).
- Details: [docs/ALPHA11-REAL-GOOGLE-HOSTINGER-CONNECTIONS.md](docs/ALPHA11-REAL-GOOGLE-HOSTINGER-CONNECTIONS.md).

## v0.1.0-alpha.10

Locally bundled brand icons rendered from the SVGs in `assets/brand_svg/` (no icon downloads at
runtime) and a direct setup flow. Licenses: [assets/BRAND-LICENSES.md](assets/BRAND-LICENSES.md).
Details: [docs/ALPHA10-APP-LOGOS-AND-SETUP.md](docs/ALPHA10-APP-LOGOS-AND-SETUP.md).
