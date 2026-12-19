# Changelog

What changes for you in the DISC server, release by release. A release is
named after FiiO's firmware and our number for it: 2.57.5 is the fifth server
for FiiO's 2.57. Each published release is a `v<version>` tag with its package
on the [releases page](https://github.com/eudj1n/snowsky-disc-server/releases).
Entries stay short; why is in the developer documents (`docs/`), how in the
commits.

## [2.73.1] — 2026-12-19

The first server for FiiO's firmware 2.73. Published as a pre-release on the
emulator's acceptance; a full release since the owner's player ran it
(2026-12-19: installed by the boot layer 2.73.1, confirmed).

- The same server as 2.57.11, for FiiO's 2.73: its catalogs admit the same
  commands, queries and store; none of 2.73's new commands yet.
- After a power-on FiiO's 2.73 brings the last track back only with the
  player's memory-play setting on, and then plays it; with the setting off
  nothing is loaded (2.57 brought it back paused).

## [2.57.11] — 2026-12-10

- Card only: the server offers Disc Player 1.2.0 by default (ListenBrainz's
  similar artists, albums and genres, My wave as an automatic playlist, and
  the page reading the store as its changes since it last looked), so the
  boot layer's installer puts it on the card beside the server.
- The store lists a collection's records updated after a moment
  (`records?since=<seconds>`), so the page reads only what changed since
  it last looked.
- Card only: the store's `auto_playlists` catalog admits the page's My wave
  list (`kind` `my_wave`): the neighbours of what you played lately, by
  ListenBrainz's similarity and the listeners' genres. The card's
  `.disc/catalog/store.json` override takes it before a release does.
- An app on the card names the outside hosts its page may reach in its own
  `origins.json`, as it has since combined-009; the server keeps no list of
  them any more, so a new provider of Disc Player needs no server release.
  The gateway now takes up to 32 origins in an app's file (16 before).

## [2.57.10] — 2026-10-21

- Card only: the server offers Disc Player 1.1.0 by default (AutoEq's
  headphone corrections, lrc.red's word timings, the album's identify window
  that fits the screen), so the boot layer's installer puts it on the card
  beside the server. The gateway itself is 2.57.9's.

## [2.57.9] — 2026-10-21

- Card only: the page may reach `cdn.jsdelivr.net` for AutoEq's headphone
  corrections once you allow that source, and the store keeps which
  headphones each equalizer preset Custom 1–10 holds (`eq_slots`), so every
  browser shows it.
- Card only: the page may reach `lrc.red` for lyrics with word timings once
  you allow that source.

## [2.57.8] — 2026-10-11

- The server is the boot layer's controller, as boot release 2.57.7 and later
  name it. A boot layer before 2.57.7 cannot install this version; a server up
  to 2.57.7 takes it from the card (the boot menu's Packages screen), not as
  an update in the manager.
- The manager's update takes the server's package in either form, the
  controller's or the earlier one.

## [2.57.7] — 2026-10-10

- "Player software" lists the services the boot layer runs beside the server
  (from boot release 2.57.7), with whether each runs, and names FiiO's own
  interface "FiiO" with the firmware's version, as the boot menu lists it.
- "Player software" says where its packages are installed and removed: in the
  boot menu on the player.
- The server finds its own status where boot release 2.57.7 keeps it (the
  server is its controller), and where earlier boot layers keep it.
- With disc-health installed, the manager's "System" shows the battery, the
  free space in the player and on the card, and the card errors, crashes and
  restarts of the interface since power-on.
- With disc-network installed, it also lists the Wi-Fi networks the player
  keeps, by name, the connected one marked.

## [2.57.5] — 2026-10-08

- The boot layer's installer now puts
  [Disc Player 1.0.0](https://github.com/eudj1n/snowsky-disc-player/releases/tag/v1.0.0),
  its first public release, on the card as the app that opens at the player's
  address. The server itself is 2.57.4's, the same build.

## [2.57.4] — 2026-10-07

The first published release. It holds the work of 2.57.1 to 2.57.3, which ran
only on the developer's player.

### Apps on the card

- Disc Player, or any web app, lives in the card's `Apps` folder and opens at
  the player's address (port 7870); with several apps, you choose which.
- The boot layer's installer puts the apps this server offers on the card;
  the server's package carries only their list.

### The player in the browser

- Apps browse the library and control playback, volume, the queue, play modes,
  favorites and the sound settings through the player's own protocol, only
  with the commands a reviewed list allows, every change checked against the
  player's answer; changes need the player's serial number.
- Play history, playlists as M3U files, pins, dislikes and the apps' own data
  are kept on the card for every browser.
- The card's files: uploads and folders, covers, lyrics and audio facts, a
  card's file played in the browser, and a trash that restores what was moved
  there.

### The application manager

- A page of its own on port 7871: the installed apps, installing one from a
  zip (replacing an app of the same name only once the new one is checked),
  removing apps and choosing the one at the address.
- "Player software": this server, the menu and the interfaces installed
  beside the player's own, as the boot layer reports them.
- "Server updates": a signed `.update` file is checked as it arrives, kept
  beside the running version and switched to on request, without stopping
  the music; the page reloads itself once the new version is confirmed, and
  returns to the previous one on request.
- English and Russian, the player's own language at first; the boot layer's
  state in words under "System"; links to each project's page.
