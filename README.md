# jamble-policies

The public pages the App Store listing and the game's Settings screen link to.

- `privacy.html` — App Store "Privacy Policy URL". Describes what Jamble actually
  does: no data of ours, rewarded AdMob ads, UMP consent, ATT.
- `support.html` — App Store "Support URL", and the destination for a player who
  needs help.
- `terms.html` — linked from Settings → Terms in the game.

Jamble's listing used to point at SlideOut's pages. The privacy one said the app
"does not collect, store, or transmit any personal data" and had "no advertising
or tracking SDKs" — true of SlideOut at the time, false of Jamble, which ships
AdMob. That is the reason this repo exists; do not point Jamble back at them.

Served by GitHub Pages from `main`. Anything changed here is live within a minute.
