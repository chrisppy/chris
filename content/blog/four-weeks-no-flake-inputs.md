+++
title = "Four Weeks, No Flake Inputs"
date = 2026-12-18
description = "Every repo moved to tack pins, my NixOS config lost Home Manager and Stylix and became ridgeline, pressbox got a website and a Watch app, and I started an iPhone app for tracking weight."

[taxonomies]
tags = ["nix", "nixos", "open-source", "rust", "swift", "self-hosted", "website"]
+++

My last post ended with two plans: tag pressbox-darwin 26.0.0 once I trusted it,
then start the 26.1.0 server work. The first happened the next day. The second
is only partly done, because the four weeks since went to just about everything
else: about 460 commits across fourteen repos, four of them new. Here's the
roundup.

## 26.0.0, four times

That week turned into a release week. pressbox-darwin
[26.0.0](https://red-oxide.org/news/pressbox-darwin-26-0-0/) went out on
TestFlight, then [devfmt](https://red-oxide.org/news/devfmt-26-0-0/) and
base24-themes [26.0.0](https://red-oxide.org/news/base24-themes-26-0-0/) a day
later, and [rivet](https://red-oxide.org/projects/rivet/) 26.0.0 after that.
Getting there meant some housekeeping: the rest of the red-oxide repos became
REUSE-compliant, and they all run one shared check workflow from
red-oxide/github-workflows, with builds pushed to a red-oxide Cachix cache so CI
and my machines stop building the same things twice.

## Pinning with tack

The biggest change touched every repo. I moved all of them from flake inputs to
[tack](https://github.com/manic-systems/tack): pressbox and its apps, birdland,
twinight, devfmt, rivet, freecad-flake, both websites and my NixOS config. Each
repo lists its pins in `.tack/pins.toml`, and `flake.nix` has no inputs at all.
Once a day a workflow runs `tack update`, checks the result still evaluates, and
commits the new lock. `flake.lock` is gone everywhere.

What sold me was having one tool for everything a repo pins. freecad-flake's
FreeCAD plugins and the Helix plugins in rebar used to be pinned in their own ad
hoc ways; now they sit in the same file as nixpkgs. `[all_follow]` points every
nested nixpkgs at the top-level one in a single line, which used to mean a
`follows` per input.

devfmt changed along with it. Languages are opt-in now: each repo turns on the
formatters it needs instead of getting all of them and excluding the rest. It
also gained Python (ruff), which freecad-flake and the pressbox demo server
needed.

## ridgeline

My NixOS config has a name now. chrisppy/nixos became
[ridgeline](/projects/ridgeline/), and it changed more than any other repo this
month, about 150 commits' worth.

The big one: Home Manager and Stylix are both gone. App by app (kitty, fish,
starship, Helix, git, bat, eza, ripgrep, yazi, niri, mpv and the rest), the
config moved onto wrappers that carry their own settings and get their colors
straight from twinight. Once nothing was left, Home Manager came out entirely,
and Stylix soon after. The modules are laid out as hosts, features and meta now,
LibreWolf, jujutsu and QMK are out, and Element was swapped for FluffyChat.

Along the way:

- Upstream Nix instead of Determinate Nix, and tack on every host.
- NixOS 26.11.
- sideling runs a self-hosted [ntfy](https://ntfy.sh) that pushes alerts for
  ZFS, SMART, disk space, failed units, certificates and upgrades to my phone.
  Auto-upgrades only take a commit CI has already built, and sideling reboots
  when an upgrade changes the kernel.
- Home Assistant moved off a podman container on blueridge to the native NixOS
  service on sideling, with the Z-Wave stick, and shows up in Apple Home through
  the HomeKit Bridge.
- Declarative passwords on every host, firmware updates through fwupd, and a
  tighter Tailscale firewall that opens ports per service.
- An installer ISO with a `ridgeline-install` script.
- OBS Studio on blueridge, with record and virtual-camera hotkeys through niri
  and a small tool for the OBSBOT webcam.
- A `brush` shell next to fish, which I plan to move to.

## Three new flakes

[rebar](https://red-oxide.org/projects/rebar/) makes steelix, the Helix fork
with [Steel](https://github.com/mattwparas/steel) plugins, declarative on Nix: a
wrapped `hx` with tack-pinned plugins, and NixOS and Home Manager modules.
ridgeline's Helix now comes from rebar, languages included.

[arm-flake](/projects/arm-flake/) runs Automatic Ripping Machine natively on
NixOS. I started with ARM's container under podman, but I wanted it to encode
AV1 on blueridge's Arc B580, so instead of getting the GPU into the container I
packaged ARM itself, with a HandBrake built for Quick Sync. Finished rips land
in sideling's Jellyfin library over NFS, and the MakeMKV and OMDb keys come from
sops.

[constructcraft-flake](/projects/constructcraft-flake/) packages ConstructCraft,
an open-source BIM app, from its source release. It's two days old and so far
only does that, and it's in ridgeline next to FreeCAD.

[freecad-flake](/projects/freecad-flake/) itself builds FreeCAD 26.3 from source
until nixpkgs catches up, and can write `user.cfg` and `system.cfg` from Nix,
either merged into FreeCAD's own settings on each launch or replacing them.

## twinight

base24-themes is now [twinight](https://red-oxide.org/projects/twinight/), named
for the twi-night doubleheader that starts in daylight and ends under the
lights, since every theme has a light and a dark variant. It has a new icon, a
baseball half in shadow like the moon at dusk. Five new themes went in
(Spangled, Eastern Shore, Blue Crab, Harbor and Red Oxide), each tested for WCAG
contrast.

It's also what replaced Stylix. Besides schemes, twinight now has colors for
each app in a file of its own, wrapper modules that apply them, GTK, libadwaita
and Qt colors with icon, font and cursor themes, a Plymouth boot splash, a
GtkSourceView scheme and a recolored NixOS logo.

birdland followed the same path: each app in the suite is a wrapper, and the
whole suite is a NixOS module. Its feeds indicator talks to my pressbox server
now.

## pressbox

[pressbox.red-oxide.org](https://pressbox.red-oxide.org) is up. It walks from an
empty NixOS host to reading on every client: installing the server, declaring
feeds and users, pairing a device, and setting up the terminal, desktop, iPhone
and Android apps, followed by a reference for every server option, the
`pressboxctl` commands and the API. The screenshots come from a demo server with
made-up feeds, which I wrote so the site wouldn't show my own subscriptions.

On the server, the API now has a generated OpenAPI description, the first piece
of 26.1.0. The rest of this month's server work was hardening and dependencies:
a fix so full-text fetching works under the service's sandbox, moving off a few
yanked crates, a RustSec advisory, and docs for restoring a backup. 26.1.0 still
isn't tagged, so per last post's rule it's probably 27.0.0 now.

pressbox-darwin got the biggest feature: an Apple Watch app. The iPhone copies
the first three episodes in Up Next to the watch, and they play there through
Bluetooth headphones with no phone, network or server, with chapters and speed.
Progress goes back through the phone when it's in reach. The iPhone app also
reopens on the last episode played instead of forgetting it.

pressbox-android went from a placeholder to matching the iPhone app, enough to
screenshot for the site. Real work on it is still a 2027 thing.

## Pound by Pound

The newest repo is an iPhone app for tracking weight toward a goal. It started
as 7th Inning and became [Pound by
Pound](https://red-oxide.org/projects/pound-by-pound/) a week later. Weigh-ins
come from Apple Health, so any smart scale that writes to Health works. Progress
is measured in milestones (a percentage of body weight, or every set number of
pounds) and each one gets a forecast date. You can track against the scale
reading or a smoothed trend weight, and pick how the forecast is shaped.

It filled up fast: a Trends chart you can scroll, zoom and touch for a day's
numbers, including body fat, lean mass and BMI from Health, home and lock screen
widgets, a weekly summary and reminder, Shortcuts and Siri, PDF and CSV exports,
goals and settings in iCloud, and modes for bulking and for pregnancy. It has no
accounts, servers or analytics, and its privacy policy is the first page in
red-oxide.org's new [privacy](https://red-oxide.org/privacy/) section. It isn't
tagged yet; the first tag sends it to TestFlight.

## And the sites

rivet's new default style, Dugout, puts stitched baseballs on the headings, and
the theme now ships every twinight scheme and lets visitors switch.
red-oxide.org added projects pages for rebar, rivet and Pound by Pound, and its
pressbox page now sends you to the new site.

Next up is actually tagging the next pressbox server release, whatever number it
ends up with, tagging Pound by Pound for TestFlight, and getting the Watch app
into testers' hands.
