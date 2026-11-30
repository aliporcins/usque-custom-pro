# Fork notes (aliporcins)

Personal fork of KJGX66F/usque-custom-pro (v6.29), self-hosted WARP/MASQUE converter.

- Upstream: https://github.com/KJGX66F/usque-custom-pro
- Deploy: Cloudflare Pages project `warp-converter`, GitHub-connected, root dir `pages/`, production branch `main`.
- Live: https://warp-converter.pages.dev
- Syncing this fork from upstream auto-redeploys the converter (push to main -> Pages deploy).
- No keys or secrets are stored in this repo. Private keys are generated in the browser (WebCrypto) and never leave it.
