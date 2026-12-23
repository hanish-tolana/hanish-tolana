<p align="center">
  <a href="https://hanish-tolana.github.io/"><img src="banner.png" alt="Small apps that respect you: Drawgate, Covenara, Photonym, Heliogram, Cadentia and Hushpoint. Free, open source and on-device." width="100%"></a>
</p>

<p align="center"><a href="https://hanish-tolana.github.io/"><b>See all six apps and find the one you need: hanish-tolana.github.io</b></a></p>

I build small, free tools that do one job well and keep your data on your own device. No accounts, no servers, no analytics. Everything is MIT licensed, runs offline, and ships for Windows and Mac from a public build pipeline you can read.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://hanish-tolana.github.io/usb-port-blocker/"><img src="https://raw.githubusercontent.com/hanish-tolana/usb-port-blocker/main/docs/preview.gif" alt="Drawgate preview: a USB drive is plugged in and Drawgate asks for the password before it opens" width="100%"></a>
</td>
<td width="50%" valign="middle">
<h3>Drawgate – USB Port Blocker &amp; Data Leak Prevention</h3>
<b>USB blocker and data leak prevention (DLP) for Windows and Mac.</b> USB drives, card readers and phones stay blocked until one shared password is typed, in full or read-only, for a set time or until removed. Wi-Fi, Ethernet, Bluetooth, AirDrop and Nearby Sharing lock the same way, on a schedule if you like, and every event goes into an exportable log.<br><br>
<sub>Privileged service (scheduled task / LaunchDaemon) + Electron tray app over a named pipe · Windows device-installation policy and <code>pnputil</code> · Swift helper on DiskArbitration for the Mac · scrypt password hash · password-gated uninstall</sub><br><br>
<a href="https://hanish-tolana.github.io/usb-port-blocker/"><b>Website</b></a> ·
<a href="https://github.com/hanish-tolana/usb-port-blocker/releases/latest">Download</a> ·
<a href="https://github.com/hanish-tolana/usb-port-blocker">Code</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://hanish-tolana.github.io/grc-compliance-tracker/"><img src="https://raw.githubusercontent.com/hanish-tolana/grc-compliance-tracker/main/docs/preview.gif" alt="Covenara preview: one control counts toward four frameworks, then a risk moves down the heat map" width="100%"></a>
<h3>Covenara – GRC Compliance Tracker</h3>
<b>GRC compliance tracker.</b> Every compliance in one place: 46 frameworks, laws and marks to pick and choose from, including SOC 2, ISO 27001 and twelve more ISO standards, PCI DSS, NIST CSF 2.0 and SP 800-171, GDPR, HIPAA, TPN / MPA, CIS Controls, CSA CCM, NIS2, DORA, the EU AI Act, Singapore's bizSAFE, Cyber Essentials and PDPA, India's DPDP Act and CERT-In directions. Mark each one <i>We have it</i> (with the certificate's expiry and issuer) or <i>Working toward it</i>, do a control once and it counts everywhere, score risks on a 5×5 heat map, export audit-ready spreadsheets.<br>
<sub>2,732 requirements in the built-in catalogs · 28 starter controls mapped across all 46 · renewals flagged 90 days ahead · local storage only</sub><br><br>
<a href="https://hanish-tolana.github.io/grc-compliance-tracker/"><b>Open the app</b></a> ·
<a href="https://github.com/hanish-tolana/grc-compliance-tracker/releases/latest">Download</a> ·
<a href="https://github.com/hanish-tolana/grc-compliance-tracker">Code</a>
</td>
<td width="50%" valign="top">
<a href="https://hanish-tolana.github.io/photo-metadata-remover/"><img src="https://raw.githubusercontent.com/hanish-tolana/photo-metadata-remover/main/docs/preview.gif" alt="Photonym preview: hidden tags float over a photo and are removed, then a batch is resized, shrunk and renamed" width="100%"></a>
<h3>Photonym – EXIF Remover &amp; Image Resizer</h3>
<b>EXIF remover, image resizer, compressor and bulk renamer.</b> Shows the hidden location, names and camera details inside your photos and removes them without touching a single pixel, then resizes, shrinks and renames the whole batch. One-tap presets for email, websites and “under 100 KB” forms.<br>
<sub>Own EXIF, XMP and IPTC parser · byte-exact rewrite of JPEG, PNG, WebP and GIF, no re-encoding · HEIC, AVIF, TIFF and BMP re-saved clean · resize by percent, longest side or box · size limit with best-fit quality · JPEG, WebP and PNG output · pattern rename · batch and drag-and-drop</sub><br><br>
<a href="https://hanish-tolana.github.io/photo-metadata-remover/"><b>Open the app</b></a> ·
<a href="https://github.com/hanish-tolana/photo-metadata-remover/releases/latest">Download</a> ·
<a href="https://github.com/hanish-tolana/photo-metadata-remover">Code</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://hanish-tolana.github.io/qr-file-transfer/"><img src="https://raw.githubusercontent.com/hanish-tolana/qr-file-transfer/main/docs/preview.gif" alt="Heliogram preview: a file travels from a laptop to a phone as QR codes" width="100%"></a>
<h3>Heliogram – QR File Transfer &amp; QR Code Generator</h3>
<b>Offline file transfer by QR code, and a free QR code generator.</b> Sends text and files between your phone and computer with animated QR codes: no cable, no internet, no account. Also makes ordinary QR codes for Wi-Fi, links, contacts and events that never expire, and reads one from a screenshot.<br>
<sub>Binary QR frames with a session id and index, reassembled in any order from camera frames decoded in a Web Worker · integrity check on arrival · end-to-end round-trip tests for every code size</sub><br><br>
<a href="https://hanish-tolana.github.io/qr-file-transfer/"><b>Open the app</b></a> ·
<a href="https://github.com/hanish-tolana/qr-file-transfer/releases/latest">Download</a> ·
<a href="https://github.com/hanish-tolana/qr-file-transfer">Code</a>
</td>
<td width="50%" valign="top">
<a href="https://hanish-tolana.github.io/subscription-tracker/"><img src="https://raw.githubusercontent.com/hanish-tolana/subscription-tracker/main/docs/preview.gif" alt="Cadentia preview: countdown rings, a 12-month timeline and the money view" width="100%"></a>
<h3>Cadentia – Subscription &amp; Expiry Reminder</h3>
<b>Subscription tracker and expiry date reminder.</b> Keeps track of passports, insurance, warranties and subscriptions, shows what they all cost, finds subscriptions in a bank statement and locks the documents that go with them.<br>
<sub>Countdown rings and a 12-month timeline · money view with price history and savings · on-device CSV statement import · AES-256 encrypted attachments · ICS export to any calendar · works offline as a PWA</sub><br><br>
<a href="https://hanish-tolana.github.io/subscription-tracker/"><b>Open the app</b></a> ·
<a href="https://github.com/hanish-tolana/subscription-tracker/releases/latest">Download</a> ·
<a href="https://github.com/hanish-tolana/subscription-tracker">Code</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://hanish-tolana.github.io/env-secret-scanner/"><img src="https://raw.githubusercontent.com/hanish-tolana/env-secret-scanner/main/docs/preview.gif" alt="Hushpoint preview: a commit with a leaked key is blocked" width="100%"></a>
<h3>Hushpoint – .env Checker &amp; Secret Scanner</h3>
<b>.env checker and secret scanner.</b> For developers: keeps <code>.env</code> in sync with <code>.env.example</code> and stops API keys from being committed. The website adds free private text tools: compare texts, format JSON, make passwords and more.<br>
<sub>Zero-dependency CLI and git pre-commit hook · 19 detection rules with entropy checks · standalone binaries built with Bun · the same code runs in the browser playground</sub><br><br>
<a href="https://hanish-tolana.github.io/env-secret-scanner/"><b>Try it in the browser</b></a> ·
<a href="https://github.com/hanish-tolana/env-secret-scanner/releases/latest">Download</a> ·
<a href="https://github.com/hanish-tolana/env-secret-scanner">Code</a>
</td>
<td width="50%" valign="top">
<h3>What's next</h3>
<ul>
<li><b>Covenara:</b> evidence packs you can hand to an auditor, and official crosswalks between frameworks where the publishers allow it.</li>
<li><b>Cadentia:</b> a heads-up before a renewal whose price went up, PDF statements alongside CSV, and sharing a list between your own devices without a server.</li>
<li><b>Drawgate:</b> notarized Mac builds and a quiet mode for kiosks.</li>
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
| **Desktop** | Electron 45 with context isolation and the sandbox on, and every permission request denied by default. Packaged with electron-builder as an NSIS installer and a universal DMG. Drawgate adds a privileged background service and talks to it over a named pipe or Unix socket. |
| **Builds** | GitHub Actions: `windows-latest` and `macos-26-intel` build the installers on every `v*` tag and attach them to a release; Pages deploys the site on every push to `main`. Builds are reproducible from the public source. |
| **Tests** | `node:test` suites run in CI before every deploy and release: parsers, catalogs, state logic, IPC over real sockets, and scripted drivers for the privileged parts. Before a release every page is also opened in a real browser at desktop and phone width, in light and dark, and checked against WCAG AA. |
| **Quick actions** | Ctrl+K (⌘K on a Mac) opens a menu in every app that finds any action, item or setting. |
| **Films** | Each explainer is drawn in code with the app's real interface, narrated by a free on-device voice, and has subtitles. |
| **Privacy** | No network calls except loading the app's own files. No accounts, no analytics, no crash reporting. The privacy section of each README says exactly where data is stored. |
| **Signing** | The installers are not code-signed, so Windows SmartScreen and macOS Gatekeeper warn once; the READMEs explain the two clicks. The source is public, so you can also build them yourself. |

## Principles

1. **One job, done well.** Each tool solves one problem completely rather than ten problems halfway.
2. **Your device, your data.** If a feature would need a server, it is redesigned until it does not.
3. **Honest limits.** Every README has a section on what the app cannot do.
4. **Readable code.** Small files, no magic, and comments that explain the why.

All six are MIT licensed. Pull requests are welcome.
