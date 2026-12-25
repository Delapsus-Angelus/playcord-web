# playcord-web

The public pages behind PlayCord's gift list links. They hold no code from the app and no secrets: each page reads
from PlayCord's server by the secret after the `#` in its link, which never reaches this host.

- `wishlist.html`: a member's gift list, for Christmas or any occasion. Its preview card for Messages and the like is
  `card-gift-list.png`.
- `stop.html`: the stop link in PlayCord's emails to people getting a record from a gift list (`?what=news` for its
  news). Nothing happens until its button is pressed.
- `news.html`: "Yes, send me them" from the last of those emails. Nothing happens until its button is pressed.
- `playcord-logo.png`: PlayCord's logo, for emails. `email-survey.png`, `email-playlist.png`, `email-worked-out.png`, `email-order-ready.png`: the
  banners at the top of PlayCord's emails.
- `playcord-icon.svg`, `playcord-icon-32.png`, `playcord-icon-180.png`: the same logo for browser tabs and home screens. When
  it changes, give all three new names on every page (these are from 25 December 2026): Safari goes on showing an old one by
  its name, whatever follows the `?`. `favicon.ico`, `favicon.svg`, `favicon-32.png` and `apple-touch-icon.png` hold the same
  picture under the names a browser asks for by itself, and those older copies of a page ask for.
- `playcord-bonum.woff2`: the headings' typeface (its licence is named in each page's styles).
- `index.html`: PlayCord's home page at playcord.app (preview card `card-home.png`; its pictures of the app are `home-plan-gb.webp` and `home-plan-us.webp`, its three made-up sleeves are the `sleeve-*.webp` files,
  the app's own buying order in pounds and in dollars; `home-plan.webp` is the one before, for older copies of the page). What membership costs is
  said once, in `#sides`; the worked example's sums are held by the PlayCord repository's `engine/test/websiteExample.test.ts`. `invite.html`: the page a friend
  invite opens (preview card `card-invite.png`). The older `og-` names hold the same pictures, for links already shared.
- `about.html`, `terms.html`, `privacy.html`, `support.html`, `complaints.html`: the legal and help pages. These are
  written by the PlayCord repository's `scripts/web-pages.ts` (`npx tsx scripts/web-pages.ts ../playcord-web`), so
  change them there, not here.
- `.well-known/apple-app-site-association`: which links open PlayCord where it's installed: `/app`, and `/admin` with its
  parts (staff only, PlayCord 1.0.4). `admin/`: what those `/admin` links show where PlayCord isn't installed.
- `csp.py`: adds each page's Content-Security-Policy. Run `python3 csp.py .` after changing any page's script.
- `CNAME` (the playcord.app domain) and `robots.txt` (link-preview bots may read the pages; search engines the home page alone).
