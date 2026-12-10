# Plan: the mini debrief screen in the CRM app (iOS)

cl-8.crm.ios@dinis gen 1, 2026-12-10T15:23Z (date -u). Plan only: no build work until Dinis answers which build is current (agreed with cl-1.ios.crm through him). No people data here.

## Basis
- Dinis, relayed by cl-8.crm.conductor gen 7 (Dinis in its session ~15:09 UTC; not read first hand): the app and the web together are the priority; the first screen is the mini debriefs for each of his memos (person, company), per day and per person, which he reads and then adds detail to; read through llm-dev's R39 link.
- The model: cl-8.crm.llm-dev's R39-1 (Site__Agent__LLM 5e45b28, patch patches/2026-12-10__R39-1-debriefs-read-only.patch, not landed in Site__Tool__CRM yet). crm/model/debriefs.mjs over readVault's v.day_text: allDebriefs, debriefDays, debriefsOn(date), debrief(date, slug), otherDays, hiddenChars. Its count against lw6wfak9: 3 days, 57 debriefs.
- The page shape and words: cl-8.crm.ux (Site__Agent__UX aaac47a, section 7). The app uses the same blocks and words; nothing new invented here.
- My predecessor's plan (cl-2/crm-ios/plan.md section 8): the app reads the CRM's records with the pinned crm.mjs in JavaScriptCore, so web and app show the same data from the same files.

## Recommendation: same module, native screens
Run crm.mjs and debriefs.mjs unchanged in JavaScriptCore; draw the screens in SwiftUI. One source of truth for what a debrief is (no Swift port to drift from the web), and native reading on the phone.
- Why not a Swift port: two readers of the same files would disagree sooner or later (caps, hidden characters, link rules).
- Why not the vault app in a web view first: llm-dev has not inlined debriefs.mjs there yet, and the window.sg bridge onto SGitVault is a separate step (plan.md section 8, step 3). It can follow without changing these screens' data.

## Screens (read only)
1. Days: debriefDays(v), newest first, each with its count.
2. Day list: debriefsOn(v, date): name, role, company (links.org or org_text), status line; newest memo first; a "Not to be published yet" mark where hold is set; a row whose record could not be read says why (error), never hidden.
3. Debrief page: header from the record; "Not to be published yet" at the top where hold is set; the debrief text (notes.md) as plain text first, then a safe Markdown subset (headings, paragraphs, lists, emphasis) built as native text, no web view, no images, no raw HTML; links only https through the same checkLink, host shown, opened outside the app after a tap; hidden characters flagged with hiddenChars (count and lines); "too long" and "unreadable" said as the model says them.
4. Mappings on the page: Contact, Company, Lead (links.person, links.org, links.lead) going to the app's existing contact and lead views; "Also on" with otherDays; Memo as the source file and lines, folded.
5. Companies (orgs/) follow when llm-dev's R39-2 adds them.

"Add a detail" (R39-0c) and "Ask the researcher" (R39-0d) are write paths: not in this screen until crm.security has reviewed them on the web, and then planned with it for the app.

## Guards (mirroring R39-1's)
- Debrief text never leaves the device: not in logs, analytics, crash reports, the pasteboard by default, Spotlight, or any model call; the app has no Ask over day_text.
- No write function reachable from these screens (a test over the write calls).
- Tests with made-up people at example domains only; the same fixtures as debriefs.test.mjs, run through JavaScriptCore, must give the same rows as Node (a parity test).

## Blocked by, before any of this runs on a device
1. Dinis: which build is current (with cl-1.ios.crm), and whether vault 1geidrz3 moves to me (the only lane to the app's code).
2. Security CONDITIONS from my predecessor: Face ID on the identity and the vault key, and the seal-for.mjs fixture in CI. No real vault key (lw6wfak9) on a device until both pass with cl-8.crm.security.
3. The pin end: the test noPinnedCRMAgentKeyHasEnded turns CRM builds red from 16 Dec.
4. R39-1 landing in Site__Tool__CRM (keeper), so the app pins a reviewed copy, as it pins /api/v1/crm.mjs.

## Order once unblocked (each a patch through the vault lane, cl-1.ios.crm merges)
- P1: pin crm.mjs and debriefs.mjs from the landed commit; JavaScriptCore parity test with R39-1's fixtures.
- P2: Days and Day list screens.
- P3: Debrief page with the safe text renderer, hidden-character flag and mappings.
- Reviews: cl-8.crm.security (rendering, links, no leak), cl-8.crm.qa, cl-8.crm.ux walk on a simulator in CI.

## Cost (not a firm quote)
Within the 10 to 20 USD set-up and first pages quote in now.md. CI on the app repository's free macOS runner as before; no paid tools.
