# PCFixia Website Kit — publish with GitHub Pages (free)

This folder contains a simple PCFixia product page, privacy policy and support page. It is a static site: no database, cookies, analytics script or website form is included.

## Contact details

The privacy and support pages use the public PCFixia contact address `anonymous18244false@gmail.com`. Before publishing, confirm that this mailbox is active, monitored, and that you control it.

Review the privacy policy against the exact app build you submit. If PCFixia adds telemetry, cloud AI, accounts, crash uploads or other data-sharing features, update the policy before release. This template is not legal advice.

## Publish free with GitHub Pages

GitHub Pages is available on GitHub Free for public repositories. The published website is public, so upload only these website files—never passwords, signing keys, model files, private source, customer reports or other secrets.

1. Sign in at https://github.com/ (create an account if needed).
2. Choose **New repository**.
3. Name it `pcfixia-website`.
4. Set visibility to **Public** and create it.
5. In the new repository, choose **Add file → Upload files**.
6. Upload `index.html`, `privacy.html`, `support.html`, `styles.css` and this README (you can omit the README from the site if preferred). Keep them in the repository root, not inside an extra folder.
7. Commit the files to the `main` branch.
8. Open **Settings → Pages**.
9. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
10. Set **Branch** to `main` and folder to `/(root)`, then save.
11. Wait for the Pages deployment to finish. Use **Visit site** to open it.

For a GitHub account named `YOUR-USERNAME`, the URLs will normally be:

- Main website: `https://YOUR-USERNAME.github.io/pcfixia-website/`
- Privacy policy: `https://YOUR-USERNAME.github.io/pcfixia-website/privacy.html`
- Support: `https://YOUR-USERNAME.github.io/pcfixia-website/support.html`

Replace `YOUR-USERNAME` with the exact GitHub username. Do not enter these example URLs into Partner Center until the site is live and you have opened each URL in a private/incognito browser window to confirm it loads without signing in.

## Partner Center fields

- **Privacy policy URL:** use the live `.../privacy.html` URL. This is required because the app submission says Yes to the personal-information question.
- **Website:** optional. Use the live home page `.../pcfixia-website/` if you want a product website.
- **Support contact info:** for a Windows app this is generally optional but recommended. Use the live support page `.../support.html` or a monitored support email. Do not leave a fake placeholder.

## Hosting notes

GitHub Pages is a public static website host. GitHub may process visitor IP addresses and web request/security logs under its own privacy statement. That website-hosting activity is separate from PCFixia's local desktop app behavior. See https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site and https://docs.github.com/en/site-policy/privacy-policies/github-privacy-statement.


## Download section maintenance

The homepage includes a Downloads section with inactive status labels for Windows and Linux. These are informational placeholders, not download links.

- When the Microsoft Store listing is public and its product URL is confirmed, replace the Windows placeholder in `index.html` with a normal link to that exact Store listing.
- Keep Linux marked as coming soon until Linux builds have been produced, installed and tested. Then replace the Linux placeholder with links to the actual published release assets and add installation instructions. Do not link to guessed filenames or unpublished packages.
- If Linux packages are hosted on GitHub Releases, link directly to the corresponding release or verified assets.
