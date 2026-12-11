# Geometry Engine website

Static English-language website ready for GitHub Pages. No build step required.

## Publish for free
1. Create a public GitHub repository, e.g. `geometry-engine-site`.
2. Upload `index.html`, `style.css`, `.nojekyll`, and `README.md` to its root.
3. Go to **Settings > Pages > Build and deployment** and choose **Deploy from a branch**.
4. Select `main` and `/ (root)`, then **Save**.
5. GitHub will show the public site address in Settings > Pages after deployment.

## Publish an installer
1. Create a separate public repository for application releases, or use this repository.
2. In the repository choose **Releases > Draft a new release**.
3. Create a version tag, attach your signed Windows installer, and publish release notes.
4. Update `index.html`: replace the disabled download button with an anchor linking to the **actual** published release asset, and replace the version and status text. Commit to republish the site.
5. Confirm the URL, downloaded file, checksum, and version before announcing availability.

Never place private credentials, signing keys, or unreleased proprietary code in the public website repository.
