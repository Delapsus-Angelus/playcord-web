# playcord-web

The public pages behind PlayCord's gift list links. They hold no code from the app and no secrets: each page reads
from PlayCord's server by the secret after the `#` in its link, which never reaches this host.

- `wishlist.html`: a member's gift list, for Christmas or any occasion. Its preview card for Messages and the like is
  `card-gift-list.png`.
- `stop.html`: the stop link in PlayCord's emails to people getting a record from a gift list (`?what=news` for its
  news). Nothing happens until its button is pressed.
- `news.html`: "Yes, send me them" from the last of those emails. Nothing happens until its button is pressed.
- `playcord-logo.png`, `apple-touch-icon.png`, `favicon.svg`, `favicon-32.png`, `favicon.ico`: PlayCord's logo, for emails,
  home screens and browser tabs. The pages ask for the icons with `?2` on the end: raise it when an icon changes, or a
  phone keeps showing the old one.
- `playcord-bonum.woff2`: the headings' typeface (its licence is named in each page's styles).
- `index.html`: PlayCord's home page at playcord.app (preview card `card-home.png`; its picture of the app is `home-plan.webp`). `invite.html`: the page a friend
  invite opens (preview card `card-invite.png`). The older `og-` names hold the same pictures, for links already shared.
- `about.html`, `terms.html`, `privacy.html`, `support.html`, `complaints.html`: the legal and help pages. These are
  written by the PlayCord repository's `scripts/web-pages.ts` (`npx tsx scripts/web-pages.ts ../playcord-web`), so
  change them there, not here.
- `.well-known/apple-app-site-association`: which links open PlayCord where it's installed: `/app`, and `/admin` with its
  parts (staff only, PlayCord 1.0.4). `admin/`: what those `/admin` links show where PlayCord isn't installed.
- `csp.py`: adds each page's Content-Security-Policy. Run `python3 csp.py .` after changing any page's script.
- `CNAME` (the playcord.app domain) and `robots.txt` (link-preview bots may read the pages; search engines the home page alone).
