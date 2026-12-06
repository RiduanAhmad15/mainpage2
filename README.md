# ListedIn Fam — The Family Feast (v0.3 · Winter Table)

Family-only home page for **fam.listedin.org**: a halal dinner table where every dish opens one of our family apps.

| Dish | App | Link |
|---|---|---|
| Nasi Briyani | Travel2026 | https://reisjewinter2026.listedin.org |
| Teh Tarik | TravelSync | https://dectravel26-guide.listedin.org |
| Beef Rendang | Invest | https://growing.listedin.org |
| Kek Lapis | FamilyRec | https://ftm-rec.ridbuildvalue.workers.dev |
| Nasi Ambeng Dulang | De Fatimas | https://fatima-abdullah-family-threads.lovable.app/ |
| Ulam & Fruit Platter | CholesterolApp | https://cholesapp.ridbuildvalue.workers.dev/ |
| Murtabak | Law Related | https://lightweight-briefcases.listedin.org/ |
| Bubur Lambuk | Doa | https://nurdua.listedin.org |
| Satay | TravelCheckEachOther | https://travelapp2026dec.ridbuildvalue.workers.dev/ |

Version 0.3 · Winter Table · done by MohdRiduan

v0.3 adds Law Related, Doa and TravelCheckEachOther, a winter-white table, snow on the table edge and gentle snowfall.

## Deploy

The Cloudflare Worker **mainpage2** is connected to this repo (Workers Builds): every push to `main` deploys to `fam.listedin.org`.
Manual deploy: `npx wrangler deploy`.

The page has `noindex` so search engines skip it. It is not password-protected — add Cloudflare Access on `fam.listedin.org` if it should be family-only.

## Add a dish

Copy one `<a class="dish">` block in `public/index.html`, change the link, name, dish and text, then push.
