# sundaymornings.io

The website of Sunday Mornings LLC, served by GitHub Pages at https://sundaymornings.io.

- `index.html`: the front page, with Hard Count as the lead story and the feedback address.
- `hard-count/`: Hard Count's help and support page (the App Store support URL) and the pictures it uses.
- `privacy/`: the privacy policy for Hard Count and this site (the App Store privacy policy URL). It describes what Hard Count's league server keeps and what its play data sends, so keep it in step with the game's SPEC.md (League server, and League server, Telemetry). The game links to it from Rules, Privacy and from its first-launch question in Europe.
- `style.css`, `sun.svg`: the look and the icon. System type only; the site asks no other host for anything.

Static files, no build step. Players write to feedback@sundaymornings.io. The domain's mail goes through Mailgun, which forwards it to the owner's inbox.
