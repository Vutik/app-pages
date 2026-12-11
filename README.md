# app-pages

Static support and privacy-policy pages for the iOS apps, published with GitHub Pages
(`https://vutik.github.io/app-pages/`). Account: personal `Vutik`, not the work one.

- `copymark/` — CopyMark: Document Watermark (`privacy.html`, `support.html`)
- `fitly/` — Fitly: Shrink Photo & PDF (`privacy.html`, `support.html`)

The URLs are set in App Store Connect (Privacy Policy, Support, Marketing). The policy text comes from `docs/privacy-policy.md`
of each app; keep them in sync. To push with the personal account while `gh` has the work one active, use the token of
`Vutik` explicitly (`gh auth token -u Vutik`) and an `http.extraheader`; the macOS keychain helper would pick the work account.
