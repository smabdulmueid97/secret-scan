<div align="center">

# secret-scan

**Find leaked API keys, tokens and passwords in your code before you commit or share it.**

Paste code or text, get a verdict in seconds. Free, no sign up, runs entirely in your browser, nothing leaves your device.

[![License: MIT](https://img.shields.io/github/license/smabdulmueid97/secret-scan?style=flat-square)](https://github.com/smabdulmueid97/secret-scan/blob/main/LICENSE)
[![Stars](https://img.shields.io/github/stars/smabdulmueid97/secret-scan?style=flat-square)](https://github.com/smabdulmueid97/secret-scan/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/smabdulmueid97/secret-scan?style=flat-square)](https://github.com/smabdulmueid97/secret-scan/commits/main)

**[▶ Try it in 10 seconds — live demo](https://smabdulmueid97.github.io/secret-scan/)**

No signup. No backend. No network calls.

</div>

---

## Demo video

<video src="docs/demo-video.mp4" controls width="100%"></video>

> A 15 second walkthrough: paste code, scan, get a verdict, copy the redacted version.

## Screenshots

| Mobile | Desktop |
|---|---|
| ![Mobile](screenshot-mobile.png) | ![Desktop](screenshot-desktop.png) |

> Tested at 360 / 768 / 1280 px — no horizontal overflow, no clipped buttons.

## What it does

| Check | What it finds |
|---|---|
| AWS access keys | AKIA and ASIA key IDs, plus secret key assignments |
| GitHub tokens | Classic, fine grained and OAuth tokens |
| OpenAI and API keys | sk- keys and Google API keys |
| Stripe keys | Live and restricted keys |
| Slack tokens | Bot, user and webhook tokens |
| Private keys | PEM blocks for RSA, EC and OpenSSH keys |
| Passwords in code | Hardcoded password assignments |
| Tokens and JWTs | Bearer tokens and JSON Web Tokens |
| Database URLs | Connection strings with an embedded password |
| High entropy strings | Long random looking strings worth a manual check |

For every finding it shows the severity, the line number, a redacted preview, why it matters, and how to fix it. One click copies a redacted version of your text, or downloads it as a file.

## Why this exists

Keys get pasted into chats, screenshots, public repos and AI prompts, then copied, indexed and scraped. A leaked key can be picked up fast once it is public. Scanning takes seconds and costs nothing. This tool exists so the check happens before the share, not after the breach.

## Quick start

Open the live demo, or run it locally:

```bash
git clone https://github.com/smabdulmueid97/secret-scan.git
cd secret-scan
open index.html
```

No build step, no dependencies, no server. It is one static HTML file.

## Usage

1. Paste code, a config file, a log snippet, or any text.
2. Click **Scan for secrets**.
3. Read the verdict: clean, or a list of findings with severity and line numbers.
4. Click **Copy redacted version** to share a safe copy, or **Download redacted file**.

Try the built in sample first: click **Try a sample** to load a config with 7 planted secrets and see what the scan catches.

## How it works

Everything runs client side in the page. Your text is matched against patterns for known secret formats, then checked for high entropy strings using Shannon entropy. Nothing is sent to a server, there is no analytics, and nothing is stored.

> If a secret was ever shared publicly, redacting the copy does not make the original safe. Revoke it and rotate it.

## Related repos

- [prompt-injection-scanner](https://github.com/smabdulmueid97/prompt-injection-scanner) — scan a prompt for injection patterns before you send it.
- [ai-cost-calculator](https://github.com/smabdulmueid97/ai-cost-calculator) — estimate what an AI feature costs before you build it.
- [nlp-playground](https://github.com/smabdulmueid97/nlp-playground) — client side NLP toolkit in the browser.

## License

MIT — use it, sell with it, no attribution required.
