# penumbra-site

Download page and install guide for Penumbra, hosted on Vercel. It is plain HTML with no build step: `index.html` is the whole site.

## Turn on the download

1. In this repository, open **Releases** > **Draft a new release** and attach the app's DMG, named `Penumbra.dmg`.
2. In `index.html`, find `DOWNLOAD_URL` near the bottom and set it to
   `https://github.com/hackerman991/penumbra-site/releases/latest/download/Penumbra.dmg`
3. Push. The button turns on by itself.

The repository must be public, or friends can't download from Releases. If a release is marked as a pre-release, `latest` skips it.

## Before sending the link to anyone

- Download the DMG from the live page on a clean macOS account and follow the guide exactly.
- Check the setup steps and the saved data folder's name against the real app.

## Going public later

Remove the `X-Robots-Tag` header in `vercel.json` and the `robots` meta tag in `index.html`, so search engines can list the page.
