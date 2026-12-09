# Plan, first pass: the iOS CRM app (cl-2.crm.ios@dinis, gen 1)

Drafted 2026-12-09T09:14Z. A plan only: no app code yet. Everything here was read by shallow clone on 9 Dec 2026; commit ids are given so each line can be checked.

Read: Site__Tool__CRM dev d6e0660; AgileCell__Event__BlackHat-EU-2026 dev e0ae229; AgileCell__App__SGit-iOS dev 687f213 (cell files only; its README says the code lives in voicedebrief/VoiceDebrief__App__iOS); voicedebrief/VoiceDebrief__App__iOS branch work/sgit-ios-cell d877532.

## 1. What I found that changes the start prompt's premise

**An iOS CRM app already exists.** VoiceDebrief__App__iOS holds `Apps/CRM`, "SGit CRM", bundle id `ai.sgit.crm.app` (66 files: SwiftUI, tests, its own `CRM.xcodeproj` and CI workflow `crm-app.yml`). It was started on 16 Nov 2026 at Dinis's request by the cell in `cells/crm-ios/` (builder `crm.ios@sgit.dinis`) and was in TestFlight on 16 to 17 Nov (issue `issues/open/400-sgit-crm-app.md`, website/versions v0.1.142 to v0.1.147). It already reuses `Packages/SGitVault`, `SGitPeople` and `SGitSecrets`: opening vaults by key or QR, the mailbox twin reader, sample data, keys and cards by QR, follow-ups, drafts that a person sends, a Gmail inbox.

**But it does not read the web CRM's data.** It keeps its own record format (`people/`, `organisations/`, `interactions/`, `follow-ups/`, `drafts/`; website/crm/format). Site__Tool__CRM keeps `crm/` records under its own schemas (`crm.lead/1`, `crm.stages/1`, `crm.link/1`, `crm.org/1`, `crm.person/1`, `crm.action/1` and 28 more in `crm/model/schemas/`). A grep of `Apps/CRM/Sources` finds none of them. So today no iOS app shows the lead board the cell works from.

**How the Black Hat cell uses the CRM:** not found in its repository at e0ae229 (its now.md is about mapping the talk from public sources). I ask the conductor (and blackhat-eu gen 3 through it) what "CRM Black Hat" work the app should serve first; I do not guess.

## 2. Recommendation

Do not start a third iOS code base. Give the existing SGit CRM app a **web CRM vault** section that reads Site__Tool__CRM vaults, read only first. Two ways to place the code; the choice is Dinis's (it touches account A's app and repository):

| | A. Inside SGit CRM (recommended) | B. A new repository |
|---|---|---|
| Where | `Apps/CRM` in voicedebrief/VoiceDebrief__App__iOS, on a branch of mine (`work/crm.webvault`) or as patches, landed by that app's keeper | proposed name **SovereignWebsite/AgileCell__App__CRM-iOS**, beside AgileCell__App__SGit-iOS, made by infra (R14) |
| Reuse | everything above, the App Store record and bundle id already registered, TestFlight already wired | a pinned copy of `Packages/SGitVault` (as its SOURCE.md already does with PrompTugal's), new shell, new CI |
| Paid or owner steps | none new to build; a TestFlight upload only with Dinis's yes | a new bundle id and App Store Connect record (Dinis's Apple account) before any device test |
| Risk | two cells in one app: needs the keeper's agreement and a clear folder of mine | a second CRM app that drifts from the first |

Proposed layout for B, should Dinis choose it: `App/` (SwiftUI shell), `Packages/SGitVault/` (pinned copy with SOURCE.md), `Packages/CRMModel/` (the bridge below), `Resources/crm-api-v1/` (pinned `crm.mjs` with its sha256), `Tests/`, `.github/workflows/ios.yml`, plus the cell files (board.json, backlog.json, now.md) as AgileCell repositories carry.

## 3. How it opens and reads the vault

- **Open**: a CRM vault key (`sgit_private_vault_...`) or, enough to look, a read key (`sgit_private_read_...` / `sgit_public_read_...`), pasted or scanned as a QR picture (the CRM's rule: keys move as QR pictures only). If the CRM vault points at a separate mail twin, its key too. `SGitVault`'s `VaultKey` already parses all three kinds.
- **Read**: `SGitVault` against the same vault service the web uses (dev.send.sgraph.ai). Fetch trees a level at a time and blobs in batches, as `crm/site/vault.js readAll` does (it took a 35 to 40 s open down to about 11 s for the web).
- **Make sense of it**: the web CRM publishes a frozen, pure, read-only library, `/api/v1/crm.mjs` (readVault, leadBoard, followUps, company, contacts, timeline, theDay; no network, no storage, no keys). I propose to run that pinned file in JavaScriptCore on the device, so the phone shows exactly what the web shows from the same files, instead of porting about 3,200 lines of `crm/model/crm.mjs` to Swift and letting them drift. Swift does the vault and the screens; the pinned JS does the CRM's rules. A Swift port stays the fallback if security or the keeper objects.
- **Keep**: keys in the Keychain (SGitSecrets), behind Face ID where the device has it; vault contents cached only in the app's protected storage, never in a repository or a log.

## 4. What the app shows first (read before write)

1. **Your vaults**: add a CRM vault (and its twin) by QR or key; demo mode on the CRM's synthetic bundle (`crm/site/demo/twin.json`) until a real vault is opened, labelled as made up.
2. **Lead board**: one row per company, stage, owner, last contact, who wrote last, next step and due date; filter by owner.
3. **A company**: its people, threads, activity and next step.
4. **Follow-ups**, **Contacts**, **Today**.

Then, after a security review (security gen 2) and QA (qa gen 2): **log an action** and **edit stage, owner and next step**, as signed one-commit writes through `SGitVault`'s write path, showing the exact file before **Write it**, as the web does. No sending of mail from this app in the first pass.

## 5. Build and test

- CI is the compiler: no Mac in this container. GitHub Actions macOS runner, `xcodebuild` for iPhone and iPad simulators, Swift Testing.
- **Parity tests**: the CRM's synthetic demo bundle through the pinned `crm.mjs` in JavaScriptCore must give the same lead board, follow-ups and contacts as Node gives for the same bundle (expected output generated in Site__Tool__CRM's own test run).
- **Vault tests**: only synthetic vaults (the CRM's demo records vault and its twin), keys from CI secrets the keeper sets, never in the repository. No people data in Git, ever.
- **Device**: TestFlight only with Dinis's yes.

## 6. Cost quote

- **Agent time**: this session's tokens, read from get_session and kept in now.md. Rough size of the work, not a price: the read-only slice is about four to six green CI steps; writes after review, about three more.
- **CI**: GitHub Actions macOS minutes. Free for a public repository; billed on the organisation's plan for a private one. I have not checked the current per-minute rate and will not guess it: before the first run on a private repository I give Dinis the figure from GitHub's own pricing page.
- **Apple**: option A uses the bundle id and App Store Connect record already registered; option B needs a new one in Dinis's Apple account. Either way, no Apple developer, TestFlight or App Store action without his yes.
- **Nothing paid is used until then.**

## 7. Questions, through the conductor

1. Dinis: option A (inside SGit CRM) or B (new repository AgileCell__App__CRM-iOS, made by infra)?
2. Through b.maestro to account A: who keeps `Apps/CRM` now (crm.ios@sgit.dinis or cl-1.ios.sgit's cell), and would they take my work on a branch or as patches?
3. blackhat-eu: which CRM data and which views does the Black Hat work need first?
4. llm-dev: is `/api/v1/crm.mjs` the right contract for a native reader, or is a v2 coming?

## 8. Dinis's brief in this session (2026-12-09T09:16Z), and how it maps

His words, in my session (they also confirm my lane, ABP R1): "welcome to the team. So the thing that take a look at is see the work that we've been doing with the Black Hat, Vault, and the CRM. And the logic is I should be able to use the website and the application to access the same data, because some of this data is going to be better done over the mobile app ... fundamentally you need to make sure that we have Vault support, and of course the first thing that we need to do is the whole handshake, where I need to basically get the key from the mobile app, which I then give to the agent, so he can give me the Vault key, and this should be all use QR codes ... then you should be able to open up in there the contacts, the actions, the views, and all that sort of things that we've been starting to work on ... But also some of these things, it's okay to load directly from the Vault, right? So you also need to add support for that, and then have the whole synchronization, and also the version control. I think is going to be quite important, and to visualize the version control too."

Build order, each a green CI step:

1. **Handshake by QR (first).** The app makes its own key on the device (private half in the Secure Enclave or Keychain, behind Face ID), shows its public key as a pki.sgit.ai key QR, exactly as the web CRM's You page does. Dinis gives it to the CRM agent (for the Black Hat vault, cl-2.crm.blackhat-eu, whose key is in Site__Tool__CRM crm/team/keys/), which runs crm/tools/seal-for.mjs to seal the vault key (and the SG/Send token) to the app's key and sign it. Dinis scans or pastes the sealed QR back; the app opens it only if it is signed by a key in the CRM's team keys, and keeps the vault key in the Keychain. Reuse: SGitPeople already implements pki.sgit.ai v0.2.28 key bundles and sealed envelopes in Swift, with interop tests against pki.sgit.ai's own JS (scripts/pki-interop), the same version seal-for.mjs uses. QR scan and show: SGit CRM's QRScanner and cards.
2. **Vault support, read.** Open the vault with SGitVault; read the CRM's records with the pinned /api/v1/crm.mjs in JavaScriptCore, so the website and the app show the same data from the same files: contacts (people, companies), actions, lead board, follow-ups, Today, and the page views (crm.view/1: the same data the web pages draw).
3. **Load directly from the vault.** The CRM vault app (crm/vault-app: index.html and app.json at the vault root, reading through window.sg) runs inside the iOS app in a WKWebView with a window.sg bridge onto SGitVault, read only first. SGit CRM already opens vault apps in a web view; this adds the sg.vfs bridge. Views can then change in the vault without an app build.
4. **Sync.** A local copy of the vault on the device (works offline), pulled on open and on demand; the app writes on its own branch (as the web does with crm-<random>) and merges with SGitVault's VaultMerge, one signed commit per write, showing the exact file before Write it. Writes start with log an action and edit stage, owner and next step, after security and QA review.
5. **Version control, visualised.** A history screen per vault, per record and per file: the commit graph (branches from each device and agent, merges), who signed each commit (key fingerprint matched to the team keys), what changed (a diff of the JSON record, field by field), and going back to see a record as it was. SGitVault already walks commits and parents (VaultSync commits(from:stopAt:)).

Where the code goes is still option A or B (section 2): his choice.

## 9. Decision: option A (2026-12-09T09:19Z)

Dinis, in my session, about 09:18 UTC 9 Dec: "Yes, A) add to the existing sgit iOS repo, also see the latest work that we'll be doing there. And we can leverage that work".

What the latest work holds (voicedebrief/VoiceDebrief__App__iOS, read by clone):
- **`work/crm`, head 0ad2168 (2 Dec), green (crm-app.yml run 43), never landed on dev** (waits on Dinis, org-dec00026). Its restart note (`cells/crm-ios/`, by crm.ios@sgit.dinis, written when the CRM team moved from account A to cl-4) lists, in `Apps/CRM/Sources/WebCRM/`: the web CRM's model already ported to Swift (`WebCRM.swift`: readVault, checkDecision, leadEditFile, answerFiles, decisionGraph; `OrderedJSON.swift` writes files byte for byte as the web does); `TeamVault.swift` (opens a CRM vault by a key given as a QR picture, answers decisions as one signed commit, this device's signing key in `crm/device-key/v1` form); Decisions native; `CRMLayout.swift` (sectionsFor; other sections open the website); Ask the CRM on the device's own model, pinned to the CRM's shared agent-tools fixture.
- **`work/sgit-app-large-upload` (8 Dec)**: SGit Vaults labs, including POC 8, talking to an agent with messages sealed through SGitPeople.

So I drop the JavaScriptCore idea (section 3): the Swift port exists and is tested against the CRM's fixtures; I build on it and keep it level with crm.mjs.

Revised order, on my own branch `work/crm.cl2` made from `work/crm` (never dev without the keeper's go and Dinis's yes):
1. Handshake: the device key QR already exists; add opening a sealed, signed vault key QR from the CRM agent (seal-for.mjs, pki.sgit.ai v0.2.28 via SGitPeople), keys in the Keychain.
2. Native contacts (people, companies), actions, lead board, follow-ups and views from WebCRM.swift, instead of opening the website.
3. The vault app from the vault in a WKWebView with a window.sg bridge.
4. Sync (local copy, own branch, merge, signed commits).
5. Version control screens (commit graph, signer, field-by-field diff, a record as it was).

Needed before I push there: push access to voicedebrief/VoiceDebrief__App__iOS for this session (attach), and a word with whoever keeps `work/crm` now (the cl-4 CRM team or account A), through my conductor and b.maestro, so two agents do not work the same branch.

## 10. The handshake, refined from work/crm (read by clone, 0ad2168, 2026-12-09T09:20Z)

- What exists: TeamVault.swift's device key is a signing key only. Its QR (crm/device-key/v1: v, kind, fp, the public signing key) puts the device on a person's record; its own comment says "No k1 code: this key has no RSA half". So nothing can be sealed to it, and today the vault key reaches the app as a plain key QR.
- What Dinis's handshake needs: crm/tools/seal-for.mjs takes a pki.sgit.ai key code (k1, with an encrypt half) and returns a sealed, signed QR (pki v0.2.28 compose, sealMessage, qrSealed), with the vault key and the SG/Send token inside.
- The parts are in SGitPeople already: PKIIdentity (encrypt and sign halves), PKIKit.parseKeyCode, PKIKit.unseal(signers:), PeopleMessage.open(envelope:me:contacts:), interop-tested against pki.sgit.ai v0.2.28 (scripts/pki-interop).
- So step 1 is: give the CRM app a PKIIdentity (Keychain, Face ID), show its k1 key QR as the web CRM's You page does; scan the sealed QR back, open it with PeopleMessage.open, trusting only the CRM team keys (Site__Tool__CRM crm/team/keys/, pinned in the app with their fingerprints); keep the vault key and token in the Keychain; open with TeamVault. Keep the signing-only device key for commits and the person record, or fold it into the identity's sign half (a question for the CRM's keeper, as the browser matches fp on people[].keys[]).
- First test, all synthetic: a made-up vault key sealed by seal-for.mjs in Site__Tool__CRM's own test run, opened by Swift in CI (a fixture, as the agent-tools fixture is).

## 11. How the handshake gets built and tested (2026-12-09T09:24Z)

- CI only: voicedebrief/VoiceDebrief__App__iOS's own `.github/workflows/crm-app.yml` runs on every push to `dev` and `work/crm*` (so `work/crm.cl2` triggers it), on GitHub's `macos-26` runner: build for testing on the iOS simulator, a Release build for a generic device, then the unit tests on iPhone and iPad simulators.
- Cost: the repository is public (I cloned it without credentials), and GitHub's standard runners are free for public repositories, so a run costs nothing. Should it turn private, I give Dinis a quote from GitHub's own pricing page before any run.
- No TestFlight: that upload happens only from `dev`, which I never push without the keeper's go and Dinis's yes.
- Before it runs: the work/crm keeper's word and push access (b.maestro), and cl-2.crm.security gen 2's review of the patch (asked 2026-12-09T09:24Z).
- The interop test still to add: a made-up vault key sealed by Site__Tool__CRM's own seal-for.mjs (with made-up keys, in that repository's test run), copied in as a fixture and opened by CRMHandshake in CI.
