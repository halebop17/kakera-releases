<p align="center">
  <img src="kakera-icon.png" width="128" height="128" alt="Kakera app icon">
</p>

<h1 align="center">Kakera</h1>

<p align="center">
  A free, native BitTorrent client for Mac.<br>
  <a href="https://halebop17.github.io/kakera-releases/"><strong>Website</strong></a> ·
  <a href="https://github.com/halebop17/kakera-releases/releases/latest"><strong>Download</strong></a> ·
  <a href="https://github.com/halebop17/kakera-releases/releases">Release notes</a>
</p>

<p align="center">
  <img src="docs/img/window-dark.png" width="880" alt="The Kakera window: a list of downloads, each with a strip of gold pieces, and the inspector with its fragment mosaic">
</p>

Kakera (欠片) is Japanese for a fragment: the shard of a broken bowl, one piece of something whole. Every torrent
arrives that way, thousands of pieces in no particular order. Open a .torrent file or a magnet link, and each download
becomes a mosaic that fills in gold as its pieces land.

**Free · macOS 26 or later · Apple silicon**

## What it does

- **The mosaic.** Every row in the list carries a strip of its pieces; the inspector opens it up. Gold is what you have,
  green is arriving right now, dark is still missing. Downloading, seeding, paused and completed each have their colour.
- **Look first.** Kakera fetches a torrent's file list before anything downloads, and shows three checks: whether any
  peer has a full copy, whether Windows programs or scripts are inside (they start unticked), and whether it fits on
  the drive you chose.
- **Details window.** Overview, Files (High, Normal or Skip per file), Peers (each peer's client, TCP or µTP, speeds and
  the fragments it has) and Trackers.
- **Quiet.** Looks for new peers slowly while seeding, which halves its CPU use at the same upload speed. Keeps the Mac
  awake while downloading on power and lets it sleep when done. Half-finished downloads stay out of Time Machine.
  Stops cleanly on a full disk or a missing drive and picks up where it was.
- **Limits.** One-click speed limits from the sidebar gauge, per-torrent limits, seeding that stops at a ratio or after
  a time, and a queue for how many torrents run at once.
- **Made for the Mac.** Light and dark, notifications, Quick Look, magnet links and .torrent files, drag and drop,
  encryption, DHT, local peer discovery, UPnP and NAT-PMP. Built on libtorrent 2.0.

Kakera has no search and no index: it opens the torrents and magnet links you bring. Use it for what you are allowed
to share, such as Linux images, open data, public-domain archives and your own files.

## Install and update

Download the DMG from the [latest release](https://github.com/halebop17/kakera-releases/releases/latest), open it and
drag Kakera to Applications. Kakera checks for updates once a day and asks before it installs anything
(Kakera ▸ Check for Updates… checks now).

## Problems

Open an [issue](https://github.com/halebop17/kakera-releases/issues) with your macOS version, Kakera's version and what
happened.

This repository only distributes Kakera; the source code isn't here.
