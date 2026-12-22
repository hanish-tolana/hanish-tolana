<p align="center">
  <img src="banner.png" alt="Small apps that respect you: Portlock, Trustboard, Pixel Hush, QR Beam, Renewly and envkeeper. Free, open source and on-device." width="100%">
</p>

I build small, free tools that do one job well and keep your data on your own device. No accounts, no servers, no analytics. Everything is MIT licensed, runs offline, and ships for Windows and Mac from a public build pipeline you can read.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://hanish-tolana.github.io/portlock/"><img src="https://raw.githubusercontent.com/hanish-tolana/portlock/main/docs/preview.gif" alt="Portlock preview: a USB drive is plugged in and Portlock asks for the password before it opens" width="100%"></a>
</td>
<td width="50%" valign="middle">
<h3>Portlock – USB Blocker &amp; Data Leak Prevention <sup><code>new</code></sup></h3>
<b>USB blocker and data leak prevention (DLP) for Windows and Mac.</b> USB drives, card readers and phones stay blocked until one shared password is typed, in full or read-only, for a set time or until removed. Wi-Fi, Ethernet, Bluetooth, AirDrop and Nearby Sharing lock the same way, on a schedule if you like, and every event goes into an exportable log.<br><br>
<sub>Privileged service (scheduled task / LaunchDaemon) + Electron tray app over a named pipe · Windows device-installation policy and <code>pnputil</code> · Swift helper on DiskArbitration for the Mac · scrypt password hash · password-gated uninstall</sub><br><br>
<a href="https://hanish-tolana.github.io/portlock/"><b>Website</b></a> ·
<a href="https://github.com/hanish-tolana/portlock/releases/latest">Download</a> ·
<a href="https://github.com/hanish-tolana/portlock">Code</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://hanish-tolana.github.io/trustboard/"><img src="https://raw.githubusercontent.com/hanish-tolana/trustboard/main/docs/preview.gif" alt="Trustboard preview: one control counts toward four frameworks, then a risk moves down the heat map" width="100%"></a>
<h3>Trustboard – GRC Compliance Tracker</h3>
<b>GRC compliance tracker.</b> Every compliance in one place: 46 frameworks, laws and marks to pick and choose from, including SOC 2, ISO 27001 and twelve more ISO standards, PCI DSS, NIST CSF 2.0 and SP 800-171, GDPR, HIPAA, TPN / MPA, CIS Controls, CSA CCM, NIS2, DORA, the EU AI Act, Singapore's bizSAFE, Cyber Essentials and PDPA, India's DPDP Act and CERT-In directions. Mark each one <i>We have it</i> (with the certificate's expiry and issuer) or <i>Working toward it</i>, do a control once and it counts everywhere, score risks on a 5×5 heat map, export audit-ready spreadsheets.<br>
<sub>2,732 requirements in the built-in catalogs · 28 starter controls mapped across all 46 · renewals flagged 90 days ahead · local storage only</sub><br><br>
<a href="https://hanish-tolana.github.io/trustboard/"><b>Open the app</b></a> ·
<a href="https://github.com/hanish-tolana/trustboard/releases/latest">Download</a> ·
<a href="https://github.com/hanish-tolana/trustboard">Code</a>
</td>
<td width="50%" valign="top">
<a href="https://hanish-tolana.github.io/pixelhush/"><img src="https://raw.githubusercontent.com/hanish-tolana/pixelhush/main/docs/preview.gif" alt="Pixel Hush preview: hidden tags float over a photo and are removed, then a batch is resized, shrunk and renamed" width="100%"></a>
<h3>Pixel Hush – EXIF Remover &amp; Image Resizer</h3>
<b>EXIF remover, image resizer, compressor and bulk renamer.</b> Shows the hidden location, names and camera details inside your photos and removes them without touching a single pixel, then resizes, shrinks and renames the whole batch.<br>
<sub>Own EXIF, XMP and IPTC parser · byte-exact rewrite of JPEG, PNG, WebP and GIF, no re-encoding · HEIC, AVIF, TIFF and BMP re-saved clean · resize by percent, longest side or box · size limit with best-fit quality · JPEG, WebP and PNG output · pattern rename · batch and drag-and-drop</sub><br><br>
<a href="https://hanish-tolana.github.io/pixelhush/"><b>Open the app</b></a> ·
<a href="https://github.com/hanish-tolana/pixelhush/releases/latest">Download</a> ·
<a href="https://github.com/hanish-tolana/pixelhush">Code</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://hanish-tolana.github.io/qrbeam/"><img src="https://raw.githubusercontent.com/hanish-tolana/qrbeam/main/docs/preview.gif" alt="QR Beam preview: a file travels from a laptop to a phone as QR codes" width="100%"></a>
<h3>QR Beam – Offline QR File Transfer</h3>
<b>Offline file transfer by QR code.</b> Sends text and files between your phone and computer with animated QR codes. No cable, no internet, no account.<br>
<sub>Binary QR frames with a session id and index, reassembled in any order from camera frames decoded in a Web Worker · integrity check on arrival · end-to-end round-trip tests for every code size</sub><br><br>
<a href="https://hanish-tolana.github.io/qrbeam/"><b>Open the app</b></a> ·
<a href="https://github.com/hanish-tolana/qrbeam/releases/latest">Download</a> ·
<a href="https://github.com/hanish-tolana/qrbeam">Code</a>
</td>
<td width="50%" valign="top">
<a href="https://hanish-tolana.github.io/renewly/"><img src="https://raw.githubusercontent.com/hanish-tolana/renewly/main/docs/preview.gif" alt="Renewly preview: countdown rings, a 12-month timeline and the money view" width="100%"></a>
<h3>Renewly – Subscription &amp; Expiry Reminder</h3>
<b>Subscription tracker and expiry date reminder.</b> Keeps track of passports, insurance, warranties and subscriptions, shows what they all cost, finds subscriptions in a bank statement and locks the documents that go with them.<br>
<sub>Countdown rings and a 12-month timeline · money view with price history and savings · on-device CSV statement import · AES-256 encrypted attachments · ICS export to any calendar · works offline as a PWA</sub><br><br>
<a href="https://hanish-tolana.github.io/renewly/"><b>Open the app</b></a> ·
<a href="https://github.com/hanish-tolana/renewly/releases/latest">Download</a> ·
<a href="https://github.com/hanish-tolana/renewly">Code</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://hanish-tolana.github.io/envkeeper/"><img src="https://raw.githubusercontent.com/hanish-tolana/envkeeper/main/docs/preview.gif" alt="envkeeper preview: a commit with a leaked key is blocked" width="100%"></a>
<h3>envkeeper – .env Checker &amp; Secret Scanner</h3>
<b>.env checker and secret scanner.</b> For developers: keeps <code>.env</code> in sync with <code>.env.example</code> and stops API keys from being committed.<br>
<sub>Zero-dependency CLI and git pre-commit hook · nearly 40 secret patterns plus entropy checks · standalone binaries built with Bun · the same code runs in the browser playground</sub><br><br>
<a href="https://hanish-tolana.github.io/envkeeper/"><b>Try it in the browser</b></a> ·
<a href="https://github.com/hanish-tolana/envkeeper/releases/latest">Download</a> ·
<a href="https://github.com/hanish-tolana/envkeeper">Code</a>
</td>
<td width="50%" valign="top">
<h3>What's next</h3>
<ul>
<li><b>Trustboard:</b> evidence packs you can hand to an auditor, and official crosswalks between frameworks where the publishers allow it.</li>
<li><b>Renewly:</b> a heads-up before a renewal whose price went up, PDF statements alongside CSV, and sharing a list between your own devices without a server.</li>
<li><b>Portlock:</b> notarized Mac builds and a quiet mode for kiosks.</li>
</ul>
Ideas and bug reports are welcome in each repo's Issues tab.
</td>
</tr>
</table>

## Under the hood

Every app is built the same way, so what you learn from one repo applies to all of them.

| | |
| --- | --- |
| **Front end** | Plain HTML, CSS and ES modules. No framework, no bundler, no runtime dependencies. A strict Content Security Policy (`default-src 'self'`, no inline styles or scripts) is enforced in every page. |
| **Design system** | One shared Liquid Glass kit (`glass.css` + `fx.js`): refraction through an SVG displacement filter on `backdrop-filter`, spring-based segmented controls and switches, light and dark mode, *Reduce motion* respected, keyboard and screen-reader friendly. |
| **Offline** | The web apps are installable PWAs with a service worker that caches everything on first visit; all data lives in your browser's local storage on your device. |
| **Desktop** | Electron 45 with context isolation and the sandbox on, and every permission request denied by default. Packaged with electron-builder as an NSIS installer and a universal DMG. Portlock adds a privileged background service and talks to it over a named pipe or Unix socket. |
| **Builds** | GitHub Actions: `windows-latest` and `macos-15-intel` build the installers on every `v*` tag and attach them to a release; Pages deploys the site on every push to `main`. Builds are reproducible from the public source. |
| **Tests** | `node:test` suites run in CI before every deploy and release: parsers, catalogs, state logic, IPC over real sockets, and scripted drivers for the privileged parts. |
| **Privacy** | No network calls except loading the app's own files. No accounts, no analytics, no crash reporting. The privacy section of each README says exactly where data is stored. |
| **Signing** | The installers are not code-signed, so Windows SmartScreen and macOS Gatekeeper warn once; the READMEs explain the two clicks. The source is public, so you can also build them yourself. |

## Principles

1. **One job, done well.** Each tool solves one problem completely rather than ten problems halfway.
2. **Your device, your data.** If a feature would need a server, it is redesigned until it does not.
3. **Honest limits.** Every README has a section on what the app cannot do.
4. **Readable code.** Small files, no magic, and comments that explain the why.

All six are MIT licensed. Pull requests are welcome.
