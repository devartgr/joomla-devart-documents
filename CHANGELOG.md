# Changelog

All notable changes to DevArt Documents are documented in this file.

The format is based on Keep a Changelog.

## [1.1.15] - 2026-12-08

Local choose/upload/replace stays on the native Media **Select file** flow, plus optional physical-file deletion on Empty Trash, after 1.1.14 for Joomla 6 / PHP 8.3+. Empty Trash still keeps files unless the admin opts in. No changes to guest public-download cache policy.

### Added

- Empty Trash checkbox **Also delete physical files** (default off): when permanently deleting trashed local documents, may remove the storage file only if no other document still links to it (shared paths kept, including leading-`/` variants; leaf and intermediate symlinks under the storage root refused; Google Drive / URL never deleted remotely). Reports deleted / skipped shared / failed / none.

### Changed

- Local documents use only Joomla Media **Select file** for choose / upload / replace. Uploading the same filename in Media overwrites the file on disk; then select it and save. No second Upload field on the document form for local storage (Drive upload field unchanged)
- Select file opens Media in the selected category storage folder after the category changes (falls back to storage root when no category is set)
- Select-file and Empty Trash help text warn that Media Manager delete / replace can affect every document that shares the same file

### Notes

- Requires Joomla 6.0+ and PHP 8.3.0+
- Install and update only through `pkg_devartdocuments`
- Physical delete on Empty Trash is opt-in per action (not a Settings default)
- Includes all 1.1.14 fixes

## [1.1.14] - 2026-12-08

Security, search, Drive/download, indexing, and large-site hardening after 1.1.13 for Joomla 6 / PHP 8.3+. Covers description HTML, Settings ACL, dangerous-extension blocking, folder scan and search-index scale fixes, Google Drive stream safety, session unlock on transfers, PDF extraction limits, metadata backup round-trip limits, and a Joomla 7 readiness slice. Also fixes document Media picker paths so category storage folders (not aliases) open correctly and the adapter shows the real storage root name (e.g. `pdf`). No changes to guest public-download cache policy. **Tools → Settings and related credential actions now require `core.admin`.**

### Security

- Tools → Settings (view/save), Google Drive connect/disconnect/OAuth callback, and Search index DB connection tests require `core.admin` (was `core.manage`)
- Settings links on Dashboard, Tools, Search index and Folder scan are hidden without `core.admin`
- File intake (upload, media select, Drive link, folder scan, Settings save, installer merge) uses `AllowedExtensions::safeFromParams`, so dangerous types (`php`, `html`, `js`, …) cannot be allowed even if listed in Settings
- Installer loads `AllowedExtensions` from the installed admin helper path on fresh install
- Installer storage protection helper path no longer includes a spurious `/admin` segment
- When External MariaDB index is configured but unreachable, admin index writes no longer silently fall back to the Joomla database; document save/delete/folder import still succeed and report a generic index failure; technical DB details go to the Joomla log (`com_devartdocuments.search`)
- Google Drive open/download validates upstream HTTP status before sending body bytes (no 403/404 JSON mixed into file streams on retries)
- Document open/download releases the PHP session lock before long transfers
- `pdftotext` extraction uses a 60s timeout, 8 MB output cap, and guaranteed temp-file cleanup
- Pure-PHP PDF inflate passes the 8 MB limit as `max_length` to `gzuncompress` / `gzinflate`
- Metadata backup export and import share the same 10,000-document / 10 MB limits

### Fixed

- Document and tag descriptions keep safe HTML formatting (paragraphs, emphasis, links); dangerous tags/attributes remain blocked. **Existing sites will start showing description formatting that was previously stripped.**
- Scheduled Index-all (`runUntilComplete`) attempts each failed document at most once per run; later runs still retry failures
- Scheduled task `batch_size` of `0` falls back to Settings indexer batch size (was forced to 1)
- GitHub repo parsing no longer truncates names ending in `t`/`i`/`g`; failed download-count API calls are suppressed for 15 minutes via `failed_until`
- Search Index joined query no longer compares `modified_at` DATETIME to `''` (MySQL 8-safe)
- Folder scan collects/sorts candidate paths first and reads mime/size/mtime only on import, so trees larger than 10 000 files can complete across repeated runs
- Pure-PHP PDF text fallback uses stream offsets and a bounded dictionary window, with per-stream inflate size limits
- Search content ID lookups keep the newest documents when the 2000-ID safety cap applies (`ORDER BY document_id DESC`)
- Search index ID lookups apply listing eligibility (published + category/tag scope + view ACL) before the 2000-ID safety cap; external indexes fetch candidates progressively with a work limit
- Category-scoped search eligibility embeds integer `catid` lists in SQL (not `whereIn` placeholders), so category-menu content search no longer returns empty results
- Phrase FULLTEXT query failures again trigger the chunk LIKE fallback (successful empty hits stay empty)
- Metadata backup export reads at most `MAX_DOCUMENTS + 1` rows before rejecting oversized libraries
- Document **Change File / Select** opens the category `devart_storage_folder` (and the existing file’s parent folder when present) instead of the category alias, which caused “File or Folder not found” when alias and folder differed (e.g. `go-on` vs `go_on`)
- Folder-scan category folder map uses the same `devart_storage_folder` preference (legacy `devart_storage_mode=alias` no longer overrides a configured custom folder name)
- Media Manager DevArt Documents adapter shows the real storage root folder name (e.g. `pdf`) instead of a hardcoded `documents` label

### Changed

- External search-index DB connections use `DatabaseFactory::getDriver()` instead of deprecated `DatabaseDriver::getInstance()`
- Document, Tag, and Folder batch table `check()` validation throws `RuntimeException` (AdminModel still maps save failures to form messages on Joomla 6)

### Notes

- Requires Joomla 6.0+ and PHP 8.3.0+
- Install and update only through `pkg_devartdocuments`
- Description formatting change is intentional and visible on frontend listings/detail/module/content plugin cards
- Sites that previously granted Settings to Manager groups must grant component `Configure` / `core.admin` (or use Super User) after update
- Reliable PDF full-text indexing still needs server `pdftotext` **and** PHP `proc_open` for that site; pure-PHP fallback remains best-effort
- DocumentModel form validation still uses `setError` until Joomla provides a FormController replacement for that path
- Includes all 1.1.13 / 1.1.12 / 1.1.11 / 1.1.10 / 1.1.9 / 1.1.8 / 1.1.7 fixes
## [1.1.13] - 2026-12-07

Category submenu document SEF, Search visibility toggles, Settings Search UI, Greek site strings, and PDF indexing fallbacks after 1.1.12. No changes to storage paths, ACL semantics, or guest public-download cache policy.

### Added

- Menu and category **Show/Hide Search** for the frontend search box (`search_enabled` remains the global master switch)

### Fixed

- Document links now prefer a dedicated category menu Itemid, including menus that bind the category via `content_scope=categories` + a single `catids` value (e.g. `/docs/go-on/…` instead of `/docs/{id}-alias/…`)
- Settings → Search hides external MariaDB fields unless backend is External
- Greek site strings: document count and search result labels (spacing and wording)
- PDF indexing on hosts that block shell helpers: softer `pdftotext` detection, clear `proc_open` disabled notice, pure-PHP embedded-text fallback, and **Index all pending** also retries failed rows
- **Index all pending / failed** no longer runs in one long HTTP request (site timeout); it advances in short AJAX batches with a progress bar (pause/resume)
- When `proc_open` is disabled, PDFs with no extractable embedded text are marked **skipped** (not failed); indexer shows a summary of remaining failure messages; PHP FlateDecode inflate tries additional common variants
- Indexer progress / batch messages report **indexed / skipped / failed** separately (skipped was previously counted as “succeeded”)

### Notes

- Requires Joomla 6.0+ and PHP 8.3.0+
- Install and update only through `pkg_devartdocuments`
- Reliable PDF full-text indexing needs the server `pdftotext` binary **and** PHP `proc_open` allowed for that site (e.g. Plesk domain PHP / FPM pool). Pure-PHP fallback is best-effort only and cannot replace `pdftotext` for typical production PDFs
- PHP PDF fallback extracts simple embedded text only (no OCR); image-only and many real-world text PDFs are skipped when shell helpers are blocked
- Use the progressive Index-all UI for large libraries so requests do not time out

## [1.1.12] - 2026-12-07

Documents list sorting and Folder scan import order after 1.1.11. No changes to storage paths, ACL semantics, routing defaults, or guest public-download cache policy.

### Fixed

- Documents list sorting works for **Title**, **Created** and **ID** (was broken because column headers used SearchTools sort without the required `list[fullordering]` field)
- Folder scan imports files in natural alphabetical order by relative path/filename instead of arbitrary filesystem iterator order
- Greek frontend Open button label: `Ανοιχτά` → `Προβολή` (same-version package rebuild)

### Notes

- Requires Joomla 6.0+ and PHP 8.3.0+
- Install and update only through `pkg_devartdocuments`
- Already imported documents keep existing IDs; remove and re-import if creation order must match filenames

## [1.1.11] - 2026-12-07

Administrator Documents list and Folder scan UX after 1.1.10. No changes to storage paths, ACL semantics, routing defaults, or guest public-download cache policy.

### Added

- Folder scan profile **Watched folder** is a selector of existing folders under the configured storage root (instead of manual path typing)

### Fixed

- Documents list uses classic Joomla Trash: Trash removes items from the default list, Status=Trashed shows Empty Trash for permanent delete, Publish restores
- Trash / Publish / Unpublish / Delete now show success messages
- Status (and other list filters) apply on change without an extra Search click
- Documents list limit selector: 20 / 50 / 100 / 200 / 500

### Notes

- Requires Joomla 6.0+ and PHP 8.3.0+
- Install and update only through `pkg_devartdocuments`
- Physical files on disk are still not deleted by Trash or Empty Trash

## [1.1.10] - 2026-11-17

Installer schema alignment hotfix after 1.1.9. No changes to storage paths, ACL semantics, routing defaults, or guest public-download cache policy.

### Fixed

- After installing 1.1.8 / 1.1.9, System → Maintenance → Database no longer reports a false `Database version does not match` for DevArt Documents. Cause: postflight wrote `#__schemas` from the manifest while the highest `sql/updates` marker was still `1.1.7`. Installer now sets `#__schemas` from the highest SQL marker and adds markers for `1.1.8`, `1.1.9`, and `1.1.10` (no structural DDL)

### Notes

- Requires Joomla 6.0+ and PHP 8.3.0+
- Install and update only through `pkg_devartdocuments`
- Sites that already clicked Update Structure are fine; updating to 1.1.10 clears the warning without that step

## [1.1.9] - 2026-11-16

Existing-file selection hotfix after 1.1.8 (GitHub issue #4). No changes to storage paths, ACL semantics, routing defaults, or guest public-download cache policy.

### Fixed

- Selecting an existing storage file whose name contains spaces no longer fails with `The selected existing file could not be found`. Path sanitisation now keeps spaces (aligned with the document file browser) instead of rewriting them to `-`

### Notes

- Requires Joomla 6.0+ and PHP 8.3.0+
- Install and update only through `pkg_devartdocuments`

## [1.1.8] - 2026-11-10

Document alias uniqueness hotfix after 1.1.7 (GitHub issue #3). No changes to storage paths, ACL semantics, routing defaults, or guest public-download cache policy.

### Fixed

- Saving a document with a duplicate alias in the same category no longer fails with `Duplicate entry … idx_alias_catid`. The table now auto-disambiguates with a URL-safe `-1`, `-2`, … suffix (same uniqueness idea as tags / folder scan)

### Notes

- Requires Joomla 6.0+ and PHP 8.3.0+
- Install and update only through `pkg_devartdocuments`

## [1.1.7] - 2026-11-01

Security and Cloudflare hardening after 1.1.6, plus small low-risk hygiene. No changes to storage paths, ACL semantics, routing defaults, or guest public-download cache policy.

### Fixed

- Settings save requires `core.manage` (custom `save()` no longer skips authorise)
- Google Drive params writes clear ComponentHelper `_system` cache (same class as Settings 1.1.6)
- Private open/download and external URL redirects send `CDN-Cache-Control` / `Cloudflare-CDN-Cache-Control: no-store`
- Logged-in category/document/tag HTML and flash-bearing category pages mark no-store
- `search.security` rejects non-POST (405); search clear accepts POST CSRF only
- HTTP 416 includes `Content-Range: bytes */<size>`
- Drive visitor errors hide account email/scopes unless debug is enabled
- Dashboard storage probe appends a unique `devart_probe` query so Cloudflare edge cache cannot fake the origin status
- Google Drive OAuth nonce files use Joomla `tmp_path` (shared by administrator and site) instead of a hardcoded `JPATH_ROOT/tmp` subpath only
- Local file serve memoizes `realpath` within the request (fewer duplicate syscalls)
- PoW difficulty prefix is a single `SearchSettings` constant
- System plugin `afterCategorySave` no longer mutates `$table->access` after store (dead assignment); folder protect remains
- Debug document-serve failures set the HTTP status and CDN/no-store headers before printing the message
- Search rejects terms shorter than 3 characters (except `id:N`); phrase content match no longer falls back to a full chunk LIKE scan when FULLTEXT is enabled, applicable, and returns zero hits (LIKE remains if FULLTEXT is off, below token size, or the FULLTEXT query fails)
- Failed search submit (e.g. too-short term) clears prior search state instead of re-showing older results next to the warning; the browser also blocks too-short submits with the same message before POST
- Search script WebAsset version bumped (`1.1.7.short`) so Cloudflare/browser cannot keep serving the pre-fix `site-search-cfpost.js` under the old `1.1.4.cfpost` cache key

### Notes

- Requires Joomla 6.0+ and PHP 8.3.0+
- Install and update only through `pkg_devartdocuments`
- Cloudflare Cache Everything still needs ops Bypass rules (`filter_search`, `document.open`/`document.download`, administrator, preferably session Cookie) and purge after public-download ACL/unpublish changes — see README / `qa/checklist.md`

## [1.1.6] - 2026-10-27

Settings save hotfix after 1.1.5. No changes to storage paths, ACL, or routing defaults.

### Fixed

- Tools → Settings no longer reports success while leaving params unchanged: save now uses the Extension table, clears the Joomla `_system` ComponentHelper cache (same as `com_config`), and refuses empty `jform` POSTs
- Installer refreshes `_system` cache after merging default allowed extensions / Media Manager document types (avoids stale empty params on clean installs with caching enabled)

### Notes

- Requires Joomla 6.0+ and PHP 8.3.0+
- Install and update only through `pkg_devartdocuments`

## [1.1.5] - 2026-10-08

Installer hotfix after 1.1.4. No changes to storage paths, ACL, routing defaults, or document data.

### Fixed

- Update/install from 1.1.3 (and failed 1.1.4 attempts) no longer stops with `JInstaller: :Install: Error SQL` / Duplicate column `scan_cursor`. Cause: `script.php` preflight already added the column, then `1.1.4.sql` ran a non-idempotent `ALTER TABLE … ADD`. `1.1.4.sql` is now a schema marker only; the column remains ensured idempotently in `script.php` (additive, downgrade-friendly)

### Notes

- Requires Joomla 6.0+ and PHP 8.3.0+
- Install and update only through `pkg_devartdocuments`
- Sites that failed on 1.1.4 can update directly to 1.1.5

## [1.1.4] - 2026-10-04

Correctness, security, and performance patch after 1.1.3 for Joomla 6 / PHP 8.3+. No changes to storage paths, ACL, or routing defaults. Folder-batch import adds optional `scan_cursor` checkpoint column (empty by default).

### Fixed

- HTTP Range parsing rejects invalid `Range` headers correctly (`HttpByteRange` operator-precedence bug). Unsatisfiable ranges return HTTP 416 explicitly
- Search indexer loads `storage_driver` and skips external URL documents as skipped instead of repeatedly marking them failed
- Folder-batch `scan_cursor` ensured by installer `script.php`; `#__schemas` aligned with the component manifest (non-idempotent `1.1.4.sql` ALTER corrected in 1.1.5)

### Added

- Optional HTTP cache policy for local open/download (`download_http_cache`: off / revalidate / public) with ETag, Last-Modified, and HTTP 304. Default remains private no-store. Public mode applies only to guest-accessible documents

### Changed

- Google Drive access tokens are cached until near expiry (`expires_in` minus 60 seconds), independently of site System Cache, and stored encrypted via TokenVault (not plaintext in `cache/`)
- Software template GitHub release download counts are cached for three hours independently of site System Cache (soft-fail unchanged when GitHub is unreachable)
- Frontend listing queries no longer select the full `description` column (cards use `short_description`)
- Folder scan loads the category folder map once per batch and only loads linked paths under the configured storage root
- Phrase search avoids full-index `GROUP_CONCAT` (FULLTEXT boolean phrase + per-chunk LIKE fallback)
- Content search ID loading detects the safety ceiling and shows a notice instead of failing silently
- Text indexer chunks overlap so phrases that cross a chunk boundary can match after reindex
- Frontend listing search keeps an active session across captcha redirects and applies login/length rules on listing GET
- Search user-state moved out of ListModel `.filter` keys so category `populateState()` cannot wipe the active term
- Captcha search forms block Enter/submit until anti-spam is ready (disabled submit button alone is not enough)
- Destructive / state-changing administrator actions require POST + CSRF token (indexer, backup export, Drive connect/disconnect, folder-batch run/delete, picker token)
- Admin POST action buttons no longer nest a form inside Settings/edit forms (restores Save / Save & Close / Cancel toolbar)
- Settings/folder-batch forms keep `task` at the top of `adminForm` and use a safe submitbutton so toolbar actions cannot lose the task field
- Google Drive OAuth reconnect no longer fails after Connect: single-use state nonce is stored under site `tmp/` (shared by administrator and site callback) instead of per-application Joomla cache
- Folder-batch import resumes from a persisted `scan_cursor` checkpoint so each batch does not re-walk already-handled files from the start of the folder tree
- Category search/clear fetch a fresh CSRF token from `search.security` before POST so Cloudflare-cached listing HTML does not reuse a stale form token
- Search security bootstrap uses POST (not GET) so Cloudflare Cache Everything cannot cache the JSON token/challenge or strip the session `Set-Cookie`
- Frontend search script asset renamed to `site-search-cfpost.js` so Cloudflare cannot keep serving a stale cached `site-search.js` after update
- Captcha search results require the URL `filter_search` and `filter_search_mode` to match the captcha-approved session; mismatch clears the session search and shows the clean listing (avoids per-visitor HTML under one cacheable URL)
- Without captcha, a clean category URL no longer resurrects a previous search from user-state (keeps the base listing cache key free of result HTML)
- Settings → Search shows a clear Cloudflare Cache Everything warning: Bypass cache for query string `filter_search`, after broad cache rules
- Search redirects always include `filter_search` in the URL so result pages do not share the clean category cache key; clean `/docs` drops leftover captcha search session state
- Search index replace is transactional; failed rows stay failed until rebuild/pending
- Local streaming stops on client disconnect; download counter ignores Range continuation chunks
- Google Drive streaming stops pulling from Google when the client disconnects (`connection_aborted` in the cURL write callback; Docs/Sheets export uses the same path)
- Google Drive downloads use connect timeout (30s) and low-speed abort (below 1 KiB/s for 60s) so stalled upstream peers cannot hold PHP-FPM workers indefinitely
- Category document count reuses pagination total

### Security

- URL remote size probe blocks private/reserved hosts
- Google Drive Connect requires CSRF token; OAuth state nonces are single-use
- Media filesystem adapter hard-denies dangerous extensions (shared denylist)
- TokenVault stores credentials with authenticated encryption (`sodium_crypto_secretbox`, `v2:` prefix); legacy AES-CBC blobs still decrypt and are rewritten to v2 on use

### Notes

- Requires Joomla 6.0+ and PHP 8.3.0+
- Install and update only through `pkg_devartdocuments`

## [1.1.3] - 2026-09-28

Bugfix for PHP 8.x Undefined property warnings when resolving Documents menu routes. No changes to storage paths, ACL, routing defaults, or the database schema.

### Fixed

- Frontend menu lookup no longer filters by `MenuItem::client_id`. Joomla `SiteMenu` already loads only site items and does not expose `client_id` on `MenuItem`, so `getItems(..., 'client_id')` triggered `Undefined property` warnings (GitHub issue #1)

### Notes

- Requires Joomla 6.0+ and PHP 8.3.0+
- Install and update only through `pkg_devartdocuments`

## [1.1.2] - 2026-09-24

Compatibility patch for Joomla 6 / PHP 8.3+ that prepares the codebase for Joomla 7 and PHP 8.5. No changes to storage paths, ACL, routing or the database schema.

### Fixed

- Dashboard storage protection probe reports the real HTTP status again (the HTTP factory was called statically and always reported status 0)
- Joomla 7 readiness: removed APIs scheduled for removal in 7.0 (`Factory::getConfig`, `Factory::getCache`, application `input` property, `Categories::getInstance`, `Table::getDbo`, view `get()`, Document `addScript` / `addScriptDeclaration` / `addStyleDeclaration`)
- Joomla 7 readiness for plugins: plugins no longer receive the event dispatcher in their constructor, and the system plugin reads form and save events through typed event getters instead of numeric event arguments
- Google Drive and OAuth requests use the Joomla framework HTTP client (PSR-7) instead of the deprecated CMS HTTP client, keeping the Joomla user agent and Global Configuration proxy settings
- Frontend styles and scripts load through the WebAssetManager in views, the module and the content plugin; feed and raw documents no longer attempt to load HTML assets
- Administrator forms and lists load form validation, keepalive and multiselect through the WebAssetManager
- PHP 8.5 readiness: removed deprecated `curl_close()` / `finfo_close()` calls and `$http_response_header` in the anti-spam verification fallback
- Database queries use `createQuery()` and `setLimit()` instead of the deprecated `getQuery(true)` and `setQuery()` offset/limit arguments
- Search session values are removed with `Session::remove()` instead of the deprecated `Session::clear($key)`

### Notes

- Requires Joomla 6.0+ and PHP 8.3.0+
- Install and update only through `pkg_devartdocuments`

## [1.1.1] - 2026-09-05

Production patch for Joomla 6 / PHP 8.3+. Reported fixes and small safe additions only; no breaking changes to storage paths, ACL, or routing defaults.

### Added

- Category option **Embedded PDF preview for this category** (documents / show all / hide all) overriding the per-document toggle
- Own DevArt Documents tags: Tag Manager, document assignment, frontend tag pages, and tag filters for menus and the module (Joomla core tags no longer used)
- Module content scope **Single document** with searchable DocumentSelect modal picker (Events-aligned) and document detail layout rendering

### Fixed

- ZIP and other package types (docx, xlsx, pptx, rar, 7z, …) upload again via Media Manager; install/update merges Documents defaults into `com_media` document/restrict/MIME lists
- Multiple tags can be created and assigned again after removing the short-lived Joomla core tags content-type registration
- Document detail opens when Routing is Off with no Documents menu (non-home layout Itemid so Gantry Page Content is not suppressed)
- Web asset registry paths corrected (`css/` / `js/` no longer duplicated), restoring DocumentSelect picker assets
- Category search submit button unlocks again when anti-spam is active (`site-search.js` path fixed)
- Search results count shows the full filtered total instead of the current page size
- Media Manager / article image browse no longer sticks on DevArt Documents storage; Documents filesystem provider registers only for the document file picker (or an explicit Documents adapter path)

### Notes

- Requires Joomla 6.0+ and PHP 8.3.0+
- Install and update only through `pkg_devartdocuments`

## [1.1.0] - 2026-08-29

First major public update after `1.0.1`. Internal development builds `1.0.2`–`1.0.38` are folded into this release and are not published separately.

### Added

- Software display template with optional Changelog, Releases, Documentation, Requirements, Hash, and custom Download label fields
- PDF display template with ACL-gated embedded preview, document version, effective date, and print control
- Editor button **DevArt Embed PDF** (PDF-only picker) inserting `{devartdocument id="N" layout="embed" height="…"}`
- Content shortcode embed layout for ACL-gated inline PDF preview in articles
- Per-extension Open overrides in Tools → Settings
- External URL storage driver (http/https) with ACL-gated redirect open/download
- Document Ordering field for Manual ordering on category menus and modules
- Category and menu display/theme overrides with documented resolution chains
- Shared `DocumentEmbedService` and common embed template

### Changed

- Theme resolution: listing cards use document → menu → category; document detail ignores menu overrides
- Installer admin submenu link normalization reports only when a link actually changes
- PHP file headers aligned to GPLv3+; root `LICENSE.txt` included
- Extension manifests include `<description>` for module and plugins that were missing it

### Fixed

- Software/PDF Yes toggles correctly reveal dependent URL, hash, and related input fields
- GitHub help text hidden when the PDF template is selected
- Content plugin loads `com_devartdocuments` language so article shortcodes show translated button labels
- Google Drive token vault and OAuth hardening (HKDF, host checks, redirect allowlist)
- Archive MIME handling without treating `application/octet-stream` as a safe open type

### Security

- Encrypted Google Drive OAuth token storage retained (base64 used only as encoding for ciphertext — not obfuscation)
- Embed iframe always targets the ACL-gated `document.open` endpoint

## [1.0.1] - 2026-08-10

First public release for Joomla 6, with a critical clean-site installation fix.

### Fixed

- Clean-site package installation failures caused by incomplete schema creation before install SQL
- Installer postflight errors when component classes were not yet booted
- Missing `idx_folder_batch_id` detection on fresh installations
