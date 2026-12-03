Lana's Bedroom 3D Walkthrough - static site

Upload this whole folder to your web host, keeping the file names and the vendor/ folder as they are.
The page is then at  https://<your-domain>/lana-bedroom/

Files
  index.html      the viewer
  room.json       the 3D model (about 3.5 MB)
  lightmap.jpg    the baked lighting (about 1.2 MB)
  vendor/three/   three.js 0.160.0 (MIT licence), served from your own domain

Notes
  - It must be served over http(s). Opening index.html straight from a disk (file://) will not load the model.
  - The page asks search engines not to index it (robots noindex). Remove that line in index.html if you want it listed.
  - Turn on gzip or brotli for .json and .js on the host if it is not on already.
  - Fonts load from Google Fonts; everything else is on your domain.
