# brexiters.com

Everything in `site/` is the website. Push to `main` and it's live about a minute later.

## Changing it

Edit or add files in `site/` (on github.com is fine, just hit the pencil) and commit to `main`. Give it a minute, reload. Done.

<https://brexiters.com/.deploy> shows what's live, and if a push didn't go out, why.

## The rules

- Static files only: HTML, CSS, JS, images. Nothing runs on the server, so no PHP, no Node, no build step. Using a site generator? Commit its output into `site/`.
- `site/index.html` is the home page, `site/about/index.html` is `/about/`. Add a `site/404.html` and it gets used.
- Keep it under 100 MB. Anything bigger is refused and the last version stays up.
- Only `main` goes live. Symlinks are ignored.
- Keep the repo public. My server reads it without logging in.
- Cloudflare caches CSS, JS and images for a few minutes. Purge the cache if you're impatient.

## One-time Cloudflare setup

The site runs on my server and reaches your Cloudflare account through a tunnel you own.

1. DNS → Records: delete the A and AAAA records for `brexiters.com` and `www`. They're leftovers from the move and they're what's causing the Error 1000.
2. Networking → Tunnels → Create a tunnel. Call it `brexiters`, pick Docker, and send me the long token after `--token` in the command it shows. Privately.
3. In the tunnel's Routes tab, add two Published application routes, both with Service URL `http://site:8080`: one for `brexiters.com`, one for `www`.

That's it. The tunnel can only reach your site on my box, so leave the Service URL alone. If something's off and `/.deploy` doesn't explain it, email me.
