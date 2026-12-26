# Michael Olusegun Aderibigbe — Personal Website

This is a static website ready for GitHub Pages or Cloudflare Pages.

## Publish free with GitHub Pages

1. Sign in to GitHub or create an account: https://github.com/
2. Create a **public** repository named exactly `YOUR-GITHUB-USERNAME.github.io` (replace the placeholder with your GitHub username).
3. Upload the contents of this folder to the repository's root. Keep `index.html`, `.nojekyll`, and the `Michael_Olusegun_Aderibigbe_CV.pdf` file at the top level.
4. Open the repository's **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch `main` and folder `/(root)`, then save.
7. Wait for the deployment to complete. The site will be available at `https://YOUR-GITHUB-USERNAME.github.io/`.

GitHub's official guide: https://docs.github.com/en/pages/quickstart

## Alternative: Cloudflare Pages

1. Create a Cloudflare account: https://dash.cloudflare.com/sign-up
2. Create a GitHub repository and upload these files.
3. In Cloudflare, open **Workers & Pages → Create application → Pages → Connect to Git**.
4. Select the repository. For this plain HTML site, use no framework and set the output directory to `/` (or the repository root, as shown in the setup interface). No build command is required for a static HTML site.
5. Deploy. Cloudflare will provide a `*.pages.dev` address.

Cloudflare guide: https://developers.cloudflare.com/pages/get-started/git-integration/

## Before publishing

This repository and website are intended to be public. Review the CV and contact details before uploading. Do not add private documents, unpublished research data, passwords, or API keys.

## Updating the site

Edit `index.html` and replace the CV PDF when your CV changes. Commit/push the changes to the repository; the host will publish the updated files.
