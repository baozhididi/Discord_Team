# Discord Team

Terms of Service and Privacy Policy pages for our Discord apps, hosted with GitHub Pages.

This repository is the shared home for the legal pages of all of our Discord applications — not just one app. Each app gets its own Terms of Service and Privacy Policy pages here, and the links are used in the Discord Developer Portal.

🌐 Website: https://baozhididi.github.io/Discord_Team/

## Apps

### DeepSeek Harness

A Discord integration for interacting with a DeepSeek Harness instance.

- 📜 [Terms of Service](https://baozhididi.github.io/Discord_Team/deepseek-harness/terms.html)
- 🔒 [Privacy Policy](https://baozhididi.github.io/Discord_Team/deepseek-harness/privacy.html)

### 熊伟

A Discord integration for interacting with an AI agent running on OpenClaw.

- 📜 [Terms of Service](https://baozhididi.github.io/Discord_Team/xiongwei/terms.html)
- 🔒 [Privacy Policy](https://baozhididi.github.io/Discord_Team/xiongwei/privacy.html)

### 熊伟 (Ops)

A Discord integration for interacting with an operations AI agent running on an OpenClaw gateway.

- 📜 [Terms of Service](https://baozhididi.github.io/Discord_Team/xiongwei-ops/terms.html)
- 🔒 [Privacy Policy](https://baozhididi.github.io/Discord_Team/xiongwei-ops/privacy.html)

## Adding a new app

New apps go in their own folder, so every app's pages stay separate and links never clash:

```text
<app-name>/
  index.html      app landing page linking to its legal pages
  terms.html      Terms of Service
  privacy.html    Privacy Policy
```

That gives each app stable links like:

```text
https://baozhididi.github.io/Discord_Team/<app-name>/terms.html
https://baozhididi.github.io/Discord_Team/<app-name>/privacy.html
```

Then add the app to the list above and to the site homepage (`index.html`).


## Contact

Questions about any of these pages: https://github.com/baozhididi
