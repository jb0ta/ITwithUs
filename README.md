# ITwithUs

Source for https://itwithus.com: a static site, no build step.

- `index.html`: the whole page (inline CSS and JS).
- `images/banner.png`: hero background.

Deploys: Cloudflare (connected to this repo). Merging into `main` publishes; every PR gets a preview URL.
robots.txt is managed by Cloudflare at the zone level, not in this repo.
