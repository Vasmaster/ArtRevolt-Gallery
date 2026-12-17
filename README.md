# ArtRevolt Gallery — artrevolt.gallery

Gallery + blog site for ArtRevolt (Vasil Grancharov). Static HTML on GitHub Pages; the studio site is artrevolt.nl.

- `index.html` — gallery landing
- `blog/` — blog index and posts (images in `blog/img/`)
- `feed.xml` — RSS feed; Buttondown reads it to email new posts
- `agi.html`, `canvas.html` — gallery pages (media still served from artrevolt.nl)

New post: copy a post HTML file in `blog/`, add a card to `blog/index.html` and a `<item>` to `feed.xml`.
Newsletter username: set in each subscribe form (`buttondown.com/api/emails/embed-subscribe/<username>`).
