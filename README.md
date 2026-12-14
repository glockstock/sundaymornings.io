# sundaymornings.io

The website of Sunday Mornings Technology, the trade name (DBA) of Sunday Mornings Nutrition LLC, served by GitHub Pages at https://sundaymornings.io.

- `index.html`: the front page, with Hard Count as the lead story and the feedback address.
- `hard-count/`: Hard Count's help and support page (the App Store support URL) and the pictures it uses.
- `hard-count/build/`: where a build shared from the game lands for anyone without the app. A small script reads the build's summary from the link's `#build=` part, as text only, and sends nothing anywhere. On an iPhone with the app, iOS opens these links in the app instead.
- `.well-known/apple-app-site-association`: tells iOS that Hard Count (team `3NVDP4QG25`, `io.sundaymornings.hardcount`) opens links under `/hard-count/build/`. The app names this domain in its entitlements (Hard Count's SPEC.md, iOS app, Build links). `.nojekyll` keeps GitHub Pages from dropping the dot folder.
- `privacy/`: the privacy policy for Hard Count and this site (the App Store privacy policy URL). It describes what Hard Count's league server keeps and what its play data sends, so keep it in step with the game's SPEC.md (League server, and League server, Telemetry). The game links to it from Rules, Privacy and from its first-launch question in Europe.
- `style.css`, `sun.svg`: the look and the icon. System type only; the site asks no other host for anything.

The game is not playable on the web: it is served to the iOS app alone, so the site links to the App Store, not to a browser version.

Static files, no build step. Players write to feedback@sundaymornings.io. The domain's mail goes through Mailgun, which forwards it to the owner's inbox.
