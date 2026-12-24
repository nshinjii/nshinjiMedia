# Nshinji Media

Gaming, music and streaming site for Nshinji, published at https://nshinjimedia.co.uk/.

## Website

`index.html` is the whole home page, with its script. Styles are in `assets/site.css`, and the fonts (Anybody and Schibsted Grotesk, both open source) are served from `assets/`.

- The name stands on a black stage. The dots of the i, j and i are a play button, sound bars and a live dot, and they open the same Watch, Listen and Live tabs as the buttons below.
- **Watch** shows the newest long video from YouTube channel `UCIa-bzHuoaBa6HxGaRTyA7g`, or the newest Short if there are no long ones. Other uploads go in a row underneath.
- That channel also carries Byco's web design videos. Titles that mention websites, web design or Byco are left out by the `BYCO` pattern in the script, and so is anything YouTube has no thumbnail for.
- **Listen** has a track list typed into the HTML. Update it when new music comes out.
- **Live** is Twitch channel `nshinjii`.
- YouTube, Spotify and Twitch load only when someone presses play. If that changes, update `privacy.html`.

## Publishing and automatic updates

GitHub Pages uses the `.github/workflows/youtube.yml` workflow. It runs on pushes to `main`, manually through Actions, and on an hourly schedule (GitHub may delay scheduled runs).

The workflow fetches the latest YouTube RSS entries, merges them with the previous published archive, and publishes `content.json` alongside the website. The browser checks for updates every five minutes while visible. Existing uploads are kept when YouTube is unavailable; views only update where the feed provides them.

To update the design, edit `index.html`, commit to `main`, and confirm the latest **Update YouTube Videos** run succeeds. Keep the `let uploads=[...],videoFilter=` seed declaration intact: the workflow reads it as its initial archive.

`index.html`, `privacy.html`, `404.html`, `robots.txt`, `sitemap.xml` and the `assets` folder are copied into the published site by the workflow. Add any other new file to its **Prepare website** step or it won't be published.

`CNAME` stores the custom domain. Preserve it when publishing. No secrets or API keys are needed for the public feed.
