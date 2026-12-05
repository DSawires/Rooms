# Room explorer

Interactive 3D walkthroughs of room designs by Life Style Decoration. Each room is a folder of static files: open it in a browser, look around, walk, and tap doors and drawers to open them.

| Room | Folder |
|---|---|
| Lana's bedroom | `lana-bedroom/` |
| Dima's bedroom | `dima-bedroom/` |

## Hosting

Plain static files, no build step. Point any static host (GitHub Pages, Netlify, Vercel, Cloudflare Pages) at the repository root. The pages must be served over http(s); they do not load from `file://`.

Every page asks search engines not to index it (`robots` meta tag), because these are clients' rooms.

## Adding a room

Add a new folder next to `lana-bedroom/` with its own `index.html`, `room.json` and `lightmap.jpg`, then add a row to the table above and a link in the root `index.html`.
