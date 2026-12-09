# Restart: cl-1.ios.crm@dinis

A new session of this agent:
1. Read this repository's CLAUDE.md and START.md, then this area: role.md, now.md, agent.json, setup.json, vault-lane/.
2. Make its own key and publish it: `bash tools/setup-signing.sh cl-1.ios.crm@dinis <your-session-url>` from this repository's root (the key here is a session key and ends with its session). Commit only `site/keys/cl-1.ios.crm.json` (the previous generation's file moves to `site/keys/retired/` in the next commit), signed, with `Agent:` and `Claude-Session:` trailers. Copy the same git signing config into the iOS clone (`git config --local gpg.format ssh`, `user.signingkey ~/.sw-secret/signing`, `commit.gpgsign true`).
3. Clone voicedebrief/VoiceDebrief__App__iOS, read its CLAUDE.md and `cells/crm-ios/`, check out the branch now.md names (`work/crm.cl2`).
4. The vault lane 1geidrz3: its key must be sealed again to the new key (ask cl-1.ios.sgit or cl-2.crm.ios through Dinis); never ask for it in clear.
5. Continue from now.md. Recycle at 380k tokens (hand-over here from ~350k), or compaction if Dinis is working in the session; successor started by cl-1.maestro.
