# Pale Signal Studio: homepage and privacy policy

These two pages are needed for the Branding step of the Google OAuth consent screen, before the app can be published to Production.

## 1. Fill in your contact email

The public contact email (manh199672@gmail.com) is already filled in `index.html` and `privacy.html`.

## 2. Put the pages on GitHub Pages

1. On github.com, create a **public** repository named `pale-signal`.
2. Upload `index.html` and `privacy.html` to it, using **Add file → Upload files**.
3. Go to **Settings → Pages**. Set the source to **Deploy from a branch**, branch `main`, folder `/ (root)`, then save.
4. After about a minute, the pages are live at:
   - `https://<your-github-username>.github.io/pale-signal/`
   - `https://<your-github-username>.github.io/pale-signal/privacy.html`

## 3. Fill in Google Cloud → OAuth consent screen → Branding

| Field | Value |
|---|---|
| App name | Pale Signal Studio |
| User support email | your email |
| App logo | leave empty, because uploading a logo makes Google require verification |
| Application home page | `https://<your-github-username>.github.io/pale-signal/` |
| Privacy policy link | `https://<your-github-username>.github.io/pale-signal/privacy.html` |
| Terms of service | leave empty |
| Authorized domains | `<your-github-username>.github.io` |
| Developer contact | your email |

## 4. Publish and reconnect

1. In **Audience**, click **Publish app**. Google may mark the app "Needs verification". It still works for your own account.
2. Run `npm run walkthrough` in `youtube-automation-agent`, choose step 4, then **Reconnect**.
3. On the "Google hasn't verified this app" screen, click **Advanced**, then **Go to Pale Signal Studio (unsafe)**.

The new sign-in token no longer expires after 7 days.
