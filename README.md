# TARIKAH website

A static site. No build step, no backend. Upload the contents of this folder to any static host
(GitHub Pages, Netlify, Cloudflare Pages, or any web server).

    index.html          the whole page (English + Arabic)
    shots/              the two example screenshots shown under "Use it with an AI" (replace to update them)
    logo.svg            the logo, used in the header and as the browser-tab icon (replace this file with your real logo)
    skills/             the downloadable .skill files

## Add a new version

1. Copy the new file into `skills/`, e.g. `skills/tarikah-v2.1.skill`.
2. Get its size in bytes:  `stat -c %s skills/tarikah-v2.1.skill`
3. Open `index.html`, find the block marked `EDIT HERE TO ADD A VERSION`, and add one entry to `VERSIONS`
   (copy an existing entry; give it `v`, `file`, `date`, `size`, a name and the `changes` in both languages).
4. Upload again. The page sorts versions newest to oldest by version number, and marks the highest one "Latest".
   The install commands and the hero button follow the latest version automatically.
