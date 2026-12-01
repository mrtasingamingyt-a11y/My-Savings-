# My Savings PWA

## Publish free with GitHub Pages
1. Sign in at https://github.com/ and create a **public** repository named `my-savings`.
2. Upload all files and folders from this package (upload `index.html`, `manifest.webmanifest`, `service-worker.js`, and the `icons` folder; do not upload the ZIP itself).
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then click **Save**.
6. Wait for GitHub Pages to finish publishing. Your site URL will look like:
   `https://YOUR-USERNAME.github.io/my-savings/`
7. Open the URL on your Android phone in Chrome. Use the **Install app** button if shown, or Chrome menu **⋮ → Install app / Add to Home screen**.

## Notes
- This app stores entries in this browser/device using localStorage. It does not sync between phone and computer.
- Export a JSON backup regularly using the Backup JSON button.
- HTTPS is required for PWA installation and service workers. GitHub Pages provides HTTPS for github.io sites.
