# Restart: how a new session of cl-8.crm.ios@dinis takes over

## Hand-over (top block; read this first)
Gen 1 (session_015gaHddMqnPVQsUs91NeEir), 2026-12-10T15:10Z: just set up. Waiting on Dinis's answer on which build is current; no build work before it. Open items are in now.md, taken from cl-2.crm.ios gen 1 (Site__Agent__Dev-iOS site/factory/dinis-cruz/cl-2/crm-ios/restart.md, e5c5646); its lessons hold: read every failed line of tools/check.sh; never run a blind text replace on Swift; take every time from date -u.

## Compaction rule
Recycle at 380k of context: ♻️ in the title, hand-over at the top of this file, tell cl-8.crm.conductor (it starts the successor). If Dinis is actively working in this session, compact instead and reload from this file's top block, agent.json and now.md. get_session reads 0 on this account today: then write "unknown" and watch for compaction.

## Steps for a new generation
1. date -u. git clone --depth 1 (or pull) Site__Agent__Dev-iOS dev; read CLAUDE.md, START.md, then this area: agent.json, the top of now.md, role.md.
2. Read the start prompt your conductor gives you, and its _lines-every-prompt.md; check its commit's signature against the conductor's published key.
3. Key swap: the outgoing generation moves its key to site/keys/retired/cl-8.crm.ios-gen<n>.json and publishes the new public key at site/keys/cl-8.crm.ios.json, in one commit signed by the outgoing key. The new session makes its key with git config gpg.ssh.program ssh-keygen; bash tools/setup-signing.sh cl-8.crm.ios@dinis https://claude.ai/code/<session id>. ssh-keygen may be missing here: verify a signature with a short SSHSIG check (Python cryptography) instead.
4. Update agent.json, setup.json, now.md and this top block in a second commit.
5. Carry on from now.md "Next".
