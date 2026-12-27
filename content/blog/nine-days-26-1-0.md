+++
title = "Nine Days: 26.1.0, Three Sites and a Disc Ripper"
date = 2026-12-27
description = "pressbox 26.1.0 shipped after all, pressbox-darwin went to TestFlight with its Watch app and gained CarPlay and Apple TV, three more projects got websites, and linedrive replaced ARM on my desktop."

[taxonomies]
tags = ["nix", "nixos", "open-source", "rust", "swift", "self-hosted", "website"]
+++

The [last roundup](@/blog/four-weeks-no-flake-inputs.md) ended with a guess: the
next pressbox server release had waited so long that it would probably be
27.0.0. It wasn't. Two days later pressbox 26.1.0 was tagged, with more in it
than I'd planned. The nine days since that post come to about a hundred commits
across ten repos, not counting the daily pin updates, plus one new repo.

## pressbox 26.1.0

[26.1.0](https://red-oxide.org/news/pressbox-26-1-0/) is mostly about clients
keeping up with the server without asking for everything again:

- `GET /api/v1/events` tells clients about changes as server-sent events, so
  they stop polling, and `GET /api/v1/changes` says what changed since a
  client's last call.
- Writes can carry the time they were made, and an older one than the server's
  is ignored, so a phone coming back online doesn't undo what you did since on
  another device.
- The server keeps feed and episode artwork scaled down and serves it, so
  clients no longer download full-size artwork from every podcast's host.
- Feeds with a WebSub hub arrive within seconds, if the server can be reached
  from the internet.
- Apps can ask for a feed, and `pressboxctl requests` prints the requests as
  configuration to paste.
- Devices can be listed and signed out over the API, `pressboxctl status` lists
  feeds that moved or are gone, and pressboxd can take its own backups.
- A container image, `ghcr.io/red-oxide/pressbox`, built with Nix and published
  with each release, with a Quadlet and a compose file, plus docs for running
  the server without NixOS.

The desktop and terminal clients use most of it: their lists follow the server,
and both list signed-in devices and ask for feeds. The desktop client shows the
server's artwork. Behind the scenes, the feed, chapter and transcript parsers
are now fuzzed every night, and Dependabot keeps `Cargo.lock` current.

## pressbox-darwin on TestFlight

pressbox-darwin [26.1.0](https://red-oxide.org/news/pressbox-darwin-26-1-0/)
went to TestFlight the same day, Apple Watch app included. It also does the
26.1.0 things above, keeps changes made offline (with Tailscale off, say) until
the server takes them, saves the position when a call or Siri interrupts an
episode, and has a demo with sample feeds for trying it without a server. That
demo is also what App Review uses.

Since then it gained two more places to listen, not released yet:

- **CarPlay:** Up Next, your podcasts and downloaded episodes, with Now Playing
  for skipping, speed and chapters, even with the iPhone locked.
- **An Apple TV app** for podcasts: Up Next and your podcasts as artwork, video
  episodes in the system player with their chapters, and pairing with a code.

pressbox-android caught up with 26.1.0 too, and still waits for 2027 for its
first release.

## Three more sites

pressbox's site worked well enough that three more projects got one, all built
the same way with Zola and rivet:

- [birdland.red-oxide.org](https://birdland.red-oxide.org), with screenshots of
  every app in the suite, light and dark, taken by a NixOS VM test in CI.
- [twinight.red-oxide.org](https://twinight.red-oxide.org), with a page showing
  all six themes.
- [rivet.red-oxide.org](https://rivet.red-oxide.org), for the theme the sites
  themselves use. rivet gained a schemes component for it, which shows color
  schemes as cards.

red-oxide.org's project pages for these and for pressbox's apps now send you to
the new sites. rivet's Atom feed also carries the whole post now, rather than
only the part before the break, so a feed reader shows this one in full.

## linedrive

The newest repo replaces something I packaged only last month.
[arm-flake](/projects/arm-flake/) got Automatic Ripping Machine running
natively, but ARM could tell which show a TV disc held and never which episodes.
So I wrote [linedrive](https://github.com/red-oxide/linedrive), named for what
you do to a baseball, and for the drive: a Rust daemon next to the optical drive
and a terminal client.

Nothing is ripped until you approve it. You see each title, what it will become,
and which parts are guesses. It ships with
[TheDiscDb](https://github.com/TheDiscDb/data)'s list of which title is which
episode or extra on about 7,500 discs, so most lookups never go online, and it
falls back to the label, TMDb or OMDb, runtimes and where the previous disc
ended. For shows it can't be sure of, it can transcribe part of each episode
with whisper.cpp and compare it with the season's subtitles. Progress is saved
after every step, so a failed encode or a power cut doesn't mean starting over,
and folders carry TMDb or IMDb ids so Jellyfin can't mistake them.

It replaced ARM on blueridge on Christmas night, encoding AV1 on the Arc GPU
into the same Jellyfin library.

## ridgeline

Smaller things in my NixOS config:

- [openGym](https://github.com/DuarteSantos8/openGym), a self-hosted workout and
  body-weight tracker, on sideling. It runs from its own NixOS module, with its
  MCP server over HTTP so assistants on my tailnet can read and log workouts.
  Its Nix packages left out files the server loads, so ridgeline adds them until
  upstream does.
- New desk gear on blueridge: alsa-scarlett-gui for a Scarlett Solo, with a mono
  mic source for OBS and calls, Solaar for a Logitech keyboard, and camera
  controls for the webcam.
- Home Assistant's Z-Wave server, built with Node 24 after nixpkgs moved to Node
  26 and it stopped building.

devfmt learned to leave systemd units, Quadlets and TSV files alone, and this
site has a new avatar, a mason jar.

Next is tagging the CarPlay and Apple TV work, and finally Pound by Pound's
first tag, which sends it to TestFlight.
