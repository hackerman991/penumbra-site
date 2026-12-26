# penumbra-site

Download page and install guide for Penumbra, hosted on Vercel. It is plain HTML with no build step: `index.html` is the whole site.

## Release a new version

1. In this repository, open **Releases** > **Draft a new release** and attach the app's DMG, named exactly `Penumbra.dmg`. The Download button always serves that file from the newest release, so don't mark the release as a pre-release.
2. In `index.html`, update the version and size next to `prepend(`, then push to `main`.

The repository must stay public, or friends can't download from Releases.

## Before sending the link to anyone

- Download the DMG from the live page on a clean macOS account and follow the guide exactly.
- Check the tour steps and the saved data paths in the guide still match the app.

## Going public later

Remove the `X-Robots-Tag` header in `vercel.json` and the `robots` meta tag in `index.html`, so search engines can list the page.
