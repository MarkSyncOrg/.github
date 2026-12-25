<h1 align="center">MarkSync</h1>

<p align="center">
  <strong>Encrypted, anonymous bookmark sync across browsers.</strong><br>
  The actively maintained fork of xBrowserSync, and fully compatible with it.
</p>

<p align="center">
  <a href="https://marksync.org">marksync.org</a> ·
  <a href="https://app.marksync.org">Web app</a> ·
  <a href="https://github.com/MarkSyncOrg/app-next/releases">Releases</a> ·
  <a href="https://github.com/MarkSyncOrg/app-next/issues">Issues</a>
</p>

---

One set of bookmarks across different browsers: Chrome at work, Firefox at home,
Safari on your phone. MarkSync keeps them in sync, encrypted on your device before
they ever leave it. No account, no tracking, no ads.

- **Encrypted**: data is encrypted and decrypted on your device with your password.
  The sync service only ever stores a blob it cannot open.
- **Anonymous**: no sign-up, no email, no personal data. You get an anonymous sync ID.
- **Free**: GPL-3.0, no premium tier, run by volunteers.
- **Self-hostable**: run your own sync service, or use a public one.

## Why a fork

xBrowserSync is no longer actively maintained: its clients are built on an
AngularJS stack that has been end-of-life for years, and the extension still
targets Manifest V2, which Chrome and Firefox are phasing out.

MarkSync is a ground-up rewrite that reimplements the same features on a modern
stack (TypeScript, [WXT](https://wxt.dev), no UI framework) and is Manifest V3
native, so there is no deprecation cliff ahead. Everything the original did is on
the table: descriptions, tags, search, backup and restore, and a PWA that covers
iOS and Android, where extensions cannot reach.

Nothing changes on the wire: the encryption format and the API stay exactly as they
are, so MarkSync and xBrowserSync clients keep sharing the same syncs and services.

## Projects

| Repo | What it is |
| --- | --- |
| [`app-next`](https://github.com/MarkSyncOrg/app-next) | Web extension for Chrome and Firefox. Manifest V3, WXT + TypeScript, no UI framework. Syncs your browser's native bookmarks. |
| [`pwa`](https://github.com/MarkSyncOrg/pwa) | Installable, offline-capable PWA for iOS and Android. Keeps bookmarks in its own IndexedDB store, so it works where no host bookmark API exists. |
| [`core`](https://github.com/MarkSyncOrg/core) | Platform-agnostic crypto, API client, bookmark model and sync engine shared by the extension and the PWA. |
| [`marksync-server`](https://github.com/MarkSyncOrg/marksync-server) | Sync server in Rust, with SQLite or MongoDB storage. Works with MarkSync and xBrowserSync clients. |

The server implements the xBrowserSync API, so existing
[xBrowserSync servers](https://github.com/xbrowsersync/api-docker) work too.

## Status

Pre-release. The extension syncs end to end (setup, encryption, full-tree sync with
three-way merge, backup and restore); the PWA is a working prototype. Expect rough
edges, and back up your bookmarks.

## Coming from xBrowserSync?

There is nothing to migrate. Install MarkSync, enter your existing sync ID and
password, and your bookmarks, folders, descriptions and tags are all right there.
Existing xBrowserSync services keep working as they are.

The encryption format and API surface are fixed by the xBrowserSync ecosystem
(PBKDF2-SHA256, AES-GCM, LZUTF8) and will not change without a migration plan.

## Get involved

- **Code**: pick an [issue](https://github.com/MarkSyncOrg/app-next/issues) and open a pull request.
- **Host**: run a public sync service so syncing stays free for everyone.
- **Report**: found a bug or want a feature? [Open an issue](https://github.com/MarkSyncOrg/app-next/issues).

## License

GPL-3.0-only, following upstream xBrowserSync.
