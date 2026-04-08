# Hosting these pages for Meta (Facebook Developer)

These files are **public legal / policy pages only**. They are not the mobile app.

After you push the `docs/` folder to `main`, enable GitHub Pages:

1. Repo **Settings** → **Pages**
2. **Build and deployment** → **Source**: Deploy from a branch
3. **Branch**: `main`, folder **`/docs`**, Save

Your URLs will be:

| Use in Meta Developer | URL |
|------------------------|-----|
| **Privacy policy URL** | `https://sdraugel.github.io/zuckoff/privacy.html` |
| **User data deletion** (instructions URL) | `https://sdraugel.github.io/zuckoff/deletion.html` |

Index / overview: `https://sdraugel.github.io/zuckoff/`

Wait a minute or two after the first deploy, then open each link in an **incognito** window to confirm they load over **HTTPS**.

The empty `.nojekyll` file tells GitHub Pages not to run Jekyll on these static HTML files.
