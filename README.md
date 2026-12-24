# Nshinji Media

Gaming, music and streaming site for Nshinji, published at https://nshinjimedia.co.uk/.

## Website

`index.html` is the whole home page, with its script. Styles are in `assets/site.css`. The font is Archivo (open source), served from `assets/`, the same one Byco uses.

- Black and white with one yellow (`--sun`, taken from the video artwork), plus full-colour thumbnails and the YouTube and Spotify icon colours. No purple. The logo, headline word, video still, tiles and panels are cut on the same diagonal as the B in the Byco logo (9.2 up over 64 across).
- **Player card:** Video, Music and Stream. Video shows the newest long video from YouTube channel `UCIa-bzHuoaBa6HxGaRTyA7g`, or the newest Short if there are no long ones. Other uploads go in a row underneath.
- That channel also carries Byco's web design videos. Titles that mention websites, web design or Byco are left out by the `BYCO` pattern in the script, and so is anything YouTube has no thumbnail for.
- **Music:** the track list and the number of tracks are typed into the HTML. Update them when new music comes out.
- **Streams:** Twitch channel `nshinjii`.
- YouTube, Spotify and Twitch load only when someone presses play. If that changes, update `privacy.html`.

## Publishing and automatic updates

GitHub Pages uses the `.github/workflows/youtube.yml` workflow. It runs on pushes to `main`, manually through Actions, and on an hourly schedule (GitHub may delay scheduled runs).

The workflow fetches the latest YouTube RSS entries, merges them with the previous published archive, and publishes `content.json` alongside the website. The browser checks for updates every five minutes while visible. Existing uploads are kept when YouTube is unavailable; views only update where the feed provides them.

To update the design, edit `index.html`, commit to `main`, and confirm the latest **Update YouTube Videos** run succeeds. Keep the `let uploads=[...],videoFilter=` seed declaration intact: the workflow reads it as its initial archive.

`index.html`, `privacy.html`, `404.html`, `robots.txt`, `sitemap.xml` and the `assets` folder are copied into the published site by the workflow. Add any other new file to its **Prepare website** step or it won't be published.

`CNAME` stores the custom domain. Preserve it when publishing. No secrets or API keys are needed for the public feed.
