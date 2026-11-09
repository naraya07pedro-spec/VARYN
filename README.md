# VARYN

VARYN is an experimental Windows desktop app (Python, Tkinter) that sends a request to an LLM provider or a connected app only after the owner has reviewed and approved that exact request.

[![CI](https://github.com/naraya07pedro-spec/VARYN/actions/workflows/memory-checks.yml/badge.svg?branch=main)](https://github.com/naraya07pedro-spec/VARYN/actions/workflows/memory-checks.yml?query=branch%3Amain)
[![Release](https://img.shields.io/github/v/release/naraya07pedro-spec/VARYN?include_prereleases&label=pre-release)](https://github.com/naraya07pedro-spec/VARYN/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-111827.svg)](LICENSE)

> Experimental alpha: unsigned Windows build, no external security review.

## Hiring manager quick scan

**Relevant roles:** backend / integration engineer (Python), API client and OAuth integration work, privacy-sensitive desktop tooling.

| What it shows | Where to check |
| --- | --- |
| Third-party API connectors that fail closed: malformed tokens, provider error payloads and redirect URLs never count as "connected" | [`varyn/more_api_connections.py`](varyn/more_api_connections.py), [`tests/test_more_api_alpha12.py`](tests/test_more_api_alpha12.py) |
| Google OAuth for a desktop client with PKCE, state check and read-only scopes; IMAP over TLS in read-only peek mode | [`varyn/google_oauth.py`](varyn/google_oauth.py), [`varyn/hostinger_imap.py`](varyn/hostinger_imap.py), [`tests/test_google_hostinger_alpha11.py`](tests/test_google_hostinger_alpha11.py) |
| Provider HTTP errors are sanitized: response bodies, headers and API keys never reach the UI, and failed calls are not retried | [`varyn/gateway_chat.py`](varyn/gateway_chat.py), [`tests/test_provider_http_diagnostics.py`](tests/test_provider_http_diagnostics.py) |
| The Telegram bot answers only an allowlisted owner, and each model call needs a second `/confirm` | [`varyn/telegram_channel.py`](varyn/telegram_channel.py), [`tests/test_owner_memory_telegram.py`](tests/test_owner_memory_telegram.py) |
| Imported ChatGPT export excerpts are stored encrypted with Windows DPAPI; the ZIP is read in place, never extracted | [`varyn/owner_memory_import.py`](varyn/owner_memory_import.py), [`varyn/dpapi_vault.py`](varyn/dpapi_vault.py), [`tests/test_owner_memory_telegram.py`](tests/test_owner_memory_telegram.py) |

CI ([`.github/workflows/memory-checks.yml`](.github/workflows/memory-checks.yml)) runs these test files on Ubuntu and Windows, plus a real Tk GUI test on the Windows runner.

## Run it

Needs Python 3.12 or newer with Tkinter (included in the python.org Windows installer).

```bash
git clone https://github.com/naraya07pedro-spec/VARYN.git && cd VARYN
python -m unittest discover -s tests -p "test_*alpha*.py"
python -m varyn.desktop
```

The second command runs the 21 connector tests (mocked HTTP, no network, about 2 seconds). The third opens the desktop app. Without an API key you can still use the offline simulated model.

Full suite: `python -m pip install -r requirements-recovery.txt`, then `python -m unittest discover -s tests` (1099 tests, about 100 s). It includes Windows-native sandbox probes (`tests/test_windows_*`) whose results depend on local OS permissions. In an audit run on 2026-11-09 (Windows 11, Python 3.15), 5 of those probes failed. CI runs them only on manual dispatch.

A prebuilt unsigned Windows ZIP is on the [releases page](https://github.com/naraya07pedro-spec/VARYN/releases). Check its SHA-256 against the release page before running it.

## What it does

- **Chat with a model you pick.** OpenRouter or DeepSeek, using your own API key, which is kept in memory only. Each request shows the exact outgoing text and a provider-reported price snapshot, then runs once after you approve it.
- **Read-only app connections.** GitHub, Notion, Netlify, Supabase, Slack, Linear, HubSpot, Dropbox, Discord bot, Google (Gmail, Calendar, Drive metadata) and Hostinger mail. Each one is verified against the provider's API before the app shows it as connected. Nothing is written.
- **Local tasks** stored in SQLite. Nothing runs on its own.
- **UI in English, Bahasa Indonesia, Español and Français.**

Architecture and trust boundaries: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md). Release history: [CHANGELOG.md](CHANGELOG.md).

## Scope and limits

Not proven yet:

- **Real accounts.** Connector tests use mocked HTTP. No connector has been checked end to end against a real account on the owner's PC.
- **Billing.** Prices are provider-reported estimates, not spending limits.
- **Security.** There has been no external review. The build is unsigned, and a provider token can grant wider scopes than VARYN uses.
- **Platforms.** The desktop app targets Windows. CI runs the gate tests on Ubuntu, but the GUI has not been tried on Linux or macOS.

Not built:

- autonomous agents or background task execution
- WhatsApp or LinkedIn connections (guide links only)
- sync with ChatGPT, Claude or Gemini accounts

Later experimental work sits in stacked draft PRs (#2 to #12) and is not part of `main`.

## Contributing and security

[CONTRIBUTING.md](CONTRIBUTING.md) · [SECURITY.md](SECURITY.md) · [Issues](https://github.com/naraya07pedro-spec/VARYN/issues)

**Author:** Evan Naraya · **License:** [MIT](LICENSE). Not affiliated with OpenAI, Anthropic, Google, OpenRouter or any integrated provider.
