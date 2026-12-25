# Changelog

All notable changes to instancepage-v2 are documented here.

Since v26.10.23 this project uses [Date Versioning](https://datevers.ing) (`YY.MM.DD`, the UTC release date, with `-1`, `-2`… for later releases the same day); earlier releases used Semantic Versioning.

## v26.12.25-1

### Added

- **`tests/sitemap.sh`**, which CI runs. It checks that `sitemap.xml` and the `/sitemap/` page list exactly the pages in `scripts/build-sitemap.py`, that every page's footer links "Boring Legal Stuff" and "Sitemap", that `robots.txt` allows all crawlers and names the sitemap, and that no live page says noindex. It also checks the local dev server keeps itself out of search results

### Fixed

- **"Boring Legal Stuff" and "Sitemap" in every footer.** Only the home page linked them; the changelog, the legal pages and the sitemap page now do too
- **The local dev server stays out of search results.** Every response now says `noindex, nofollow` (an `X-Robots-Tag` header and a robots meta tag in each page), and its `/robots.txt` allows crawling without naming the sitemap. The live site is unchanged. It also redirects `/sitemap` to `/sitemap/`, as GitHub Pages does

## v26.12.25

### Added

- **Checking in Safari's engine (WebKit)** in `CONTRIBUTING.md`: how to open the dev server in GNOME Web, a Safari-like browser on the same engine, under WSL on Windows

### Fixed

- **`dev-server.sh` under WSL.** It took the Windows `php74` from the Windows PATH, which can't serve a Linux folder, so every page failed. Under WSL it now skips Windows programs and uses Ubuntu's own PHP
- **Shell scripts keep LF line endings** in every checkout (a new `.gitattributes`), so `dev-server.sh` and `commit.sh` also run under WSL or Linux from a Windows checkout. A Windows checkout could turn them to CRLF, and bash then refuses to start them

## v26.11.15-1

### Added

- **A `staging` branch.** Changes now go `test` → `staging` → `main`, each through a pull request. `commit.sh` and `commit.bat` refuse to run on `staging` as well as `main`, and after tagging they print the push and both `gh pr create` commands. CI also runs on pushes to `staging`. `CONTRIBUTING.md` has a new "Branches and going live" section, and the README's Versioning section describes the flow

## v26.11.15

### Added

- **`--lan`** for `dev-server.sh` and `dev-server.bat`: the local server listens on every interface (`0.0.0.0`) instead of only `127.0.0.1`, so a phone or another device on the same network can open it, and it prints the address to open for each of this machine's IPv4 addresses (usually the `192.168.x.x` one). Without `--lan` it stays on `127.0.0.1` only. The README and `CONTRIBUTING.md` describe it

## v26.11.13-1

### Changed

- The registered office on the Imprint now ends in "England, United Kingdom": **124 City Road, London, EC1V 2NX, England, United Kingdom**

## v26.11.13

### Changed

- Stux Group Ltd's registered office is now **124 City Road, London, EC1V 2NX, England** on the Imprint page (`legal/imprint.html`), replacing the old Mildenhall address. The company number (13160574) and "registered in England and Wales" are unchanged

## v26.11.07

### Added

- `LICENSE`, stating the repository is not licensed for reuse or redistribution

### Changed

- The licence is now **All rights reserved**: the README's License section no longer says the project is open source and available for use and modification

## v26.11.06

### Added

- A `test` branch. Work happens there, and changes reach `main` only through a pull request from `test` that needs CI to pass and is reviewed and merged by Leo. Release commits and tags are made on `test`

### Changed

- The README footer's Stux.Cloud, Stuxedo and Stux.Group icons follow GitHub's light or dark theme (`icon-light`/`icon-dark` from each brand's media CDN), matching the other Stux.Cloud repos. The header logo stays pinned to this snapshot's archived assets
- CI runs on pushes to `test` as well as `main`
- The README's Versioning section and a new **Branches** section in `CONTRIBUTING.md` describe the `test` branch, and `commit.sh`/`commit.bat` suggest pushing to `test`

## v26.10.26

### Security

- CI uses Node.js 24 instead of the end-of-life Node.js 20, which has no fix for the Brotli decoder vulnerability CVE-2026-111497

## v26.10.23-1

### Added

- A Discord link preview: every page except the 404 page carries a `discord:component-embed` in its `<head>` (pre-built JSON, kept under Discord's 3,000-byte limit) showing what this server page is, in Stux.Cloud's colours with its icon. The Open Graph fallback is unchanged
- A full favicon set at the site root: `favicon.ico` (16, 32 and 48 px), `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` and `site.webmanifest`, all made from Stux.Cloud's own icon, and the matching tags in every page's `<head>`
- `tests/site.sh`, which checks every embed is valid JSON under 3,000 bytes with no stray `$1`, that the 404 page has none, that the favicon files exist at the right sizes, and that every `<head>` carries the tag set
- `.htmlvalidate.json` relaxes `valid-id` so the validator accepts the embed's required `discord:component-embed` id
- The local dev server (`dev-server.sh` / `dev-server.bat`) serves `site.webmanifest` as `application/manifest+json`, as GitHub Pages does

## v26.10.23

### Added

- `tests/version.sh`, which checks that `VERSION.md` is a valid Date Version, a real calendar date not in the future, and the same as the newest entry in this changelog

### Changed

- Switched from Semantic Versioning to [Date Versioning](https://datevers.ing): releases are numbered by their UTC release date as `YY.MM.DD`, with `-1`, `-2`… for later releases the same day. This release follows v2.0.3
- `commit.sh` and `commit.bat` refuse a `VERSION.md` that isn't a valid Date Version or is dated in the future (UTC), and warn when it's dated before today
- `README.md` and `CONTRIBUTING.md` describe Date Versioning and the release steps

## v2.0.3

### Fixed

- The footer's copyright line had a second, hidden copy of the © icon inside its screen-reader text; it's gone, leaving the visible icon and a plain "©" for screen readers. Nothing changes on screen

## v2.0.2

### Changed

- The footer no longer says "Stux.Cloud is operated by Stux Group Ltd."; that belongs on the Imprint, which still says it. The copyright line names Stux.Cloud instead of Stux.Group ("© 2026 Stux.Cloud. All rights reserved.")

## v2.0.1

### Fixed

- The light/dark choice was saved in the browser under `stuxedo-theme`, a name left over from the Stuxedo page this design was built from; it's now `stuxcloud-theme` on every page, and the Cookies Policy names it correctly. Nothing else in this archived design changes

## v2.0.0

### Added

- Archived [StuxCloud/instancepage](https://github.com/StuxCloud/instancepage) at commit `faa842e` (`v1.3.2`), the last state before Stux.Cloud's rebrand from two-tone green to single teal, preserving history up to that point as this repository's own `main` branch

### Changed

- Served from `instancepage-v2.stux.cloud` instead of `instancepage.stux.cloud` (CNAME, canonical URLs, sitemap and robots.txt)
- Logo, icon and favicon now point at the archived green assets under `https://global.media.stux.cloud/v2/` instead of the live Stux.Cloud brand assets, which are now teal
- README and CONTRIBUTING describe this repository as an archive
