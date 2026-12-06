# VESPER GAMERZZ — Website + Private Admin CMS

This is a starter project for a black-and-gold gaming portfolio with a Decap CMS editor at `/admin/`.

## What works in this package
- Responsive public portfolio.
- Content is read from `content/site.json`.
- Admin CMS fields for social links, games, video links, and homepage text.
- Uploaded thumbnails are stored in `images/uploads/`.
- Decap CMS uses the GitHub backend. The GitHub repo owner/name and Netlify URL must be filled in before deploying.

## Important security notes
- Do NOT put passwords, GitHub tokens, or OAuth client secrets in these files.
- Keep the GitHub repository private if you prefer; Netlify must be granted access to it.
- Only give repository write access to people you trust. Decap's GitHub backend requires write access for CMS editors.
- Do not use Netlify Git Gateway for a new setup; Netlify currently marks it deprecated.

## Setup (best done on a computer)
1. Extract this ZIP.
2. Create a GitHub repository named `vesper-gamerzz`.
3. Upload the contents of this folder to the repository root (not the outer folder).
4. Edit `admin/config.yml`:
   - Replace `YOUR_GITHUB_USERNAME/vesper-gamerzz` with your actual GitHub username and repo name.
   - Replace both `YOUR-NETLIFY-SITE` placeholders after Netlify creates your site.
5. In Netlify, choose **Add new project → Import an existing project**, connect GitHub, choose `vesper-gamerzz`, and deploy. This gives you a `*.netlify.app` address.
6. Create a GitHub OAuth App:
   - GitHub → Settings → Developer settings → OAuth Apps → New OAuth App.
   - Homepage URL: your Netlify site URL.
   - Authorization callback URL: `https://api.netlify.com/auth/done`.
   - Copy the Client ID and generate a Client Secret.
7. In Netlify: Project configuration → Security → OAuth → Authentication Providers → Install Provider → GitHub. Enter the Client ID and Client Secret. Keep the secret inside Netlify only; never paste it into the website files or chat.
8. Update `site_url` and `display_url` in `admin/config.yml` to your Netlify URL, then commit the change to GitHub.
9. Open `https://YOUR-NETLIFY-SITE.netlify.app/admin/`, sign in with the GitHub account that has write access to the repository, and edit/publish content.

## Updating the site
Open `/admin/`, edit **VesPer Website**, then click Save/Publish. Decap writes the changed JSON to GitHub; Netlify automatically deploys the new version.

## Mobile note
The admin dashboard is mobile-friendly, but the first-time GitHub/Netlify/OAuth setup is much easier on a computer. Do not share your passwords, OAuth secret, or recovery codes with anyone.
