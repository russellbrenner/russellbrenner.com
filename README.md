# russellbrenner.com

A one-page placeholder: name, LinkedIn and GitHub.

The previous Astro site is archived in this repository:

- `archive/site-2026-11-30`: full source as it stood on 30 November 2026.
- `archive/deployed-2026-04-10`: the commit last deployed to russellbrenner.com, on 10 April 2026.

## Deploy

The site is a Cloudflare Pages direct upload (project `russellbrenner-com`), not a git-connected build. Deploy the `public/` directory:

```bash
export CLOUDFLARE_API_TOKEN="$(vault kv get -field=pages-api secret/api/cloudflare)"
export CLOUDFLARE_ACCOUNT_ID="$(vault kv get -field=account_id secret/api/cloudflare)"
npx wrangler pages deploy public --project-name russellbrenner-com --branch main
```

Earlier deployments remain in the Pages project and can be rolled back from the Cloudflare dashboard.
