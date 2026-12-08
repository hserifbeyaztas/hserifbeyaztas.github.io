# Golfora web site (GitHub Pages)

Source of the public user site repository `hserifbeyaztas/hserifbeyaztas.github.io`
(https://hserifbeyaztas.github.io). The app repository is private, so these files are copied
there; edit them here first.

- `.well-known/apple-app-site-association`: Universal Links for `/j/*` (store app and Golfora Dev).
  It must be at the root of the domain, which is why this is the user site, not a project page.
- `.nojekyll`: without it GitHub Pages drops the `.well-known` folder.
- `j/index.html`: flight invite page, `https://hserifbeyaztas.github.io/j/?c=<code>`. With the app
  installed iOS opens the app instead; without it this page shows TestFlight, then the Golfora
  invite. The code is only shown, never sent anywhere.

Plan: docs/shared-rounds.md (4b). When a domain is bought, these files move there and the app's
`associatedDomains` changes (new build).
