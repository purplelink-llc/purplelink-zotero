# Purplelink Citation Gap for Zotero

This Zotero plugin checks a manuscript for missing citations without leaving your library. Right-click an item with a PDF, choose **Check for citation gaps (Purplelink)**, and the report comes back as a note on that item: recent and related work the manuscript probably should cite, found with [Purplelink's Citation Gap](https://purplelink.llc/tools/citation-gap/?utm_source=github&utm_medium=referral&utm_campaign=hub-zotero-readme&utm_content=zotero-readme-github-261209) check. It is for researchers who keep their drafts and references in Zotero and want the check before submission.

Each check uses one Citation Gap token ($3, one manuscript per token, bought on purplelink.llc). The plugin itself is free and has no checkout.

## Install

Works with Zotero 7 through 10. Tested on macOS with Zotero 9.0.4 and 10.0.8 (see Testing notes); not yet tested on Windows or Linux.

1. Download `purplelink-citation-gap.xpi` from the [latest release](../../releases/latest).
2. In Zotero, open **Tools > Plugins**, click the gear button, choose **Install Plugin From File...**, and pick the `.xpi`.
3. Buy a scan on the [Citation Gap page](https://purplelink.llc/tools/citation-gap/?utm_source=github&utm_medium=referral&utm_campaign=hub-zotero-readme-buy&utm_content=zotero-readme-buy-github-261209), then paste the Citation Gap token from your purchase receipt email into the plugin's pane in Zotero's settings.

Zotero checks this repository's `update.json` for new versions, so later releases install on their own.

## Use

Right-click a library item that has a stored PDF attachment and choose **Check for citation gaps (Purplelink)**. The PDF is uploaded to Purplelink's backend (the same one the web page uses), and the report is attached as a child note when it is ready.

Related: [Paper Review](https://purplelink.llc/tools/paper-review/?utm_source=github&utm_medium=referral&utm_campaign=hub-zotero-readme-pr&utm_content=zotero-readme-pr-github-261209), a full pre-submission review of the same manuscript, from $14.

## How it works

- No new backend: this is a thin client over the same `/citation-gap/submit`
  and `/paper-review/status` endpoints the web upload flow at
  purplelink.llc/tools/citation-gap/ already uses (see
  `backend/app.py` in the main Purplelink repo).
- The token is a normal Citation Gap purchase token, pasted into the plugin's
  preferences pane. This plugin doesn't do checkout. Buy the token on the
  website first, same as any other Citation Gap customer.
- The PDF is read straight off disk (`IOUtils.read` on the attachment's
  file path) and uploaded as multipart form data, and nothing is sent
  anywhere except Purplelink's existing backend.
- On completion, the Markdown report is attached as a child note on the
  original item (currently as escaped plain text in a `<pre>` block, with no
  Markdown-to-HTML rendering yet, see Known limitations).

## Known limitations (v0.1)

- **No Markdown rendering.** The report note shows raw Markdown source in a
  `<pre>` block rather than rendered HTML. Fine to read, not pretty.
- **One PDF per item.** If an item has multiple PDF attachments, the first
  one found is used, with no picker.
- **No in-plugin purchase flow.** Users still buy their token on the
  website. An in-Zotero checkout is out of scope for v0.1.
- **Distribution.** Not yet submitted to
  [MohamedElashri/awesome-zotero](https://github.com/MohamedElashri/awesome-zotero)
  or any plugin directory. The source is public at
  [purplelink-llc/purplelink-zotero](https://github.com/purplelink-llc/purplelink-zotero),
  and the `.xpi` ships on its GitHub releases page, with `update.json`
  for Zotero's own update check. See
  `docs/zotero-plugin-and-directory-scoping.md` in the main repo.

## Testing notes

**v0.1.1: installs and runs on Zotero 10.0.8 (tested 2026-11-09, see below).
First end-to-end tested against a real Zotero 9.0.4 install and the live
production backend.** Verified: menu item registers, missing-token guard,
PDF read off disk, upload to `/citation-gap/submit`, polling
`/paper-review/status`, and the result note attaching correctly to the
library item. Two real bugs were found and fixed by this pass (not caught by
type-checking or `npm run build` alone):

- `manifest.json` capped `strict_max_version` at `8.*`, which Zotero 9
  flagged as incompatible. Now `9.*`.
- `FormData` isn't a global in Zotero's privileged main-window scope (unlike
  `fetch`/`Blob`, which are), fixed by pulling the constructor off the
  browser window via `ztoolkit.getGlobal("FormData")`.

### Zotero 10 test (2026-11-09)

`strict_max_version` was `9.*`, so Zotero 10 would have refused the plugin.
Now `10.*`. Tested against Zotero 10.0.8 (the current release; Zotero 10
shipped in August 2026) on macOS, in a separate copy with its own profile
and empty library, run headless by a throwaway test add-on that drives the
plugin's real menu command. All checks passed:

- The add-on manager installs it as active and compatible, `onStartup`
  finishes, the item context menu entry ("Check for citation gaps
  (Purplelink)") and the settings pane both register.
- Missing-token guard: shows its message and sends no request.
- Live backend: a real multipart upload of a stored PDF reached
  `/citation-gap/submit`; the old test token is expired, so the backend
  answered 404 `unknown_token` and the plugin showed "Purplelink rejected the
  upload: unknown_token" without attaching a note.
- Success path, with the two backend URLs redirected to a local stand-in
  (no unused token was available, and none was minted on production): the
  upload arrived as multipart with the `token` field and a `file` part named
  `manuscript.pdf` holding the whole PDF; the plugin polled
  `/paper-review/status` until `done`, attached the result as a child note
  with the Markdown escaped inside `<pre>`, and showed the success message.

Not covered: a full paid scan against production on Zotero 10 (needs a
fresh Citation Gap token).

Zotero 10 runs on Firefox 140, which removed `ChromeUtils.import()`. The
bundled `zotero-plugin-toolkit` (5.1.0-beta.13) still calls it, and works
only because Zotero 10 shims it for plugins with a warning (31 warnings per
start). Zotero marks that shim as provisional, so moving to toolkit 6.x is
the next compatibility step.

Still open before wider distribution:

1. Only tested on macOS with one manuscript PDF. The backend correctly
   reported it couldn't extract a reference list from that specific PDF
   (a real, honestly-reported edge case, not a plugin bug), so a PDF with a
   normal machine-readable bibliography hasn't been exercised yet.
2. Not tested on Windows/Linux, or against a linked (not stored) PDF
   attachment.
3. No real users yet: this has only been run by the developer.

## Development

Built on the official
[Zotero Plugin Template](https://github.com/windingwind/zotero-plugin-template)
(TypeScript, esbuild, [`zotero-plugin-toolkit`](https://github.com/windingwind/zotero-plugin-toolkit)).

```bash
npm install
npm run build   # -> .scaffold/build/purplelink-citation-gap.xpi
npm run start   # launches a real Zotero profile with the plugin hot-loaded, if Zotero is installed locally
```

See `zotero-plugin.config.ts` for build config and `.env.example` for the
`start`/`serve` environment variables (Zotero binary path, profile, etc.).

## License

AGPL-3.0-or-later (inherited from the upstream template).
