# ListedIn Fam — The Family Feast (v0.2)

Family-only home page for **fam.listedin.org**: a halal dinner table where every dish opens one of our family apps.

| Dish | App | Link |
|---|---|---|
| Nasi Briyani | Travel2026 | https://reisjewinter2026.listedin.org |
| Teh Tarik | TravelSync | https://dectravel26-guide.listedin.org |
| Beef Rendang | Invest | https://growing.listedin.org |
| Kek Lapis | FamilyRec | https://ftm-rec.ridbuildvalue.workers.dev |
| Nasi Ambeng Dulang | De Fatimas | https://fatima-abdullah-family-threads.lovable.app/ |
| Ulam & Fruit Platter | CholesterolApp | https://cholesapp.ridbuildvalue.workers.dev/ |

Version 0.2 · done by MohdRiduan

## Deploy

The Cloudflare Worker **mainpage2** is connected to this repo (Workers Builds): every push to `main` deploys to `fam.listedin.org`.
Manual deploy: `npx wrangler deploy`.

The page has `noindex` so search engines skip it. It is not password-protected — add Cloudflare Access on `fam.listedin.org` if it should be family-only.

## Add a dish

Copy one `<a class="dish">` block in `public/index.html`, change the link, name, dish and text, then push.
