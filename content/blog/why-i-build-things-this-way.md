+++
title = "Why I Build Things This Way"
date = 2026-12-25
description = "Why I settled on NixOS, Rust, and Claude, and what fills in around them: native phone apps, niri, Quickshell, Tailscale, Cloudflare, and Zola."

[taxonomies]
tags = ["nix", "nixos", "open-source", "quickshell", "rust", "self-hosted", "swift", "website"]
+++

I like software that's interesting to build and boring to run. Almost every tool
I've settled on comes back to that, from NixOS on my machines to the static site
you're reading.

Three of them do most of the work: NixOS runs everything, Rust is what I reach
for first, and Claude helps me write it. The rest fill in where those three
stop: native apps on phones, niri and Quickshell on my desktop, and Tailscale,
Cloudflare, and Zola for getting things online.

My last roundup counted about 460 commits across fourteen repos in four weeks.
That's a lot for side projects, and Claude is a big part of how it happened.
NixOS and Rust are a big part of why I'm comfortable with it.

## NixOS: the machine is in the repo

Every machine I run is described in one repo, [ridgeline](/projects/ridgeline/).
If I want to know what a host does, I read it. If I want to change it, I commit.

That makes big changes ordinary. This month Home Assistant moved from a podman
container on my desktop to a native service on my server. Home Manager and
Stylix came out of the config entirely, one app at a time. When a change goes
wrong, the previous generation is still in the boot menu.

It also covers the software I write. pressbox ships as a NixOS module, so its
feeds and users are declared next to everything else, and its tests can boot a
whole NixOS VM with the server running in it.

It isn't free. The error messages can point a long way from the mistake, and
there are usually three ways to do something, two of them out of date. I've lost
real time to an inner `config` quietly shadowing an outer one. I still wouldn't
go back to a server I set up by hand and hope I remember.

## Rust: the compiler goes first

I picked Rust because it's statically compiled, and for the security that comes
with that. The compiler checks types and memory use before anything runs, so
safe Rust rules out buffer overflows and use-after-free bugs without needing a
garbage collector. What comes out is a native binary with its crates built in.
There's no JVM or interpreter on the server to install, patch, or leave exposed.

That matters for something like pressbox, which spends its day parsing files
from strangers. I do love Go, and it would have given me a single, memory-safe
binary too. Rust just felt like a better fit. It catches data races at compile
time and makes me deal with a missing value before I can use it.

It also helps later. I've spent more than 15 years on large, long-lived systems,
and most of the work on those is changing code that already exists. Rust is good
at that part. If I add a case and forget to handle it somewhere, that tends to
be a compile error instead of a bug report.

[pressbox](https://red-oxide.org/projects/pressbox/) is where that pays off. The
server, the terminal client, and the desktop client share one crate of API
types. When I change a type, the clients that depend on it stop compiling until
they agree. The iPhone and Android apps don't get that for free, which is why
the server now publishes a generated OpenAPI description.

The tooling matters as much as the language. Clippy, cargo-deny, and coverage
all run in CI. When an advisory flagged chrono as unmaintained, I heard about it
from a failed check, and pressbox no longer uses it.

The cost is time up front. Builds are slow, async has sharp edges, and a quick
experiment is rarely as quick as it would be in Go.

## Claude: more hands, same review

I'm a senior software engineer, and Claude has been a great tool to add to my
toolbelt. It doesn't replace the experience. I still have to know what to ask
for, and when the answer is wrong.

I use Claude the way I'd use another developer on the project. It reads the
repo, makes a change, and hands me a patch or a pull request. I decide what gets
built, what gets merged, and what gets cut. Its commits carry a co-author line,
so the history says where the work came from.

It's most useful on the work I'd otherwise put off: tests, docs, changelogs,
packaging, and careful reading. Before pressbox 26.0.0 I had it review the
server. It found seven bugs, reproduced four of them with tests, and sent fixes
for all of them.

It's also wrong sometimes, and it sounds the same either way. It has sent me
patches made against old code that wouldn't apply. It wrote Swift and Kotlin for
the pressbox apps in an environment that couldn't compile either one, so that
code was a draft until CI and a real phone had their say.

## How those three fit together

One of those seven fixes shows how NixOS, Rust, and Claude work as a set.
pressbox fetches whatever URLs its feeds point at, so Claude's patch made it
refuse linked pages on private addresses. The Rust compiled and its tests
passed. Then the NixOS VM test failed, because that test serves its sample
article from localhost, which is exactly what the server now refuses.

The fix was one setting in the test. The useful part is that I didn't have to
spot the problem by reading the patch. The check booted a machine, ran the real
service, and told me.

That's the arrangement I trust. Claude makes changes quickly. Rust rejects a
whole class of bad ones before they run. Nix builds the result the same way on
my desktop, in CI, and on the server, and every machine only upgrades to commits
CI has already built. What's left for me is the part I want to spend time on:
whether the change is a good idea.

None of this replaces judgment. A program can compile, pass every check, and
still be the wrong program. But I'd rather spend my evenings on that question
than on finding out what I changed on a server six months ago.

## Where Rust stops: native on phones

Rust runs the server and the Linux clients. On phones I use what the platform
uses: Swift and SwiftUI on iOS, Kotlin and Jetpack Compose on Android.

The reason is how much of a good phone app happens outside its own window. On
the iPhone, pressbox has widgets, Siri and Shortcuts, lock screen playback, and
an Apple Watch app. On Android, Media3 handles background playback and the
system's media controls. A cross-platform toolkit could share the screens, but
I'd still be writing native code for most of that, with another layer in
between.

The price is building features twice. The server keeps that manageable: it does
the feed parsing and holds the read state, playback positions, and queue, so
each app is mostly a good client.

On the desktop, staying in Rust makes more sense, and I wanted two different
things:

- **ratatui** for the terminal, where I already spend my day. It starts fast,
  works over SSH, and is all keyboard. It hands podcasts to mpv instead of
  trying to be a media player.
- **iced** for a real window, with artwork and embedded video. It's a Rust
  library, so there's no browser engine to ship and no second language to
  bridge. Its model of state, messages, and a view is also easy to test without
  a screen.

For a client this size, on a desktop I control, iced fits.

## niri: windows that stay put

I moved to [niri](https://github.com/niri-wm/niri) from Hyprland this spring.
Most tiling compositors fit every window on the screen, so opening one more
shrinks the rest. niri puts windows in columns on a strip that scrolls sideways.
A new window goes next to the one I'm in, and everything else keeps its size.

That suits how I work. An editor, a terminal, and a browser can each be as wide
as they need to be, and the ones I'm not using are just off to the side. Each
monitor has its own strip and its own workspaces, so a change on one doesn't
rearrange the other.

It fits the rest of the setup too. The config lives in ridgeline with everything
else, and niri checks it during the build, so a typo fails there instead of at
login. It's also written in Rust, and I won't pretend that didn't help.

Scrolling takes some getting used to. A window I can't see is easy to forget,
and anyone who wants everything visible at once would be happier with a regular
tiling layout.

## Quickshell: a desktop from one set of parts

My desktop shell, [Birdland](https://red-oxide.org/projects/birdland/), isn't
Rust. It's written in QML with Quickshell, and it runs on niri.

The usual way to build a Wayland desktop is to collect a bar, a launcher, a
notification daemon, a lock screen, and a greeter, each with its own config
format and its own idea of a theme. Quickshell is a toolkit for building all of
those, so mine share one language and one color palette. Change the palette and
everything changes with it.

QML suits the job. A bar is mostly small pieces of state shown on screen, and
QML updates what's on screen when the state changes. Quickshell also reloads
when I save a file, so moving something a few pixels doesn't mean a rebuild.

What I give up is the compiler. A wrong property name in QML often shows up as a
warning while the bar is running, not as a failed build. That's a fair trade for
a status bar, and one I wouldn't make for a server.

## Tailscale, Cloudflare, and Zola: private, public, and static

That covers what runs on my machines. The other half is how it reaches the
network. Each service gets one question: who needs to get to it?

**Tailscale** is for when the answer is me. My pressbox server is only reachable
on my tailnet, so my phone can sync from anywhere and its API isn't sitting on
the open internet. There are no ports to forward, and NixOS opens the firewall
one service at a time.

**Cloudflare** is for when the answer is everyone. It hosts my websites on
Pages, so pushing a commit publishes a site, and a busy day is Cloudflare's
problem instead of my home connection's.

The two also meet in the middle. Cloudflare runs the DNS for my domain, and the
names for my private services point to addresses on my tailnet. I get a normal
web address with a real certificate, and it only goes anywhere if the device is
on Tailscale. Cloudflare answers the lookup, but the traffic never passes
through it.

**Zola** builds the websites. It's a single binary that turns Markdown and
templates into HTML, with Sass, feeds, and syntax highlighting built in, so
there's no `node_modules` folder to keep alive. The project pages pull their
text from each repo's README at build time, and both of my sites share one
theme, [rivet](https://red-oxide.org/projects/rivet/).

Tailscale and Cloudflare are services I don't run myself. Tailscale coordinates
my network, and Cloudflare serves my sites and answers for my domain. I'm fine
with that because either one could be replaced without rewriting anything I've
built. The sites are just files, and the private services are still on my own
hardware.

## Boring is better

A custom desktop shell may not sound like the work of someone who likes boring
software. But I mean boring to operate, not boring to build. If my bar breaks,
I'm annoyed. If my server breaks, my family's lights might be involved.

So the parts I depend on are plain. pressbox keeps everything in one SQLite file
and runs as a systemd service. This site is static HTML with no database behind
it. Updates arrive on a schedule, and my phone only hears about it when
something goes wrong.

Boring software fails in ways someone has already written down. It's easy to
back up, easy to move, and easy to understand again after a few months away.
NixOS and Rust can look like the opposite, since both ask a lot at the start.
What they buy is fewer surprises later, and that's the kind of boring I'm after.
