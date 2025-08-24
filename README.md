# Netlify CMS + Eleventy Blog

Ready-to-deploy static blog with:
- Netlify CMS admin (`/admin`)
- Eleventy (11ty) build
- Markdown posts
- About page + site settings

## Local Development
```bash
npm install
npm run dev
# open http://localhost:8080
```

## Deploy to Netlify
1. Create a new GitHub repo and push this project.
2. On Netlify, **New site from Git** → choose your repo.
3. Build command: `npm run build`  
   Publish directory: `_site`
4. Deploy!

### Enable CMS Login (Git Gateway)
1. On your Netlify site: **Identity** → Enable Identity.
2. Settings → **Registration**: set to "Invite only".
3. **Enable Git Gateway** (in Identity settings).
4. Under Identity → **Invite user**, send invite to your email. Accept via email.
5. Open `/admin` on your site → login → start creating posts.

### Collections
- **Posts**: in `src/posts` as Markdown.
- **Pages**: `about.md`.
- **Settings**: `src/_data/site.json` (editable via CMS).

Happy blogging!
