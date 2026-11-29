# Website for Haloop (GitHub Pages)

These files become your free developer website, needed for the Play Store listing (privacy
policy URL, developer website) and for AdMob's `app-ads.txt`.

## Before uploading, fill in the TODOs
1. `privacy.html` and `index.html`: replace `support@example.com` with your public support email,
   and set the effective date in `privacy.html`.
2. `app-ads.txt`: replace the `google.com, pub-0000…` line with the exact line AdMob gives you
   (AdMob → Apps → View all apps → **app-ads.txt** tab). Delete the `#` comment lines if you like.
3. Copy `../store/icon-512.png` into this folder (the page shows it).

## Publish (one time, about 10 minutes)
1. Sign in to <https://github.com> (create a free account if needed).
2. Click **New repository**. Name it exactly `<your-username>.github.io` (all lowercase), set it to
   **Public**, and create it.
3. Click **Add file → Upload files**, drag in `index.html`, `privacy.html`, `app-ads.txt` and
   `icon-512.png`, then **Commit changes**.
4. Go to the repository's **Settings → Pages**. Under "Build and deployment", choose **Deploy from
   a branch**, branch **main**, folder **/ (root)**, then **Save**.
5. After a minute or two, check that these open:
   - `https://<your-username>.github.io/`
   - `https://<your-username>.github.io/privacy.html`
   - `https://<your-username>.github.io/app-ads.txt`
6. Use `https://<your-username>.github.io/privacy.html` as the **privacy policy URL** (Play Console
   and AdMob consent messages), and `https://<your-username>.github.io` as the **website** on
   the Play Store listing, so AdMob can find `app-ads.txt`.
