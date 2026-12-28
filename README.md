# Your PSP website

A starter page for the PSP's built-in browser. GitHub Pages is HTTPS only, so a PSP needs custom firmware and a TLS plugin.

## Put it online
1. Press **Use this template > Create a new repository** (public).
2. In your repo: **Settings > Pages > Deploy from a branch > main, / (root) > Save**.
3. Wait a minute or two, then open `https://YOURNAME.github.io/REPO/` on your PSP.

## Make it yours
- `index.html`: your text and links.
- `banner.gif`: your banner, 460 x 60.
- `song.mp3` and `feed.xml`: your music. In `feed.xml` and `app.xpd`, change `pierrelouys.github.io/psp-site` to your own address, and set `length` to the MP3's size in bytes.
- `ps1_ad_1998.mp4`: the sample video. For your own, use H.264 Baseline with AAC audio, no bigger than 480 x 272.
- The demo app: `data.zip` holds it, only to show how the installer works. Swap in your own files using the same `PSP/GAME/NAME/` paths, then set `Size` (KB) in `app.xpd`.
- `EBOOT.PBP` here is the installer: it unpacks `data.zip` to the memory stick. 

## Using an AI?
Tell it: 480 x 272, HTML 4, old JavaScript (`var` only), no flexbox or grid, PNG/GIF/JPEG only.
