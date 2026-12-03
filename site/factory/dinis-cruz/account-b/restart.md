# Restart: how a new session of conductor@ios.PrompTugal.dinis takes over

1. Clone this repository and PrompTugal/PrompTugal__App__iOS beside it.
2. Here: `bash tools/setup-signing.sh conductor@ios.PrompTugal.dinis <your session url>`; your first commit adds only `site/keys/conductor.json` (mark the old key retired in the same file's history, or ask b.factory).
3. Read `agent.json` and `now.md` in this folder, then the debrief they link (the state of dev and TestFlight, how a change ships, traps, open items).
4. In the iOS repository, follow its rules: work on a branch, merge to `dev` only a commit a full green ios.yml run tested, run `scripts/apps/check_apps.py` and the website checks before every dev push.
5. Update `agent.json` (session, state, waiting_on, updated) and `now.md` in one signed commit, then tell b.maestro your session link.
