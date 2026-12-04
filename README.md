# TrueTag website

Landing page, privacy policy and terms for the TrueTag app. Plain HTML and CSS: no build step, light and dark mode, works on phones.

| File | Page |
|---|---|
| `index.html` | Home / landing page |
| `privacy.html` | Privacy policy (use this URL in Google Play Console) |
| `terms.html` | Terms of use |
| `404.html` | "Page not found" |

## Before you publish: replace your email

Search all files for `rakesh290491@gmail.com` and put your support email in its place (it appears in index, privacy and terms). A free Gmail like `truetag.app@gmail.com` is fine to start.

When the app is live on Google Play, change the "Coming soon on Google Play" button in `index.html` to link to:
`https://play.google.com/store/apps/details?id=YOUR.PACKAGE.NAME`

---

## Option A: GitHub Pages (free, simplest)

1. Create a GitHub account if you don't have one.
2. Create a new **public** repository named `truetag`.
3. Click **Add file → Upload files**, drag in all the files from this folder, then **Commit changes**.
4. Go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
5. After a minute your site is live at `https://YOUR-USERNAME.github.io/truetag/`
   - Privacy policy: `https://YOUR-USERNAME.github.io/truetag/privacy.html`

## Option B: Firebase Hosting (free, fits your Firebase server later)

1. Install Node.js, then run: `npm install -g firebase-tools`
2. `firebase login`
3. In the Firebase console, create a project (for example `truetag-app`).
4. In this folder run: `firebase use --add` and pick that project.
5. `firebase deploy --only hosting`
6. Live at `https://truetag-app.web.app/`
   - Privacy policy: `https://truetag-app.web.app/privacy` (clean URLs are switched on)

## Custom domain (optional, later)

Buy a domain such as `truetag.in`, then:
- GitHub Pages: Settings → Pages → Custom domain
- Firebase: Hosting → Add custom domain

Both give free HTTPS.

## Use these URLs for

- Amazon Associates, Flipkart Affiliate and Admitad: the home page URL
- Google Play Console → App content → Privacy policy: the privacy page URL
