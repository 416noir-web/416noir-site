# 416noir site

Portfolio site for 416noir: photo and video for corporate, private events and sports. Ajax, Ontario.

The whole site is one file, `index.html`. The logo is embedded in it; the original is in `assets/416noir-logo.png`.

## Adding work

Each project in the "Recent work" section is an `<article class="frame">`. Notes inside `index.html` show where to put photos and YouTube or Vimeo video IDs.

## Links to send prospects

- Corporate: `/#corporate`
- Private events: `/#events`
- Sports: `/#sports`

## Client logo row

A "Trusted by" row sits under the hero and is hidden until it has logos. Put logo files in `assets/clients/`, add one `<li>` per client in the `#clients` section of `index.html` (real client name as the alt text), then remove the `hidden` attribute. Only list clients who agreed to be named.
