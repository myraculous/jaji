# Jaji marketplace

Jaji is a static local-classifieds prototype for a training project. Browse sample listings by state or city, check the pickup details, and try simulated seller contact. Listings, sellers, pickup details, and generated product photos are demo content.

## Run locally

Open [`jaji-app/index.html`](jaji-app/index.html) in a browser. Keep the `img` folder next to it. To run with an HTTP origin for clipboard testing, start `python -m http.server 8000` from the repository root and open [the local demo](http://localhost:8000/jaji-app/).

## GitHub Pages

The manual **Deploy Jaji to GitHub Pages** workflow publishes `jaji-app/` as-is. Set the repository’s Pages source to **GitHub Actions**, then run the workflow on `main`. The workflow publishes only the app and images. Use the URL from the deployment job to verify the homepage and a direct listing link before adding it here. [GitHub Pages workflow documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)

## Observe first-visit activation

Give 10 first-time buyers the same shopping task in fresh browser sessions. Avoid naming the contact button or coaching participants. In a private tally, record anonymous participant ID, ad opened, pickup explanation observed, simulated **Call seller** selected, and the last completed step. Count each participant once. Activation passes at five or more unprompted simulated calls. Record ad opens and pickup explanations separately. If a pickup explanation was not observed, mark it unobserved.
