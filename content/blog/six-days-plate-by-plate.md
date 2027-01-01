+++
title = "Six Days: Plate by Plate, Seven Themes and a Harder Homelab"
date = 2027-01-01
description = "A new food tracker that an AI assistant can log to, seven baseball themes for twinight and a theme for every site, linedrive fixes, arm-flake archived, a New Year's Day spent hardening ridgeline, and a first look at an audiobook and ebook server."

[taxonomies]
tags = ["nix", "nixos", "open-source", "rust", "swift", "self-hosted", "security"]
+++

The [last roundup](@/blog/nine-days-26-1-0.md) went out on December 27th. The
six days since come to about seventy-five commits across fifteen repos, not
counting the daily pin updates, plus one new repo. Most of the last day went to
making my machines harder to break, by me or anyone else.

## Plate by Plate

The new repo is [Plate by Plate](https://github.com/red-oxide/plate-by-plate), a
food tracker for iPhone that an AI assistant can log to. It's the sibling of
Pound by Pound: one keeps my weight, the other what I eat.

- **The server**, `plated`, keeps the log in SQLite and offers MCP tools to log,
  list, fix and delete food, and to save foods I eat often. So I can tell Claude
  what I had for lunch and it lands in the log.
- **The iPhone app** shows today's food with calorie, protein and sodium totals.
  Food can be logged by hand, from a saved food, or from a recipe in
  [Mealie](https://mealie.io). It syncs with the server and saves everything to
  Apple Health, and without a server it all stays on the phone.

A log entry keeps its own copy of the nutrition, so fixing a saved food or a
recipe later doesn't rewrite past days. A nutrient nobody entered counts as
missing, not zero, and the totals say how many entries don't list it. It tracks
every nutrient Apple Health does, plus trans fat and added sugar.

It runs on sideling behind Caddy, next to an MCP server for Mealie itself, so
an assistant can look up a recipe and log it in one go. Neither the server nor
the app has a release yet.

## Seven themes, and one for every site

[twinight](https://twinight.red-oxide.org) has seven new themes, each with a
dark and a light variant, all baseball or close to it:

- **twinight**, its own: the second game of a doubleheader under the lights at
  dusk. The light variant is the first game, before the lights.
- **scorecard**, a hand-turned scoreboard, with the paper scorecard as its
  light variant.
- **rain-delay**, tarp blue and wet slate with one bright warning flag.
- **cactus** and **grapefruit**, spring training in Arizona and Florida.
- **barnstorm**, the old barnstorming tours, in sepia and barn red.
- **blue-ridge**, the Appalachian ridges in haze, fall orange and moss.

Every accent is readable against its background, at a contrast ratio of at
least 4.6:1. twinight also gained colors for twelve more programs (foot,
alacritty, ghostty, wezterm, hyprland and others), plus FreeCAD and
ConstructCraft. `lib.base24.tinted` brings in every scheme from the
[tinted-theming](https://github.com/tinted-theming/schemes) gallery, refreshed
weekly.

[rivet](https://rivet.red-oxide.org) picked them all up, so it now has
twenty-six schemes, and each site got its own: barnstorm for pressbox,
rain-delay for rivet, scorecard for this site, and themes of their own for
birdland, twinight and red-oxide.org.

## linedrive, and the end of arm-flake

[linedrive](https://github.com/red-oxide/linedrive)'s first week on blueridge
turned up two bugs:

- A later disc of a season was never compared with its own episodes, because
  the search stopped after a fixed count from the guessed start. It now tries
  one episode per disc length first, then searches around the first match.
- A title that failed to rip held up the whole disc. It can now be left out,
  and it's remembered, so a retry can fetch it later.

With linedrive doing the job, [arm-flake](/projects/arm-flake/) is archived,
and FileBot left ridgeline too, since linedrive names and files discs itself.

## Hardening ridgeline

New Year's Day went to [ridgeline](https://github.com/chrisppy/ridgeline), my
NixOS config, and to making it fail less and expose less.

**CI across every repo:**

- Every GitHub Action in every repo is pinned to a commit, so a moved tag
  can't change what runs. In ridgeline, Dependabot proposes new versions once
  they're a week old.
- The job that moves a host's `tested-` branch, which autoupgrade pulls from,
  runs on its own after the checks pass, and only for master. The builds no
  longer have write access.
- Third-party projects I pin (openGym, a Mealie MCP server and a few others) no
  longer update nightly. A weekly pull request proposes their new versions
  instead, so nobody else's release runs here unread.
- Pull requests only build the hosts they can change.

**Services on sideling:**

- Audiobookshelf and Mealie now run sandboxed, like everything else I host.
- NFS shares are only open to blueridge. Before, any device on my tailnet could
  write to them, and NFS trusts whatever user ID a client claims.
- Caddy's admin port is closed.
- The wildcard certificate comes from NixOS itself, not from a Caddy plugin.
  So no more plugin hash that changes with every Caddy release.
- pressbox's server caps how long a title it will parse. A feed that redirects
  to another host can't send the server to addresses inside my network.

**systemd:**

- **Boot counting:** every new generation gets three tries to boot. A boot only
  counts once SSH and Tailscale are up. If it doesn't count, systemd-boot goes
  back to the previous generation, so a bad autoupgrade undoes itself.
- **A hardware watchdog on sideling** reboots it if it hangs for 30 seconds. So
  a generation that hangs at boot loses its tries on its own, without me.
- **systemd-oomd** now watches the desktop sessions too. When memory runs out,
  a Nix build is stopped before the app using the most, and either is better
  than the whole desktop freezing.
- The journal and crash dumps are capped at 1G each.
- The kernel keeps its addresses and log to root, BPF needs root, and hosts
  ignore redirects that could reroute their traffic.

## Next: an audiobook and ebook server

The next new repo is already under way: a Rust server for audiobooks and
ebooks, which will replace Audiobookshelf on sideling. For now it's called
doubleheader, for two games on one ticket, though the name may not stick. The goal is to treat a book's audiobook and ebook as
one book: progress syncs across devices, and you can stop listening in the car
and pick up the text at the same place. It will import my Audiobookshelf library
and listening progress, and like pressbox it has a clean API for apps of my own
later. It's early, with nothing to try yet.

Also next is reinstalling smoky, my old laptop. The new layout encrypts the
whole disk, unlocked with a YubiKey, and starts with a fresh root on every boot.
