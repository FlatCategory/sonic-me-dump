# Sonic.me — Preservation Dump

This repository is a **non-profit static dump** of the free **Sonic.me** minigame
(the Sonic 35th Anniversary avatar creator), originally published at
https://sonic-me.com.

Its sole purpose is **software preservation**: to keep accessible a free,
time-limited piece of content that may be taken offline at any time. There is
no commercial intent, monetization, or financial gain involved.

## About the Content

* All content (including code, images, audio, trademarks, and characters) is
  owned by **SEGA** and/or its respective rights holders.
* Sonic, Sonic the Hedgehog, and related logos are registered trademarks of
  **SEGA CORPORATION**.
* This project is **not affiliated with, sponsored by, or endorsed by SEGA**.
* The archived copy has only been modified to work offline: file references
  were redirected to local assets, and analytics, tracking, and cookie-related
  scripts were removed.

## Running Locally

Because the project uses ES Modules, it will not work when opened directly via
`file://`. Serve it over HTTP instead:

```bash
python3 -m http.server 8000
```

Then open:

```text
http://localhost:8000/www.sonic-me.com/index.html
```

(The root `index.html` automatically redirects to the game.)

## Disclaimer / Takedown Notice

If you are a rights holder and would like this material removed, simply get in
touch and I will take it down immediately. No questions asked.

This repository is provided solely for archival and preservation purposes and
does not claim ownership of any copyrighted material contained within.
