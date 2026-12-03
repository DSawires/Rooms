Lana's Bedroom 3D Walkthrough - static site

Upload this whole folder to your web host, keeping the file names and the vendor/ folder as they are.
The page is then at  https://<your-domain>/lana-bedroom/

Files
  index.html                  the viewer
  room.json                   the 3D model (about 4.5 MB)
  lightmap.jpg                the baked lighting, oak by day (about 2.6 MB)
  lightmap_<wood>-<light>.jpg the other looks' lighting, fetched only when chosen in Options (about 2.5-2.9 MB each)
  oak*.jpg, walnut*.jpg       the two veneers, from photos of the client's samples
  spots.json, pano/*.jpg      the 360-degree photo spots: where each was taken, and the photos (4096 x 2048, about
                              0.6-0.9 MB each, fetched only when one is opened)
  vendor/three/               three.js 0.160.0 (MIT licence), served from your own domain

Options and links
  The Options button switches wood (oak, walnut), wardrobe doors (glass, wood), lacquer (ivory, white, sage) and light
  (day, evening). The address always holds the current choice, so a link opens straight into it, e.g.
  /lana-bedroom/?wood=walnut&doors=wood&lacquer=sage&light=night

Notes
  - It must be served over http(s). Opening index.html straight from a disk (file://) will not load the model.
  - The page asks search engines not to index it (robots noindex). Remove that line in index.html if you want it listed.
  - Turn on gzip or brotli for .json and .js on the host if it is not on already.
  - Fonts load from Google Fonts; everything else is on your domain.

Photo spots
  In the default look (oak, glass doors, ivory, day) rings marked 360 appear on the floor in Walk mode. Tapping one walks
  there and fades into a fully ray-traced 360-degree photo taken from that point; drag to look round, "Back to the room"
  to return. The photos show the default look only, so the rings are hidden in any other.
