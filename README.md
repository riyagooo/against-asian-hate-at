# Stand Against Asian Hate – Solidarity Vigil in Vienna

Event page for the solidarity vigil on Saturday 12 December 2026, 14:00–17:00,
Neuer Markt, 1010 Wien. Served as a static site on Cloudflare Workers.

## Files

- `public/index.html` – the whole page. Images and fonts are embedded, so there are no other assets.
- `wrangler.jsonc` – tells Cloudflare to publish the `public` folder as the Worker named `asian`.

## Deploying

Connect this repository to the Worker once, in the Cloudflare dashboard:
Workers & Pages → `asian` → Settings → Builds → Connect.
Keep the default deploy command, `npx wrangler deploy`.

After that, every commit to the main branch publishes the site.

The `name` in `wrangler.jsonc` must match the Worker's name in the dashboard.
If the Worker is renamed, change it here too.

## Editing

Change the text in `public/index.html` and commit. The Signal group link,
the map link and the calendar entry are all in that file.
