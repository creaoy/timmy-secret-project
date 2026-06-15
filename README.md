# Timmy Secret Project

Minimal Hugo starter for:

- a landing page
- an articles section
- static deployment to Cloudflare Pages
- optional web editing with Decap CMS

## Structure

- `hugo.toml` - site config
- `content/_index.md` - landing page content
- `content/articles/` - article entries
- `layouts/` - base templates
- `static/admin/` - Decap CMS bootstrap

## Local run

1. Install Hugo extended
2. Run `hugo server`

## Deploy

- Build command: `hugo --minify`
- Output directory: `public`

## Next steps

1. Connect repo to Cloudflare Pages
2. Replace placeholder copy and branding
3. Add a real theme or expand current layouts
4. Wire Decap CMS GitHub auth if browser editing is needed
