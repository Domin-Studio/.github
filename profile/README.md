<h1 align="center">Domin Studio</h1>

<p align="center"><b>Fast, native desktop software for Windows, written in Rust.</b></p>

<p align="center">
  <a href="https://github.com/Domin-Studio/Ember-Player">Ember Player</a> ·
  <a href="https://github.com/Domin-Studio/EmberGrab">EmberGrab</a> ·
  <a href="https://github.com/Domin-Studio/DominLauncher">DominLauncher</a> ·
  <a href="https://github.com/Domin-Studio/Ember-Code">Ember Code</a>
</p>

---

We make desktop apps that start quickly, stay light on memory and respect your privacy. Everything lives on GitHub: source code, roadmaps, documentation and, once they ship, downloads.

## Projects

| Project | What it is | Status | Licence |
|---|---|---|---|
| **[Ember Player](https://github.com/Domin-Studio/Ember-Player)** | A media player built on libmpv and Direct3D 11, with automatic audio and subtitle language selection | Early development. Plays video with hardware decoding (tested on Windows 11). Build from source | GPL-3.0-or-later |
| **[EmberGrab](https://github.com/Domin-Studio/EmberGrab)** | A video and audio downloader that tells you before it starts whether a format needs re-encoding | Early development (0.1.0, unreleased). Build from source | MIT or Apache-2.0 |
| **[DominLauncher](https://github.com/Domin-Studio/DominLauncher)** | One app to install, launch, update, repair and uninstall Domin Studio software, with signed and verified releases | Early development. Most features work; first signed release pending | Proprietary |
| **[Ember Code](https://github.com/Domin-Studio/Ember-Code)** | A native code editor with a sandboxed plugin system | Pre-alpha. Work happens in open pull requests | MIT or Apache-2.0 |
| **[Ember Code Plugins](https://github.com/Domin-Studio/Ember-Code-Plugins)** | Ember Code's official plugin catalogue, registry index and manifest schema | Pre-alpha. Work happens in open pull requests | MIT or Apache-2.0 |

**Nothing has a release yet.** To hear when the first builds ship, open a repository and choose **Watch → Custom → Releases**.

## How we build

- **Native.** Rust apps that use the platform directly instead of bundling a browser engine.
- **Private.** No telemetry, no ads, no accounts. Settings and history stay on your computer.
- **GitHub is home.** Downloads will be GitHub Releases, so there's no separate download site to trust. DominLauncher checks the signature and SHA-256 hash of every package before installing it.
- **Tested, not just claimed.** We say plainly what has been verified and what hasn't. Performance figures are published with the hardware and method used to measure them, such as Ember Player's [measurements](https://github.com/Domin-Studio/Ember-Player/blob/main/docs/MEASUREMENTS.md).

## Get involved

- **Found a bug or have an idea?** Open an issue in that project's repository.
- **Want to contribute?** Pull requests are welcome. Start with the project's README. Ember Player and EmberGrab also have `BUILDING.md` and `DEVELOPMENT.md` explaining how to build and test.
- **Security issue?** Please don't post the details publicly. For Ember Code and Ember Code Plugins, report it privately from the repository's **Security** tab (**Report a vulnerability**). For other projects, open an issue asking for a private contact, without including any details of the problem.
