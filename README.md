# Drive Dashboard

A single-page web app for managing several Google Drive accounts in one place. It runs entirely in the browser, with no server and no build step.

## Put it on GitHub Pages

1. Create a new **public** repository on GitHub, for example `drive-dashboard`.
2. Upload `index.html`, `README.md` and `.nojekyll` to it, using **Add file → Upload files**.
3. Go to **Settings → Pages**, set the source to **Deploy from a branch**, choose `main` and `/ (root)`, then click **Save**.
4. After about a minute the site is live at `https://<your-username>.github.io/drive-dashboard/`.

## Connect Google (one time)

1. In [Google Cloud Console](https://console.cloud.google.com/), create a project and enable the **Google Drive API**.
2. Set up the **OAuth consent screen** as External and add each Google account you'll use as a **test user**.
3. Under **Credentials**, create an **OAuth client ID** of type **Web application**.
4. Under **Authorized JavaScript origins**, add `https://<your-username>.github.io`. Use the origin only, without the `/drive-dashboard` path. Also add `http://localhost:8000` if you want to test locally.
5. Open the site, click **setup**, and paste in the client ID.

## Notes

- Your client ID is stored in your browser. Access tokens are kept only for the current tab, and each one lasts about an hour. When a token expires, click **reconnect**.
- **Remove** only disconnects an account from the dashboard. Nothing in its Drive is deleted.
- To test locally, run `python -m http.server 8000` in this folder and open `http://localhost:8000`.
