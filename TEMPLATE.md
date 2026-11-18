# Dental clinic website template

The complete site (Next.js static export, English and Arabic, four 3D sequences, WhatsApp booking) is kept at
tag `dental-template-v1` and branch `dental-template`. `main` currently deploys only the offline page in `holding/`.

## Start a site for a new dentist

1. `git checkout -b <clinic-name> dental-template-v1` (or copy the folder and start a new repository).
2. Replace the content, no code changes needed:
   - `content/settings.json`: clinic name, phones, address, hours, coordinates, map link, social links.
   - `content/i18n/en.json` and `content/i18n/ar.json`: every heading, button and paragraph, including the WhatsApp message template.
   - `content/services.json`, `pricing.json`, `faqs.json`, `concerns.json`: treatments, prices, questions.
   - `content/cases.json` plus photographs in `public/placeholders/` (1400 x 1050, before and after per case).
   - `content/reviews.json`, `awards.json`, `videos.json`, `team.json`.
   - `public/brand/` (portrait, clinic photos, logo), `public/favicon.svg`, `public/og-en.png`, `public/og-ar.png`.
3. Search the code for the old identity and replace it: `grep -rn "Hoshy\|الحوشى\|201028294777\|drahmedelhoshy" --include=*.ts --include=*.tsx --include=*.json .`
   The WhatsApp number is in `lib/lead.ts`, the site URL default in `lib/routes.ts`, the Worker name in `wrangler.jsonc`.
4. `npm install`, `npm run build`, preview with `npx serve out`.
5. The 3D models are generic teeth and need no change. Rebuild them only if wanted: see `blender/` and README.
6. Deploy: new GitHub repository, Cloudflare Workers project, build `npm run build`, deploy `npx wrangler deploy`.
   `wrangler.jsonc` must point `assets.directory` at `./out` (the template tag already does).

## Bring this clinic's site back online

In `wrangler.jsonc` on `main`, set `assets.directory` back to `./out` and `not_found_handling` to `404-page`, commit and push.
README "Decisions" explains every non-obvious choice. `PLACEHOLDERS.md` lists the provisional values used for the pitch.
