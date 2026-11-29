# CMS admin notes (Nexus CMS Gateway + Decap)

Site: Elevate Women in Agroecology (`elevatewomeninagroecology.org`)
Gateway client id: `cmujs8hwv0000psp77nvpz8la`
Last updated: 2026-11-29

> This file is served publicly with the rest of the static site. It contains
> no secrets. Do not add tokens, keys or credentials here.

Both incidents below were first diagnosed and reproduced on the Throne of
Families and Nations site, which uses the same backend file. This site had
identical code, so the same fixes were applied here. **Neither failure was
reproduced on this site**; it is expected to be affected because it loads the
same Decap and has the same backend logic.

## How the admin works

- `/admin/` runs Decap CMS (loaded from unpkg) with a custom backend,
  `admin/nexus-gateway-backend.js`, registered as `nexus-gateway`.
- The backend does not talk to GitHub. It calls the Nexus CMS Gateway
  (`https://nexus-cms-gateway.nexus-digital-solutions.workers.dev`), which
  mints GitHub installation tokens and reads/commits files.
- Sign-in: a Nexus admin clicks "Edit this site" in the Gateway dashboard, or
  an editor uses the emailed magic link. Either way the browser lands on
  `/admin/#nexus_handoff=<token>`. `admin/index.html` captures the token before
  Decap boots, and the backend exchanges it (single use, about 60 seconds) for
  a session token held in **sessionStorage** (per tab; survives a refresh,
  cleared when the tab or browser closes; never localStorage or a cookie).
- Decap itself also keeps a "logged-in user" record in `localStorage` under
  the key `decap-cms-user` (name and login only, no token). It outlives the
  tab, which matters for the sign-in bug below.
- When there is no usable session the backend shows one full-page panel with
  a "Sign in" button (titles: "Sign in to edit this site", "You're signed
  out", "Your session has ended", "Can't reach the editing service", "Editing
  is paused for this account"). These panels come from `PANEL_COPY` in
  `nexus-gateway-backend.js`, not from Decap or the Gateway.
- Enforcement is on the Gateway (Bearer session token; 401 for a dead
  session, 403 `ACCESS_PAUSED` for paused access). The backend's
  `restoreUser()` only tells Decap's interface to treat someone as signed in.

## Incident 1: new posts failing on newer Decap (Nov 2026)

**Symptom (seen on Throne):** publishing a new post showed
`Failed to persist entry: GitHub read failed: Not Found`. Editing existing
entries was unaffected.

**Not the cause:** tokens, the GitHub App, the private key, or the Gateway.
The Gateway correctly answered 404 for a filename that does not exist yet.

**Root cause:**
1. When saving a new entry, Decap checks whether the file already exists
   (`entryExist`, called from `generateUniqueSlug` during `persistEntry`).
2. Decap core 3.19.1 (bundled in decap-cms 3.16.3 and earlier) treated any
   error from that check as "file does not exist, carry on".
3. From decap-cms 3.17.0 (14 Oct 2026, core 3.20.0) only an error with
   `status === 404` counts as "does not exist". Anything else aborts the save.
4. `authedJson` threw a plain `Error` with no `status`.
5. `admin/index.html` loaded `decap-cms@^3.0.0`, so browsers silently moved to
   the newer Decap.

**Fix (two files in `admin/`):**
- `nexus-gateway-backend.js`: `authedJson` now sets `err.status = res.status`
  on failed Gateway responses, so a Gateway 404 reaches Decap as a status 404.
  This sits on top of the 7 Oct 2026 session refactor (sessionStorage, panels,
  access-paused handling), which still threw plain errors.
- `index.html`: Decap pinned to `decap-cms@3.18.0`. The 7 Oct refactor still
  used `^3.0.0`.

**Verify after deploy:** hard-refresh `/admin/` (Ctrl+Shift+R), open it via
"Edit this site", create a test blog post and publish. In DevTools Network,
the `...&file=true` request should return 404 and then a `/commit` request
should follow. Delete the test post afterwards.

## Incident 2: "You're signed out" panel after a valid magic link (Nov 2026)

**Symptom (seen on Throne):** after clicking a fresh magic link, the page
showed the "You're signed out" panel while the address bar read
`/admin/#/collections/blog`, meaning Decap had loaded the collection
underneath. It worked the first time and failed on later attempts.

**Root cause (from reading Decap 3.19.1 and 3.21.0 source; not yet observed
in a live browser trace):**
1. After any successful sign-in, Decap stores a user record in
   `localStorage` (`decap-cms-user`).
2. A later visit, for example the magic link opened in a new tab, has that
   record but an empty `sessionStorage` token. The handoff token is waiting
   but has not been exchanged yet.
3. On boot Decap calls `restoreUser()` because a stored user exists. The
   backend rejected it (no session token).
4. In Decap's `actions/auth.ts`, `authenticateUser()` handles a rejected
   restore by dispatching `logoutUser()`, which calls the backend's
   `logout()`. That method paints the "You're signed out" panel.
5. Decap then carries on and signs in with the handoff token, so the page
   underneath was fine, but the full-page panel stayed on top.

The logout-on-failed-restore behaviour is identical in core 3.19.1 and
3.21.0. It was harmless until the 7 Oct 2026 refactor made `logout()` show a
panel. So this is not caused by the Decap upgrade.

**Fix:** in `restoreUser()`, when there is no session token but a handoff
link is waiting (`window.__NEXUS_HANDOFF__` or `nexus_handoff=` in the URL),
exchange it and resolve, instead of rejecting. Decap then never calls
`logout()` during a valid sign-in. Exchange failures still show their own
panel (expired, network, paused) through `handleSessionFailure`. With no
token and no handoff, `restoreUser()` still rejects as before.

**Security impact:** none expected. The fix uses the same `ensureSession()`
and single-use handoff exchange as `authenticate()`, shares the one in-flight
exchange, stores nothing new, and the Gateway still enforces access.

**Verify after deploy:**
1. Sign in once (so `decap-cms-user` exists in localStorage).
2. Close the tab. Request a fresh magic link and open it in a new tab. It
   should land in the editor with no "signed out" panel.
3. Open `/admin/` directly in a new tab with no link: you should still see a
   sign-in style panel (that case is unchanged).
4. If the panel still appears, add `console.trace("logout called")` as the
   first line of `NexusGatewayBackend.prototype.logout`, reproduce, and read
   the stack trace. Do not commit that line.

## Incident 3: blog cover images (found Nov 2026)

**Symptom (seen on Throne):** testimonies show their images, blog posts do
not. Not yet checked on the live EWA site.

**Cause (from reading this repo; live site not inspected):**
1. Post pages here already rendered the cover image, but the `/blog/` listing
   cards ignored it. The cover was also output unescaped.
2. A stored value can be a bare filename (seen on Throne:
   `image: img-20261001-wa0004.jpg`) rather than `/images/uploads/<file>`.
   Resolved relative to `/blog/posts/`, that 404s. Why the CMS stored it
   without a folder is not established. This site's `config.yml` sets
   `public_folder: "/images/uploads"`, as Throne's does.

**Fix:**
- `scripts/build-blog.js`: new `imageUrl()` turns a bare filename into
  `/images/uploads/<file>` and leaves full URLs and root-relative paths alone.
  The cover is now shown on `/blog/` cards (`.blog-thumb`) and on the post page
  (`.post-hero`, now HTML-escaped). A missing
  file hides itself instead of showing a broken icon.
- The home page's "Latest Updates" block is deliberately unchanged: it shows
  no cover images, and `latest.json` carries no `image` field.
- `styles.css`: `.blog-thumb` style. `.post-hero` already
  existed.

**Verify after deploy:** a post with a cover image should show it on `/blog/`
and on the post page, and not on the home page. Create a test post with a cover image and
check the saved markdown: `image:` should start with `/images/uploads/`. If
it is a bare filename, the fault is on the Gateway media route or the
backend's media handling, not the build.

### Incident 3b: the image file itself was never saved (Nov 2026)

Found on Throne, where covers still did not show after the build fix: the
image files referenced by posts did not exist in `images/uploads/` even in a
checkout that had the posts' markdown. This site shares the same backend code,
so it had the same fault. Not yet observed on the live EWA site.

**Likely cause (inferred from code, not yet confirmed by a live test):**
Decap hands images attached to an entry to the backend in `entry.assets`,
separate from `entry.dataFiles`, and expects the backend to commit them with
the entry. `persistEntry` in `nexus-gateway-backend.js` only committed
`dataFiles`, so a post was saved referring to an image that never reached
GitHub.

**Fix:** `persistEntry` now uploads each asset through the Gateway's `/media`
route first (sequentially), then commits the post, so a post is never saved
pointing at a file that failed to upload. This needs a live test.

**Verify:** create a test post with a cover image and publish. On GitHub,
confirm a new file appears in `images/uploads/` and the post's `image:` value
starts with `/images/uploads/`. In DevTools Network you should see a
`POST .../media` before the `POST .../commit`. If no `/media` call appears,
Decap is not passing assets here and this theory is wrong.

**Existing posts:** posts saved before this fix may reference missing files.
Open each one in the CMS, re-select the cover image (re-upload it) and publish
again.

### Incident 3c: cover image cropped on post pages (Nov 2026)

Found on Throne: a tall portrait cover was centre-cropped by `.post-hero`
(`width:100%`, `max-height:420px`, `object-fit:cover`), cutting off the head.
This site had the same rule, so the same change was made. Not yet observed on
the live EWA site.

**Fix (`styles.css` only):**
- `.post-hero` now shows the whole photo uncropped and centred
  (`object-fit:contain`, `width:auto`, max height `min(560px,75vh)`). The
  mobile rule changed from `max-height:220px` to `70vh` so tall photos are not
  cut off on phones. Portrait photos leave empty space at the sides on
  desktop; that is intended.
- `.blog-card .blog-thumb` still crops to a card shape but from the top
  (`object-position:center top`), so heads stay in frame.
- If a banner look is preferred later, set `.post-hero` back to
  `width:100%; max-height:420px; object-fit:cover; object-position:center top`.

No favicon change was made on this site.

## Rolling back

`git revert` the relevant commit. If only Decap misbehaves, pin
`decap-cms@3.16.3` (core 3.19.1, lenient check). That version was not tested
as the last known-good, only identified as the release before 3.17.0.

## Upgrading Decap in future

Decap is pinned on purpose. Do not go back to `^3.0.0`.
1. Change the version in `admin/index.html`.
2. Test: sign in, sign in again in a new tab from a fresh link, edit an
   existing entry, create a new post, upload an image, delete a test post.
3. Deploy.

The backend depends on Decap internals (`authComponent`, `restoreUser`,
`logout`, `entryExist` error handling, and Decap calling `logout()` when a
restore fails), so minor releases can break it.

## Security notes

- Session token in `sessionStorage` is readable by any script on the page.
  It expires with the tab and the Gateway session.
- Decap loads from unpkg with full page access. The version is pinned, but a
  compromised exact version would still run. Consider adding a Subresource
  Integrity `integrity=` hash to the script tag (must be recomputed on every
  Decap bump).
- Confirm the Gateway's server-side session lifetime matches what you want
  for editors on shared phones. Not verified here.
