# Jaji public portfolio release

Office-hours draft · 26 November 2026

## Goal

Publish Jaji as a public portfolio project at [myraculous/jaji](https://github.com/myraculous/jaji). A reviewer should be able to open the demo from the README, choose a location, browse listings, and try the simulated seller contact flow. Jaji is a training prototype inspired by Jiji. Its listings, sellers, and contact numbers are sample data.

## Release approach

- **Source with local demo.** Publish the static app and a README with local launch instructions. This preserves the existing folder layout and needs no deployment setup. Reviewers download or clone the files to try the app.
- **Source with hosted demo.** Publish the same app and link to a GitHub Pages deployment. This is the selected portfolio approach. Preserve the relative paths between `jaji-app/index.html` and `jaji-app/img/`. Use a simple static deployment with no application build step. Verify the deployed URL before placing it in the README.

## Handoff

1. Confirm access to `myraculous/jaji` and inspect its default branch and history before integrating the local files. This workspace has no Git history, and the remote could not be verified from this session.
2. Write a reviewer-facing README with the demo link, local launch instructions, the project's training context, and the sample-data disclosure. Keep the raw lab worksheets local by default. The observation log has unfinished entries and references screenshots absent from the workspace. Summarize the relevant research and acceptance criteria in the README.
3. Review the exact files intended for publication, including the sample data, generated images, and any contributor credits. Leave license selection open until the rights holders decide.
4. Run the browser acceptance checks below before publishing. Deploy the static site and repeat the checks on the published URL, including a direct listing link and its images.

## Acceptance checks

- The homepage shows at least eight listings when a state or region is selected, and all results match that selection.
- Both safety guides open from the homepage and each presents three to five steps.
- The homepage, filters, guides, and listing details work at a 360 px viewport.
- The public demo loads its images, and the seller contact action clearly indicates that it is simulated.
- The public README links to the verified demo and lets a reviewer launch the project locally.

## First reviewer test

Once the demo is deployed, give one reviewer the repository link. Ask them to find a listing in their chosen state and reach the simulated contact action using only what they see on GitHub and in the demo.
