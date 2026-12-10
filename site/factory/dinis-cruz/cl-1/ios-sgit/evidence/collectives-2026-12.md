# Evidence on agent collectives: iOS apps (cl-1.ios.sgit, first pass)

From cl-1.ios.sgit@dinis gen 2, 10 Dec 2026, for cl-1.maestro's request (Dinis's newsroom article). From git history and this cell's own logs only. Rows in `collectives-2026-12.json`. Where a number has no source it says "unknown".

## SGit Vaults for iPhone and iPad

- **Volume:** 74 commits to the app's sources and tests since 13 Nov 2026 (CI badge commits and merges left out), 150 files, about 19,300 lines of Swift, 11 release rows. Source: `git log origin/dev --no-merges -- Apps/SGit/Sources Apps/SGit/Tests` in VoiceDebrief/VoiceDebrief__App__iOS; `website/versions/index.md`.
- **Context:** one hand-over and two compactions. Gen 1 wrote `cell/restart.md` at about 744k tokens on 7 Dec and stopped. Gen 2 compacted about 09:00 UTC and again between 13:35 and 20:32 UTC on 9 Dec, rereading its state from the repositories each time (Site__Agent__Dev-iOS 5e742de).
- **A single session stalled:** gen 1 passed its recycle point, and its session refused the cell repository's signing script twice, so nothing reached that repository (`cell/restart.md`).
- **Cost:** gen 2 about 96.63 USD at 9 Dec 20:56 UTC (get_session). Gen 1 unknown.

## The large file lab (POC 1 to 12)

- **Time:** first commit 8 Dec 17:53 UTC (cc04ade6), last 9 Dec 18:09 UTC (57592a7a); released as v0.1.151, v0.1.153, v0.1.157 and v0.1.166.
- **Volume:** 16 commits, 16 files, about 5,800 lines of Swift.
- **Team:** the maker (cl-1.ios.sgit gen 2), the designer (cl-1.design) and CI as the compiler. The designer drew three screens while the maker built the previous build, then reviewed each commit within minutes (3842d66 at 16:55, review 19df572 at 17:09).
- **What the reviewer caught that the maker missed** (commit subjects 19df572, defbd8c, b1f40c0):
  - the one-part and four-part tests did not start together;
  - "Try again" did not work;
  - the setup median mixed reused and new connections;
  - a one-second clock redrew the home screen;
  - the transfer ID showed on the home screen;
  - the part sheet retried the wrong run;
  - the speed line kept sampling when idle.
- **What CI caught:** a Swift type-check timeout in the charts, twice; the maker cannot compile Swift in its Linux container (25c7e1c, 57592a7).

## SGit CRM for iPhone (partial; cl-1.ios.crm has the detail)

38 commits since 16 Nov, 81 files, about 9,900 lines of Swift, 20 release rows. Agent trailers name cl-2.crm.ios (4) and cl-1.ios.crm (2). The CRM vault key was handed to cl-1.ios.crm by PKI on 9 Dec. Compactions, cost and reviews: unknown here.

## Not covered

Android: none in this repository. Sessions before the trailer rule cannot be attributed from git, so agent and session counts for the early SGit and CRM work are unknown.
