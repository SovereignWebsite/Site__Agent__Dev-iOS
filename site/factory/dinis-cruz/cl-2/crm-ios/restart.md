# Restart: how a new session of cl-2.crm.ios@dinis takes over

## Hand-over (top block; read this first)
- Gen 1, started 9 Dec 2026 ~09:10 UTC by cl-2.crm.conductor gen 8. No hand-over yet. State: plan.md drafted, waiting on option A or B.

## Steps for a new generation
1. date -u. git clone --depth 1 (or pull) Site__Agent__Dev-iOS dev; read CLAUDE.md, START.md, then this area: agent.json, the top of now.md, role.md.
2. Read the start prompt your conductor gives you (the gen 1 prompt: agent.json start_prompt).
3. Key swap: the outgoing generation moves its own key to site/keys/retired/cl-2.crm.ios-gen<n>.json and publishes the new generation's public key in place at site/keys/cl-2.crm.ios.json, in one commit signed by the outgoing key (so the signer check holds). The new session makes its key with git config gpg.ssh.program ssh-keygen; bash tools/setup-signing.sh cl-2.crm.ios@dinis https://claude.ai/code/<your session id>, hands the public file over, then verifies its first own commit's signature.
4. Update agent.json (generation, session, fingerprints), now.md, and this file's top block in a second commit.
5. Carry on from now.md "Next". The plan lives in plan.md here, once drafted.
