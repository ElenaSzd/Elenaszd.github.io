# Alena Suzko website

One-page profile site: `index.html` (English and Russian, switch in the top right). Open `index.html` in a browser to preview.

## Before you publish

1. **LinkedIn:** in `index.html`, search for `linkedin.com/` and replace it with your LinkedIn profile link.
2. **Photo:** already added (`photo.jpg`). To change it, replace that file with another portrait of the same name.
3. **Companies:** check the company names in the Experience section (search for `Some of the 6+ companies I've worked with`).

## Publish with GitHub Pages (free)

1. On github.com, click **New repository**. Name it exactly `<your-username>.github.io` (for example `alenasuzko.github.io`), set it to **Public**, click **Create repository**.
2. Click **uploading an existing file**, drag in `index.html` and `photo.jpg`, then click **Commit changes**.
3. Go to **Settings → Pages**. Under "Build and deployment", set Source to **Deploy from a branch**, Branch **main**, folder **/ (root)**, click **Save**.
4. After a minute or two your site is live at `https://<your-username>.github.io`.

To update the site later, upload the new `index.html` to the same repository; it republishes on its own.

With Claude Code instead: open this folder in VS Code and ask Claude Code: "Create a public GitHub repo named <your-username>.github.io, push this folder to it, and turn on GitHub Pages from the main branch."

## Add your own domain later

1. Buy the domain (for example at Porkbun or Cloudflare).
2. In the repository: **Settings → Pages → Custom domain**, type your domain, click **Save**.
3. At your registrar, add the DNS records GitHub shows in its guide "Managing a custom domain for your GitHub Pages site" (4 A records for the bare domain, and a CNAME record for `www` pointing to `<your-username>.github.io`).
4. Back in **Settings → Pages**, tick **Enforce HTTPS** once it becomes available (can take up to an hour).

## Alternative: Netlify

Go to app.netlify.com/drop, sign up, and drag this whole folder onto the page. You get a link like `random-name.netlify.app`; rename it under **Site configuration → Change site name**. Custom domains are added under **Domain management**.
