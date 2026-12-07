<h1 align="center">Domin Studio</h1>

<p align="center">
  <strong>Fast, native, free software for Windows, built in Rust.</strong><br>
  No accounts, no subscriptions, no telemetry, no ads.
</p>

<p align="center">
  <a href="#our-software">Software</a> ·
  <a href="#plugins-and-marketplaces">Plugins</a> ·
  <a href="#how-we-build">How we build</a> ·
  <a href="#get-involved">Get involved</a>
</p>

---

## Our software

<table>
  <tr>
    <td width="96" align="center" valign="top">
      <a href="https://github.com/Domin-Studio/Ember-Code"><img src="https://raw.githubusercontent.com/Domin-Studio/Ember-Code/main/assets/brand/ember-icon.svg" width="64" alt="Ember Code logo"></a>
    </td>
    <td valign="top">
      <h3><a href="https://github.com/Domin-Studio/Ember-Code">Ember Code</a></h3>
      A native code editor: one small program instead of a browser engine. Language servers, Git, an integrated
      terminal, a debugger, a Claude chat panel, and a sandboxed WebAssembly plugin system where every plugin
      shows its permissions before it runs.<br>
      <sub><b>Status:</b> pre-alpha, no release yet. Build from source.</sub>
    </td>
  </tr>
  <tr>
    <td width="96" align="center" valign="top">
      <a href="https://github.com/Domin-Studio/EmberGrab"><img src="https://raw.githubusercontent.com/Domin-Studio/EmberGrab/main/assets/brand/embergrab-icon.svg" width="64" alt="EmberGrab logo"></a>
    </td>
    <td valign="top">
      <h3><a href="https://github.com/Domin-Studio/EmberGrab">EmberGrab</a></h3>
      A desktop downloader for video and audio. Paste a link, pick the format and quality, download. It shows
      what you'll get before it starts and copies streams without re-encoding whenever it can. Includes a queue,
      pause and resume, playlists and subtitles.<br>
      <sub><b>Status:</b> <a href="https://github.com/Domin-Studio/EmberGrab/releases">v0.1.0 released</a>: installer or portable ZIP.</sub>
    </td>
  </tr>
  <tr>
    <td width="96" align="center" valign="top">💡</td>
    <td valign="top">
      <h3><a href="https://github.com/Domin-Studio/EmberSync">EmberSync</a></h3>
      One lightweight app for your PC's RGB lighting and peripherals, across manufacturers. Synchronised effects,
      DPI and battery for supported devices, and a background service using about 14 MB of memory.<br>
      <sub><b>Status:</b> early development (v0.1), no release yet.</sub>
    </td>
  </tr>
</table>

## Plugins and marketplaces

Both marketplaces live entirely on GitHub: no store server and no account. You submit by pull request, CI checks it,
and every download is verified by its SHA-256 checksum.

| Repository | What's in it |
|---|---|
| [Ember-Code-Plugins](https://github.com/Domin-Studio/Ember-Code-Plugins) | The official Ember Code plugin catalogue: plugin sources (ESLint, Prettier, Python, Rust & Cargo, Discord Presence, Claude Code and more), the registry index and the manifest schema. |
| [EmberSync-Marketplace](https://github.com/Domin-Studio/EmberSync-Marketplace) | Community plugins and themes for EmberSync, with guides for making and submitting your own. |

## How we build

- **Native and light.** Rust, no Electron. Memory use and start-up time are measured and published, not guessed.
- **Private.** No telemetry and no accounts. Ember Code keeps API keys in the system's credential store.
- **Sandboxed plugins.** Plugins for Ember Code and EmberSync run as WebAssembly, with only the permissions you grant.
- **Honest docs.** Each README says what works today and what's still to come.
- **Open source.** Apache-2.0 and/or MIT; see each repository for its licence.

## Get involved

- ⭐ Star a project to follow it.
- 🐛 Report bugs and ideas in a repository's **Issues**.
- 🔧 Pull requests are welcome. Start with the repository's `CONTRIBUTING.md` where there is one.
- 🧩 Make a plugin for [Ember Code](https://github.com/Domin-Studio/Ember-Code-Plugins) or a plugin or theme for [EmberSync](https://github.com/Domin-Studio/EmberSync-Marketplace).
- 🔒 Report security issues privately, never in a public issue: use the repository's **Security** tab where private reporting is enabled.

---

<p align="center">
  <sub>Also from Domin Studio: <b>IVDevs</b>, a community and resource hub for Grand Theft Auto IV.</sub><br>
  <strong>Domin Studio</strong> · Independent by nature. Built with purpose.
</p>
