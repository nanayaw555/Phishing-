<div align="center">

# 🔴 TikTok Capture Server — Security Review

### Dark cyberpunk-themed documentation for a credential-handling demo

![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?style=for-the-badge&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-Backend-000000?style=for-the-badge&logo=express&logoColor=white)
![Security](https://img.shields.io/badge/Security-Awareness-red?style=for-the-badge&logo= shieldsdotio&logoColor=white)
![Status](https://img.shields.io/badge/Status-Review%20Required-orange?style=for-the-badge)

[📖 Documentation](#overview) · [🛡️ Security notes](#security-review) · [🎞️ Demo animation](#visual-demo) · [🐛 Report an issue](../../issues)

</div>

---

## Overview

This repository contains an Express-based Node.js server with routes that accept account-related form data, write records to a local log, and can send notifications through the Telegram Bot API. It also serves static files from the `public` directory.

**Important:** the supplied implementation handles passwords and forwards them to a Telegram chat. That is highly sensitive credential collection. Do not deploy it, connect it to a real login page, or use it with real accounts. This README is a security-review document, not an endorsement or deployment guide for credential harvesting.

## Visual demo

The animated illustration below is a decorative cyberpunk-themed GIF. It is not a recording of a working server and does not demonstrate real account collection.

<p align="center">
  <img src="assets/cyberpunk-demo.gif" alt="Animated red and black cyberpunk server illustration" width="100%" />
</p>

<details>
<summary>View the README visual reference</summary>

![Dark red and black cyberpunk README layout reference](assets/readme-theme-reference.png)

</details>

## Components visible in the supplied source

| Component | Purpose in the supplied code |
|---|---|
| Express | Creates the HTTP server and API routes |
| dotenv | Loads configuration from environment variables |
| body-parser | Parses JSON request bodies |
| cors | Enables cross-origin requests |
| fs | Writes and reads the local capture log |
| path | Resolves the public directory and page path |
| Telegram Bot API | Sends server-side notifications |

## Routes identified in the source

| Method | Route | Source behaviour |
|---|---|---|
| `POST` | `/api/capture` | Accepts email/password and optional selection fields; the source forwards and logs the submitted data |
| `POST` | `/api/google-capture` | Accepts an email and selection fields, then records a Google-login marker |
| `GET` | `/admin/captures` | Returns the local log as plain text |
| `GET` | `*` | Serves `public/index.html` as a fallback page |

These routes are documented for code review only. Do not send real credentials to them.

## Security review

The supplied code has critical issues that must be addressed before it can be considered safe:

- **Plaintext password handling:** submitted passwords are placed in a local log entry and included in a Telegram message.
- **Sensitive log exposure:** `/admin/captures` has no authentication and can expose the log to anyone who can reach the route.
- **No request authentication:** the capture routes do not verify that requests come from an authorized application.
- **Permissive CORS:** `cors()` is enabled without an origin allowlist.
- **Untrusted proxy header:** `x-forwarded-for` is used as an IP value without a trusted-proxy configuration.
- **No rate limiting:** the data-submission routes have no throttling or abuse controls.
- **Misleading success response:** the response message says an account was verified even though the server does not verify ownership of an account.

### Safe redesign checklist

1. Remove password collection and never transmit passwords to Telegram or write them to disk.
2. Replace real account fields with clearly labelled dummy test data.
3. Remove the public log-viewing route or protect administrative access with proper authentication and authorization.
4. Restrict CORS to explicitly trusted origins.
5. Add request validation, rate limiting, and audit logging that excludes secrets.
6. Use HTTPS in deployment and keep bot tokens in environment secrets.
7. Provide a clear notice and obtain consent before collecting any non-sensitive diagnostic data.

## Configuration note

The source references `BOT_TOKEN` and `CHAT_ID` through environment variables. Never commit these values, share screenshots containing them, or place them in frontend JavaScript. If a token has been exposed, revoke it through the bot provider and issue a replacement.

## Project layout

```text
project/
├── server.js
├── .env                 # local secrets; do not commit
├── package.json
├── public/
│   └── index.html
└── captures.log         # sensitive output in the supplied implementation
```

## Visual assets

- `assets/cyberpunk-demo.gif` — animated decorative illustration embedded above.
- `assets/readme-theme-reference.png` — visual layout reference.

GitHub renders the GIF inline in the README. To add a real walkthrough later, record a safe demo using dummy data only, remove all tokens and personal information, and upload the video to a trusted video host; replace this section with its public link.

## Disclaimer

This project should only be used for authorized security education and code review. Do not impersonate services, collect other people's credentials, or access accounts without permission. The repository as supplied is not safe for public deployment.

---

<div align="center">

**Built with Node.js + Express · Styled in red & black**

</div>
