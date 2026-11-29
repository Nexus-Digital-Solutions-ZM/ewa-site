# CMS admin notes (Nexus CMS Gateway + Decap)

Site: Elevate Women in Agroecology (`elevatewomeninagroecology.org`)
Gateway client id: `cmujs8hwv0000psp77nvpz8la`
Last updated: 2026-11-29

> This file is served publicly with the rest of the static site. It contains
> no secrets. Do not add tokens, keys or credentials here.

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
- When there is no usable session the backend shows one full-page panel with
  a "Sign in" button (titles: "Sign in to edit this site", "You're signed
  out", "Your session has ended", "Can't reach the editing service", "Editing
  is paused for this account"). These panels come from `PANEL_COPY` in
  `nexus-gateway-backend.js`, not from Decap or the Gateway.

## Fix: new posts failing on newer Decap (Nov 2026)

This was first diagnosed and reproduced on the Throne of Families and Nations
site, which uses the same backend file. This site had identical code, so the
same fix was applied here. **The failure was not reproduced on this site**;
it is expected to be affected because it loaded the same unpinned Decap.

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

**Roll back:** `git revert` the commit. If only Decap misbehaves, pin
`decap-cms@3.16.3` (core 3.19.1, lenient check). That version was not tested
as the last known-good, only identified as the release before 3.17.0.

## Upgrading Decap in future

Decap is pinned on purpose. Do not go back to `^3.0.0`.
1. Change the version in `admin/index.html`.
2. Test: sign in, edit an existing entry, create a new post, upload an image,
   delete a test post.
3. Deploy.

The backend depends on Decap internals (`authComponent`, `restoreUser`,
`logout`, `entryExist` error handling), so minor releases can break it.
Also check the sign-in flow, since the "signed out" panel is triggered by
Decap calling `logout()`.

## Known behaviour and open issue

- Refreshing the admin page keeps the session (sessionStorage); closing the
  tab ends it.
- On the Throne site, a phone user clicking a magic link landed on the
  "You're signed out" panel while a laptop worked. That panel is shown only
  by `logout()` in this backend, and the cause is **undiagnosed**. It has not
  been checked whether this site is affected. Details, a working theory and
  how to find the caller (`console.trace` in `logout()`) are in the Throne
  repo's `docs/CMS-GATEWAY-NOTES.md`; the same steps apply here.
