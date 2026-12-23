<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/scenes-lockup-dark.svg">
    <img src="assets/scenes-lockup-light.svg" alt="Zacess Scenes" width="400">
  </picture>
</h1>

Calm animated scenes for the terminal, drawn in the ten [Zacess](https://zacess.com) accessible
themes. It is also a build monitor for projects in any language and can follow a shell, showing
how each command ended as a scene.

[![CI](https://github.com/zacesshq/scenes/actions/workflows/ci.yml/badge.svg)](https://github.com/zacesshq/scenes/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/zacesshq/scenes?label=release)](https://github.com/zacesshq/scenes/releases/latest)
[![Licence: MIT](https://img.shields.io/badge/licence-MIT-green.svg)](LICENSE)
[![crates.io](https://img.shields.io/crates/v/zacess-scenes)](https://crates.io/crates/zacess-scenes)

| While the build passes | While it fails |
| --- | --- |
| ![The watch mode while a build passes: a calm sea under a sun with a large ALL GOOD banner, a check mark, a caption and a status bar reading passing](docs/images/scenes/watch-pass.svg) | ![The watch mode while a build fails: a storm with a large BUILD FAILED banner, a cross, two errors with their locations and a status bar reading failing](docs/images/scenes/watch-fail.svg) |

`zacess-scenes` is one small program. It paints a scene in solid pixels, two to a character cell,
in the colours of the Zacess theme the terminal is using. Text keeps the theme's text contrast: 7
to 1 on eight themes and 4.5 to 1 on the two Warm themes. Background imagery stays below the 3 to
1 non-text contrast floor and the pixel shapes that carry meaning keep at least 3 to 1 against
the background. Many scenes have a look of their own on
the light themes, such as a day or a sunrise in place of a night. It never flashes and slows down
when the system or the person asks for reduced motion. A scene fits any terminal from 20 columns
by 8 rows up to a full screen.

## Quick start

```sh
zacess-scenes                       # the sea, in the active theme
zacess-scenes koi-pond              # one scene by name
zacess-scenes list                  # every scene and sound set
zacess-scenes --shuffle --ambient   # a new scene every five minutes, with background sound
cd my-project && zacess-scenes watch --sounds piano --notify
zacess-scenes follow                # how each command in this tmux session ended
```

While a scene runs `n` shows the next scene, `b` the one before, `a` turns the background sound on
or off, `Space` pauses and `q` quits. Follow mode needs a one-line hook in the shell:
`eval "$(zacess-scenes follow init zsh)"` (see [follow mode](docs/follow-mode.md)).

## How it works

Settings come from flags, environment variables and `scenes.toml`. The theme comes from the file the Zacess themes
share. With `watch` a scene follows a project's own check, such as `pytest` or `npm`. With `follow` it reacts to
the commands in your shell. The same scene can be drawn in the terminal or saved as an SVG still or JSON frames.

A scene never picks a colour of its own. It asks for a palette role (`text`, `muted`, `accent`,
`blue` and so on) and the renderer looks that role up in the active theme, so every colour keeps
the contrast floor whichever theme is on and whoever wrote the scene. A terminal colour below the
floor is fitted to it while keeping its own hue wherever it can.

## Documentation

| Page | Covers |
| --- | --- |
| [Using Zacess Scenes](docs/usage.md) | The commands, the keys, every flag and headless rendering |
| [Watch mode](docs/watch-mode.md) | The build monitor for any language: the command for each project, bacon for Rust, the status bar, choosing scenes, keys and notifications |
| [Follow mode](docs/follow-mode.md) | Every command in a shell as a result: the hook for zsh, bash, fish and PowerShell, channels and typos |
| [Sound sets](docs/sounds.md) | The eight sound sets, the events, the background sound and the sound settings |
| [Configuration](docs/configuration.md) | The `scenes.toml` file with a full example |
| [Themes](docs/themes.md) | How the theme is picked, the ten themes and colour depth |
| [Lua scenes](docs/lua.md) | Writing a scene of your own in Lua |
| [Snapshots](docs/snapshots.md) | SVG stills and JSON frames of any scene |
| [The scenes](docs/scenes.md) | Every scene in detail, with its colours and its tests |

## Scenes

65 scenes: the original ten and four more general scenes, 27 calm pass scenes and 24 slow fail
scenes that never flash. Each runs on its own and in the watch mode the pass scenes show while a
build passes and the fail scenes while it fails. Every still is Zacess Deep Contrast Dark at 80 by
24, six seconds in. Here are three of them.

| | | |
| --- | --- | --- |
| ![The sea scene: Fish of three sizes, bubbles, seaweed, a boat on the surface and an occasional whale, under a daylit sky in light themes](docs/images/scenes/sea.svg)<br>`sea` | ![The rain scene: Rain on a lamplit evening street with puddles, a walker under an umbrella and distant lightning, an overcast afternoon in light themes](docs/images/scenes/rain.svg)<br>`rain` | ![The snow scene: Flakes at three depths drifting over far hills and pines, settling into a bank along the bottom, by day in light themes](docs/images/scenes/snow.svg)<br>`snow` |

[See all 65 scenes](docs/scenes.md), each with its still and what changes under reduced motion.

## Sound sets

The watch mode plays a short tone for each change in a build, in one of eight sets. Every set plays
the same phrase for each event, so the meaning carries over; only the timbre differs.
[docs/sounds.md](docs/sounds.md) has the events and the settings.

| Set | Sounds like |
| --- | --- |
| `bells` (the default) | Soft bells with a little shimmer, the original tones |
| `marimba` | Warm wooden bars, short and round |
| `kalimba` | Plucked metal tines with a gentle ring |
| `pad` | A soft synth pad that swells in and fades out |
| `chip` | Gentle 8-bit square waves, rounded so they never buzz |
| `glass` | Slow glassy tones like a wet finger on a rim |
| `piano` | A soft grand piano, felt hammers and a warm low ring |
| `rain` | Water droplets over a quiet bed of rain |

## Install

| System | Shortest route |
| --- | --- |
| macOS and Linux | [Homebrew](#homebrew-macos-and-linux) |
| Windows | [winget](#winget-windows) |
| Anywhere with a Rust toolchain | [Cargo](#cargo-cratesio) |
| Anywhere else and any machine without a package manager | [A release archive](#a-release-archive) |

### Homebrew (macOS and Linux)

```sh
brew install zacesshq/tap/zacess-scenes
```

The formula installs the release binary for the machine (Apple silicon, Intel, Linux on x86-64 or
ARM64) after Homebrew has checked it against the checksum recorded in the formula. `brew upgrade
zacess-scenes` moves to a newer release.

### winget (Windows)

```powershell
winget install Zacess.Scenes
```

Each release is submitted to the [winget community repository](https://github.com/microsoft/winget-pkgs)
once its files are attached, so the newest version can take a day or two to reach winget. The
release archive below is current straight away.

### Cargo (crates.io)

```sh
cargo install --locked zacess-scenes
```

Rust 1.85 or later and a C compiler, since Lua 5.4 is built into the program. The dependencies are
crossterm, mlua with its own copy of Lua and signal-hook on Unix. The crate on
[crates.io](https://crates.io/crates/zacess-scenes) carries the code, the docs and the licence; the
gallery stills stay here.

### A release archive

Each [release](https://github.com/zacesshq/scenes/releases/latest) carries a built binary for:

| File | System |
| --- | --- |
| `zacess-scenes-<tag>-aarch64-apple-darwin.tar.gz` | macOS on Apple silicon |
| `zacess-scenes-<tag>-x86_64-apple-darwin.tar.gz` | macOS on Intel |
| `zacess-scenes-<tag>-x86_64-unknown-linux-musl.tar.gz` | Linux on x86-64, no shared libraries needed |
| `zacess-scenes-<tag>-aarch64-unknown-linux-musl.tar.gz` | Linux on ARM64, no shared libraries needed |
| `zacess-scenes-<tag>-x86_64-pc-windows-msvc.zip` | Windows on x86-64 |

Each archive has a `.sha256` file beside it. Download both into the same folder, check the sum,
unpack the archive and put `zacess-scenes` (or `zacess-scenes.exe`) somewhere on your `PATH`.

On macOS:

```sh
shasum -a 256 -c zacess-scenes-v1.1.1-aarch64-apple-darwin.tar.gz.sha256
tar -xzf zacess-scenes-v1.1.1-aarch64-apple-darwin.tar.gz
install -m 755 zacess-scenes-v1.1.1-aarch64-apple-darwin/zacess-scenes ~/.local/bin/
```

On Linux:

```sh
sha256sum -c zacess-scenes-v1.1.1-x86_64-unknown-linux-musl.tar.gz.sha256
tar -xzf zacess-scenes-v1.1.1-x86_64-unknown-linux-musl.tar.gz
install -m 755 zacess-scenes-v1.1.1-x86_64-unknown-linux-musl/zacess-scenes ~/.local/bin/
```

On Windows, in PowerShell, the two hashes printed must match:

```powershell
(Get-FileHash .\zacess-scenes-v1.1.1-x86_64-pc-windows-msvc.zip).Hash
Get-Content .\zacess-scenes-v1.1.1-x86_64-pc-windows-msvc.zip.sha256
Expand-Archive .\zacess-scenes-v1.1.1-x86_64-pc-windows-msvc.zip -DestinationPath .
```

### From a script

A setup script can keep a machine on the newest release without a package manager. The release
names follow one pattern, so the script asks GitHub for the latest tag, downloads the archive for
its own platform with the `.sha256` file and checks the sum before installing:

```sh
tag="$(curl -fsSL https://api.github.com/repos/zacesshq/scenes/releases/latest | sed -n 's/.*"tag_name": *"\(v[0-9.]*\)".*/\1/p')"
target=aarch64-apple-darwin   # or x86_64-apple-darwin, x86_64-unknown-linux-musl, aarch64-unknown-linux-musl
name="zacess-scenes-$tag-$target"
curl -fsSLO "https://github.com/zacesshq/scenes/releases/download/$tag/$name.tar.gz"
curl -fsSLO "https://github.com/zacesshq/scenes/releases/download/$tag/$name.tar.gz.sha256"
shasum -a 256 -c "$name.tar.gz.sha256"   # sha256sum -c on Linux
tar -xzf "$name.tar.gz"
install -m 755 "$name/zacess-scenes" ~/.local/bin/
```

`zacess-scenes --version` prints the installed version, so a script can skip the download when it
already matches the tag.

## Accessibility

Nothing flashes and reduced motion is honoured from `--reduced-motion`, `ZACESS_REDUCED_MOTION=1`
and the system setting on macOS, GNOME and Windows. Every tone has the same state on screen, sound
can be turned off or kept to waking hours and `--notify` sends each change of a build as a desktop
notification a screen reader announces. The full statement, with the measured limits, is in
[ACCESSIBILITY.md](ACCESSIBILITY.md).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). A new scene implements one trait and is checked by the same
tests as the rest.

## Licence

[MIT](LICENSE). The licence does not cover the Zacess name or mark; see [NOTICE.md](NOTICE.md).
