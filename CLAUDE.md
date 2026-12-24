# ScoreIt Website — Claude Context

Static marketing / support site for the ScoreIt iOS app (source: `../ScoreIt-iPhone`).
To be published as GitHub repo **ScoreIt-Website** with GitHub Pages →
https://azbarks.github.io/ScoreIt-Website — `../../../app_web/index.html` links to `help.html`,
so keep that repo name and `help.html` filename.
Same structure as the BookIt (`../../BookIt/BookIt-Website`) and GrillIt (`../../GrillIt/GrillIt-Website`) sites —
plain HTML + one shared `style.css`, no build step, no JavaScript.

## Pages
- `index.html` — hero (phone mockup of the games list), trust bar, feature grid, how-it-works, band
- `help.html` — full guide, sidebar of sections; keep in sync with the app's behavior
- `privacy.html` — App Store privacy-policy URL
- `support.html` — App Store support URL (email azbarks@gmail.com)
- `style.css` — tokens + nav/footer/buttons. Colors from the app icon: felt green `#123F2A`
  (nav), accent green `#2F7D4E`, pencil gold `#D9A520`; Bitter + Source Sans 3. Light + dark.
  Token names (`--ember`, `--flame`) are kept from the GrillIt stylesheet so page styles copy across.
- `images/` — `icon.png` (256), `favicon.png` (64), `apple-touch-icon.png` (180), resized from
  `../ScoreIt-iPhone/ScoreIt/Assets.xcassets/AppIcon.appiconset/AppIcon.png`

## At release (TODO)
- `index.html` `#download`: swap the "Coming soon" badge for the real App Store button
  (commented template is right there), and change the hero tag to "Available now on the App Store".

## Keep accurate
- **Privacy page must match the app.** ScoreIt makes **no network requests** and asks for
  **no permissions**. Data is JSON in the app's Documents folder (`scoreit.json`, `series.json`,
  `players.json`) — on device only, no iCloud sync, included in the device backup. If the app
  ever adds sync, a network call or a permission, update `privacy.html` and the App Store labels.
- Help describes: the 9 presets (winner direction, target, round hints — mirror `GamePreset` in
  `Models.swift`), New Game fields (Spades/Euchre are 2 teams of 2), Add Round (blank = 0, Hearts 26 /
  Rummikub 0 round-total check, Projected Totals when there's a target), standings + round wins
  (outright best only), tap a round to edit / swipe to delete, auto-end at target vs ••• End Game
  Now / Reopen, Series (most nights won vs total score, 2–12 players, Add Night with Who Played,
  team games not offered for nights, End Series Now, deleting a series deletes its nights),
  Recent Players chips, Admin (gear icon).
